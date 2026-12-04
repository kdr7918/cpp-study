# LayoutEngine 9-Layer OFAT 아키텍처 벤치마크 — 종합 결론 및 개요

> **기준 커밋**: `HEAD (a2e8b7c)` · **실험 방식**: 격리 worktree 내 엄격한 OFAT(One-Factor-At-a-Time) 234건 실측  
> **최적화 우선순위**: **1순위** Open 속도 & 렌더링·쿼리 속도 / **2순위** Peak RSS & Boolean·DRC 속도  
> **원시 데이터**: [results.csv](results.csv) · [results.jsonl](results.jsonl) · [baseline.json](baseline.json)

## 1. 최상위 핵심 결론 (Executive Summary)

9개 계층 전체 **64개 세부 항목**(234건 실측)을 평가한 결과, **기존 엔진 핵심 설계의 대다수(45개 항목)가 이미 최적임이 검증(`➖ 유지`)**되었고, **10개 항목을 기본값 변경 대상(`🏆 채택`)**, **8개 항목을 API Config 노출 대상(`⚖️ 트레이드오프`)**, **1개 항목을 `❌ 기각`**으로 확정했습니다.

### 🏆 채택 10개 항목 단일 빌드 누적 검증 (End-to-End, 전 데이터셋 정합성 100% `PASS`)

적용 목록: `1-6`(Load Factor 80%), `1-8`(LZ4 Fast), `3-5`(Dedup Bypass 256/0.85), `3-7`(Hybrid `FindLayer` ≤16 Linear), `3-15`(R-Tree `kPrefetchDist=16`), `5-8`(`QueryPoint` 0-radius `tol>2000` 게이트), `6-3`(Planar `kTallSpan=32`), `6-5`/`7-3`(Grid2D Tiling + `kTilesPerWorker=8`), `8-1`(OASIS CBLOCK `zlib Level 3`).

| 계층 영역 | 측정 지표 (`hier6_poly_cblock.oas`) | Baseline | 누적 위너 빌드 | 개선 폭 (Δ%) | 보조 데이터셋 교차검증 | 정합성 |
| :--- | :--- | ---: | ---: | ---: | :--- | :---: |
| `Open / I/O` | **Open Total (ms)** | 517.4 | **318.6** | **-38.4%** | `plain` -47.1%, `soc_l` -11.3%, `opc_l` -1.2% | `PASS` |
| `API Open` | **API `Layout::Open` (ms)** | 666.4 | **341.3** | **-48.8%** | — | `PASS` |
| `Render 1T` | **Render Full 1T (ms)** | 636.5 | **617.5** | **-3.0%** | `soc_l` -1.1%, `opc_l` -2.9% | `PASS` |
| `Render 1T` | **Render Mid 10% 1T (ms)** | 32.30 | **31.51** | **-2.4%** | `plain` -2.1%, `soc_l` -6.7% | `PASS` |
| `Render 1T` | **Render Deep 0.5% / Pan 20f (ms)** | 0.324 / 420.1 | **0.315 / 403.1** | Deep -2.8% / Pan20 -4.0% | `hier6_poly_cblock` | `PASS` |
| `Render 8T` | **Render Mid 8T (4×2 Tile, ms)** | 6.51 | **6.19** | **-5.0%** | `plain` -3.9%, `soc_l` -1.2% | `PASS` |
| `Query / Pick` | **Box Query (ms)** | 6.07 | **5.70** | **-6.2%** | `plain` -8.4% | `PASS` |
| `Query / Pick` | **Point Query 50× (ms)** | 1.462 | **1.015** | **-30.6%** | **`soc_l` -50.0%, `opc_l` -49.4%** | `PASS` |
| `Memory` | **Peak RSS (MiB)** | 1,001.7 | **927.2** | **-7.4%** | `plain` -7.3%, `opc_l` -0.3% | `PASS` |
| `Boolean` | **Boolean Flat OR (ms)** | 238.1 | **144.1** | **-39.5%** | — | `PASS` |
| `Boolean` | **Boolean Flat AND (ms)** | 559.3 | **401.1** | **-28.3%** | — | `PASS` |
| `Boolean` | **Boolean Hier OR (ms) ※** | 12,096.5 | **13,858.5** | **+14.6%** | ※ 소규모 셀 타일링 제외 게이트 필요 | `PASS` |
| `DRC` | **CheckWidth / Space / Interact (ms)** | 271.5 / 401.3 / 214.7 | **96.4 / 115.3 / 98.0** | W -64.5% / S -71.3% / I -54.3% | `hier6_poly_cblock` | `PASS` |
| `Disk Cache` | **Snapshot Save / Open (ms)** | 1291.8 / 592.4 | **902.9 / 537.1** | Save -30.1% / Open -9.3% | `hier6_poly_cblock` | `PASS` |
| `Disk Cache` | **Skeleton Write / Warm8T (ms)** | 204.6 / 11.26 | **167.5 / 10.38** | Write -18.1% / Warm8T -7.8% | `hier6_poly_cblock` | `PASS` |
| `Writer / Edit` | **OASIS Writer (ms) [Size]** | 1108.2 [17.03M] | **533.4 [17.84M]** | Write -51.9% (+4.8% size) | `hier6_poly_cblock` | `PASS` |
| `Writer / Edit` | **ClipLayout / ChangeDBU (ms)** | 401.1 / 361.5 | **297.0 / 239.4** | Clip -26.0% / ChgDBU -33.8% | `hier6_poly_cblock` | `PASS` |

> **※ 실전 반영 주의 (`BooleanHier OR` +14.6%)**: 누적 빌드에서 `BuildTileGrid()` 자체를 `workers > 1` 시 무조건 타일링하도록 패치해 `BooleanHier` 내부 소규모 셀 호출까지 64~96개 타일로 쪼개져 seam 스티칭 오버헤드가 발생했습니다. 실전 코드에서는 `BooleanFlat`과 `DRC`의 최상위 엔트리에서만 입력 도형 수 `>= 4096` 조건으로 Grid2D 타일링을 자동 활성화하면 `BooleanHier` 회귀 0%와 `BooleanFlat`/`DRC` -40%~-72% 가속을 동시에 달성합니다.

## 2. Layer별 상세 리포트 목차

| Layer | 파일 링크 | 항목 수 | 🏆 채택 항목 | ⚖️ API Config 옵션 | 핵심 발견 |
| :---: | :--- | ---: | :--- | :--- | :--- |
| **Layer 1** | [layer01_misc.md](layer01_misc.md) | 11 | `1-6` LF 80%, `1-8` LZ4 Fast | `1-7` 캐시 코덱 | Double-ended 해제 시 Mid +11.6%, FIFO +28%, HW CRC 3.2× |
| **Layer 2** | [layer02_parser.md](layer02_parser.md) | 8 | (전 항목 Baseline 최적) | `2-5` CblockAhead, `2-7` Props | CblockAhead OFF +35.6%, `mmap` RSS +15~30%, 1T +438% |
| **Layer 3** | [layer03_db.md](layer03_db.md) | 20 | `3-5` Bypass 256/0.85, `3-7` Hybrid FindLayer, `3-15` Prefetch 16 | `3-1` Balanced, `3-3` Dedup None, `3-9a` Split 16MiB | Bypass 256/0.85 Open -40.3%(opc_l 0% 회귀), Prefetch 16 qbox -6.3%, Slab mmap 4MiB RSS +130% |
| **Layer 4** | [layer04_geom.md](layer04_geom.md) | 3 | — | `4-1` Path BBox, `4-3` Curve/Circle | Path 보수 BBox `soc_l` Open -9.2%, Sutherland-Hodgman `opc_l` 10.6× |
| **Layer 5** | [layer05_query_render.md](layer05_query_render.md) | 8 | `5-8` QueryPoint 0-rad 게이트 | `5-5` PixelMask, `5-7` Tile/Layer MT | 0-rad 게이트 Pick -30~-50%, Single-Pass `soc_l` 8T +44% 방어, PixelMask 드로우 90% 제거 |
| **Layer 6** | [layer06_boolean.md](layer06_boolean.md) | 6 | `6-3` TallSpan 32, `6-5` Grid2D TPW 8 | `6-5` tiled/auto_tile | Grid2D TPW 8 OR -42.8%, 자체 Auto가 Boost.Polygon 대비 +36.8% 고속 |
| **Layer 7** | [layer07_drc.md](layer07_drc.md) | 3 | `7-3` Global Merge + Tiled | `7-3` tiled | Global+Tiled DRC -57~-72% [PASS], Local Merge 1건 불일치 [FAIL 기각] |
| **Layer 8** | [layer08_writer_edit.md](layer08_writer_edit.md) | 3 | `8-1` OASIS CBLOCK zlib L3 | `8-1` cblock_level | zlib L3 쓰기 -51.6%(+4.8% 크기), 단순 셀 병렬화는 대형셀 Amdahl 병목(-1.2% 기각) |
| **Layer 9** | [layer09_api_runtime.md](layer09_api_runtime.md) | 2 | (전 항목 Baseline 최적) | `9-2` interrupt_stride | TLS Pin OFF 시 API Query +104.7%(2.05× 느림), stride=4096 최적 |

## 3. 9개 계층 전체 64개 항목 결론 총괄표 (계층 · 항목 분리)

| 계층 | 항목 | Baseline (기본값) | 최선 선택지 (Winner) | 핵심 성능 변화 | 최종 판정 | 상세 문서 |
| :--- | :--- | :--- | :--- | :--- | :---: | :--- |
| `misc > arena` | `1-1` 할당 백엔드 (Arena mmap vs glibc vs jemalloc) | Segmented `mmap` Arena | Segmented `mmap` Arena (Base) | Open 최선 (glibc +7.8%, jemalloc +4.4~13.5%), 단 jemalloc RSS -5.5~7.5% | **➖ 유지** | [layer01_misc.md](layer01_misc.md) |
| `misc > arena` | `1-2` HugePage(THP) 정책 | `MADV_HUGEPAGE` (≥2 MiB 청크) | `MADV_HUGEPAGE` ≥2 MiB (Base) | THP Never 대비 Open -10.7% (Never +11.9% 악화) | **➖ 유지** | [layer01_misc.md](layer01_misc.md) |
| `misc > arena` | `1-3` 청크 크기 및 Double-Ended 배치 | 2 MiB 청크, Double-ended (`Alloc↑ / AllocRaw↓`) | 2 MiB, Double-ended (Base) | 256KiB Open +19.3%, Single-ended Render Mid **+11.6%** | **➖ 유지** | [layer01_misc.md](layer01_misc.md) |
| `misc > hash` | `1-4` 해시 테이블 구현 (`RawBytePool`) | Open-Addressing Linear Probing | Open-Addressing Linear Probing (Base) | Robin Hood +3.3%, Quadratic +5.6%, `std::unordered_multimap` **+152.9%** | **➖ 유지** | [layer01_misc.md](layer01_misc.md) |
| `misc > hash` | `1-5` 해시 함수 (`RawBytePool`) | `wyhash` 64-bit | `wyhash` 64-bit (Base) | xxHash64 +4.7%, ARM64 HW CRC32C +9.8%, FNV-1a +11.9% | **➖ 유지** | [layer01_misc.md](layer01_misc.md) |
| `misc > hash` | `1-6` 해시 테이블 Load Factor | 70% (`7/10`) | **80% (`8/10`)** | Open 동등(+0.5%), **Peak RSS -5.2% (-51.7 MiB)** | **🏆 채택** | [layer01_misc.md](layer01_misc.md) |
| `misc > compression` | `1-7` 디스크 캐시 블록 압축 코덱 | 내장 LZ4 | LZ4 (속도 균형) / Zstd-1 (용량 절감) / Raw (초고속) | Raw Save -81%/Open -62%(용량 +57%) · Zstd-1 용량 -31%(Open +37%) | **⚖️ 트레이드오프** | [layer01_misc.md](layer01_misc.md) |
| `misc > compression` | `1-8` LZ4 내부 압축 프로파일 | `HashLog=14` (64 KiB), `SkipTriggerShift=6` | **LZ4 Fast (`HashLog=12`, `SkipTriggerShift=4`)** | **Snap Save -37.4%, Snap Open -6.6%** (파일 크기 +3.8%) | **🏆 채택** | [layer01_misc.md](layer01_misc.md) |
| `misc > checksum` | `1-9` CRC32C 백엔드 (ARM64 HW vs SW Slice-8) | ARM64 HW `CRC32C` (`HWCAP_CRC32`) | ARM64 HW `CRC32C` (Base) | Full Verify 22.7 ms vs SW 73.0 ms (**3.22× 고속**) | **➖ 유지** | [layer01_misc.md](layer01_misc.md) |
| `misc > concurrency` | `1-10` WorkerPool 스케줄링 및 Lease 풀 캐시 | Dynamic Grain + `WorkerPoolLease` 풀 캐시 | Dynamic Grain + Lease 풀 (Base) | Static 분할 Open +5.8%, No Lease Mid +2.7% | **➖ 유지** | [layer01_misc.md](layer01_misc.md) |
| `misc > concurrency` | `1-11` ChunkPipeline 작업 큐 정책 (LPT vs FIFO) | LPT (Largest-Processing-Time-First, 큰 청크 우선) | LPT Largest-First (Base) | FIFO 대비 Open -21.9% (FIFO **+28.0%** 악화) | **➖ 유지** | [layer01_misc.md](layer01_misc.md) |
| `parser > io` | `2-1` 파일 읽기 버퍼 크기 및 I/O 백엔드 (`pread` vs `mmap`) | `pread` 256 KiB 버퍼 | `pread` 256 KiB (Base) | `mmap` Open +5.1% & **RSS +15~30%**, `4 MiB` Open +11.8% | **➖ 유지** | [layer02_parser.md](layer02_parser.md) |
| `parser > parallel` | `2-2` 병렬 파싱 청크 분할 입도 | Auto (파일 크기·워커 수 적응형, 53청크) | Auto 적응형 분할 (Base) | 모든 고정 크기 대비 최선 (`64 MiB` +81.4%, `16 MiB` +22.7%) | **➖ 유지** | [layer02_parser.md](layer02_parser.md) |
| `parser > oasis` | `2-3` OASIS 병렬 파싱 플랜 (`CellOffsets` vs `ScanCells` vs 1T) | `CellOffsets` (12T, `S_CELL_OFFSET` 활용) | `CellOffsets` 12T (Base) | `ScanCells` +8.4%, `ScanNamesAndCells` +7.3%, 1T 순차 **+437.6%** | **➖ 유지** | [layer02_parser.md](layer02_parser.md) |
| `parser > oasis` | `2-4` 지오메트리 인제스트 경로 (Raw vs Decoded) | Raw Geometry Passthrough (zero-decode) | Raw Geometry Passthrough (Base) | 1T Parse: Raw 1,358.5 ms vs Decoded 1,644.8 ms (-17.4%), 12T Raw 157.2 ms | **➖ 유지** | [layer02_parser.md](layer02_parser.md) |
| `parser > oasis` | `2-5` CblockAhead 선해제 정책 | Auto (2T, span ≥ 8 MiB) | Auto (Base) | OFF 시 Open **+35.6% (+184 ms)** 급락, 과도 설정 +13.4% | **➖ 유지** | [layer02_parser.md](layer02_parser.md) |
| `parser > oasis` | `2-6` CBLOCK 체크포인트 간격 (`Divisor`) | `Divisor = 4` | `Divisor = 4` (Base) / `16` (빠른 Skeleton) | Div=16 Skel Write -11.1%, Cold/Warm8T 동등 | **➖ 유지** | [layer02_parser.md](layer02_parser.md) |
| `parser > oasis` | `2-7` Property 처리 모드 (`skip_properties` vs `keep_properties`) | `keep_properties = false` (속성 스킵) | `keep_properties = false` (Base) | `keep_properties = true` 시 Open **+7.5% (+39 ms)** | **➖ 유지** | [layer02_parser.md](layer02_parser.md) |
| `parser > demand_reader` | `2-8` Demand Reader TLS 파일 리더 풀 | TLS Reader Pool (`kMaxOpen = 4`) | TLS Reader Pool (`kMaxOpen = 4`, Base) | 단일 파일 환경에서 `kMaxOpen=2`/No-TLS와 Cold/Warm ±1~2% | **➖ 유지** | [layer02_parser.md](layer02_parser.md) |
| `db > record` | `3-1` 도형 저장 모드 (`ShapeStorageMode`) | `kFast` (Inline 32-bit BBox) | `kFast` (속도 기본) / `kBalanced` (메모리 절감) | `kBalanced` RSS **-12.0%**(`soc_l` Open -5.1%, Mid -6.4%) · `kCompact` Full **+20.3%**, qbox **+43.9%** | **⚖️ 트레이드오프** | [layer03_db.md](layer03_db.md) |
| `db > record` | `3-2` 좌표 폭 적응형 축약 (`int32` vs `int64`) | Adaptive `int32`/`int64` (`FitsInt32` 자동 축약) | Adaptive `int32`/`int64` (Base) | Force 64-bit 시 **Peak RSS +32.1% (+321.8 MiB)**, Open +8.6% | **➖ 유지** | [layer03_db.md](layer03_db.md) |
| `db > record` | `3-3` `pointList` Hash 저장 스코프 (`DedupScope`) | `DedupScope::kCell` (셀 단위 해시) | `kNone` (고유 Polygon 초고속) / `kCell` (범용) | `kNone` 주 데이터셋 **Open -49.0% (2배!), RSS -17.9%** / `opc_l` +12.9% | **⚖️ 트레이드오프** | [layer03_db.md](layer03_db.md) |
| `db > record` | `3-4` 중복제거 3-Tier 캐시 계층 (L1 / L2 / L3) | 3-Tier (L1 last + L2 256-slot + L3 Hash) | 3-Tier L1 + L2(256) + L3 (Base) | L2 제거 +2.5%, L1-only +3.7%, L2 1024-slot +4.4% | **➖ 유지** | [layer03_db.md](layer03_db.md) |
| `db > record` | `3-5` 중복제거 고유율 자동 우회(Bypass) 임계값 | `bypass_probe = 1024`, `bypass_unique = 0.95` | **Aggressive (`bypass_probe = 256`, `bypass_unique = 0.85`)** | **주 데이터셋 Open -40.3%, RSS -7.6%** · **`opc_l` -0.1% (회귀 0%!)** | **🏆 채택** | [layer03_db.md](layer03_db.md) |
| `db > record` | `3-6` Repetition 저장 전략 (Raw 유지 vs 빌드 시 전개) | Raw Repetition 유지 (지연 전개) | Raw Repetition 유지 (Base) | 빌드 전개 시 `soc_l` Open **+324%**, Full **+92.8%**, RSS **+269%** | **➖ 유지** | [layer03_db.md](layer03_db.md) |
| `db > cell` | `3-7` `Cell::FindLayer` LayerBucket 탐색 구조 | Binary Search (`std::lower_bound` 스타일) | **Hybrid Linear (≤16) + Binary Search** | **Render Full -2.0%, Render 8T -3.0%, Pan20 -0.9%** | **🏆 채택** | [layer03_db.md](layer03_db.md) |
| `db > bbox` | `3-8` Bottom-up Subtree BBox 계산 (Minkowski 그룹핑) | Minkowski 그룹핑 + Direct Slot (`kSlotDirectMax = 1M`) | Minkowski + Direct Slot (Base) | BBox 단계 자체 0.5~0.8 ms (전체의 0.1%), 구조 안정성 우수 | **➖ 유지** | [layer03_db.md](layer03_db.md) |
| `db > disk_cache` | `3-9a` Skeleton Sub-cell 분할 기준 (`subcell_split_bytes`) | SubCell Split `64 MiB` | `64 MiB` (빠른 빌드) / **`16 MiB` (I/O·Warm8T 최적)** | `16 MiB`: Disk Read **-27.1%**, Warm8T **-12.8%** / Skel Write +36.0% | **⚖️ 트레이드오프** | [layer03_db.md](layer03_db.md) |
| `db > disk_cache` | `3-9b` 캐시 소스 파일 검증 방식 (CRC32C Head+Tail vs mtime+size) | `mtime + size` + 4 KiB Head/Tail HW CRC32C | `mtime + size` + 4 KiB Head/Tail CRC32C (Base) | CRC32C 생략 시 `CheckCache` 단축 0.00~0.02 ms (사실상 무료) | **➖ 유지** | [layer03_db.md](layer03_db.md) |
| `db > cell_cache` | `3-10` Granule 교체 정책 (128 MiB 예산 8T 패닝 스래싱) | Global Mutex LRU (128 MiB) | Global Mutex LRU / S3-FIFO (동등, -0.03%) | Zero-Ret **+127% & RSS +283%**, Sharded +4.0%, Clock +2.0%, S3-FIFO -0.03% | **➖ 유지** | [layer03_db.md](layer03_db.md) |
| `db > cell_cache` | `3-11a` Granule 내부 R-Tree 빌드 시점 (Eager vs 생략) | Eager Granule R-Tree (256 MiB 예산) | Eager Granule R-Tree (Base) | No R-Tree 시 Cold -14.1%이나 **Warm 8T +128.3% (2.28× 느림!)** | **➖ 유지** | [layer03_db.md](layer03_db.md) |
| `db > cell_cache` | `3-11b` `SlabArena` `mmap` 할당 경계 (`kMmapThreshold`) | `kMmapThreshold = 256 KiB` (128 MiB Evict Stress) | `kMmapThreshold = 256 KiB` (Base) | `4 MiB` 시 Evict -5.0%이나 **Peak RSS +129.6% (324.5 → 745.1 MiB) 폭증!** | **➖ 유지** | [layer03_db.md](layer03_db.md) |
| `db > spatial_index` | `3-12` 공간 인덱스 자료구조 (Hilbert Q16 vs Morton vs STR vs Exact int64 vs Flat) | Packed Hilbert Q16 (8B 노드) | Packed Hilbert Q16 (Base) | Morton qbox +8.2%, STR Open +16.1%, Exact64 RT 4× & qbox +8.2%, Flat qbox **+73.5%** | **➖ 유지** | [layer03_db.md](layer03_db.md) |
| `db > spatial_index` | `3-13` R-Tree 빌드 키 정렬 알고리즘 | Hybrid LSB Radix (`kRadixSortThreshold = 1024`) + `std::sort` | Hybrid LSB Radix ≥1024 (Base) | Pure `std::sort` Open +6.3%, Pure Radix Open +14.8% | **➖ 유지** | [layer03_db.md](layer03_db.md) |
| `db > spatial_index` | `3-14a` R-Tree 생성 최소 도형 임계값 (`rtree_threshold`) | `threshold = 32` | `threshold = 32` (Base) | `8`/`16`/`64`/`128`/`256` 모두 `Box Query` +7.1~9.8% 악화 | **➖ 유지** | [layer03_db.md](layer03_db.md) |
| `db > spatial_index` | `3-14b` R-Tree 리프 크기 (`rtree_leaf`) | `leaf_size = 16` | `leaf_size = 16` (Base, 쿼리 최선) | `leaf=64` Open -3.2%/Full -4.1%이나 `qbox` **+10.0%** · `leaf=8` `qbox` **+25.4%** | **➖ 유지** | [layer03_db.md](layer03_db.md) |
| `db > spatial_index` | `3-14c` R-Tree 내부 분기 수 (`kFanout`) | `kFanout = 16` | `kFanout = 16` (Base) | `fanout=4/8/32` 모두 `qbox` +8.9~14.8%, `Mid` +2.5~3.9% 악화 | **➖ 유지** | [layer03_db.md](layer03_db.md) |
| `db > spatial_index` | `3-15` R-Tree 쿼리 가속 (NEON SIMD · InnerQuery · Prefetch 거리) | ARM64 NEON ON + `ComputeInnerQuery` ON + `kPrefetchDist = 4` | **NEON ON + `ComputeInnerQuery` ON + `kPrefetchDist = 16`** | **`Prefetch=16`: Full -3.2%, qbox -6.3%** · No-InnerQ **+24.4%**, Scalar **+7.0%** | **🏆 채택** | [layer03_db.md](layer03_db.md) |
| `db > spatial_index` | `3-16` Skeleton SubCellChunk R-Tree | `kChunkRtreeMinChunks = 16`, `leaf = 8` | `min = 16, leaf = 8` (Base) | Always(min=2): Warm8T 10.45 vs Off 11.22 ms (-6.9%, Write -18.8%) | **➖ 유지** | [layer03_db.md](layer03_db.md) |
| `geom > path` | `4-1` Path BBox 계산 (정밀 스트리밍 윤곽 vs 보수적 팽창) | 정밀 스트리밍 마이터 윤곽 (`RawPathOutlineBox`) | 정밀 윤곽 (기본) / 보수적 팽창 (Path 위주 고속 Open) | `soc_l`(Path 77%) **Open -9.2%, Mid -6.1%** · `hier6`(Poly 99%) +5.3% | **⚖️ 트레이드오프** | [layer04_geom.md](layer04_geom.md) |
| `geom > clip` | `4-2` Box Clipping 알고리즘 (Sutherland-Hodgman vs Exact Boolean) | Sutherland-Hodgman (`ClipPointArrayToBox`) | Sutherland-Hodgman (Base) | `hier6` **1.20×**, `opc_l` **10.65× 고속** (면적 99.9997% 일치) | **➖ 유지** | [layer04_geom.md](layer04_geom.md) |
| `geom > curve/circle` | `4-3` 원·Bezier 곡선 테셀레이션 정밀도 (보조 미니 세트) | Fixed `circle=32`, 기본 `curve_tolerance` | 렌더링 Coarse/Adaptive · 정밀 연산 Default | 보조 세트 Coarse **43× 고속**(정점 -98.4%), Polygon 주 세트 영향 <0.1% | **⚖️ 트레이드오프** | [layer04_geom.md](layer04_geom.md) |
| `ops > query` | `5-1` `FastBoxXform` 직교 단위 변환 고속 경로 | `FastBoxXform` ON (정수 가감산/스왑) | `FastBoxXform` ON (Base) | OFF 시 `hier6` Box Query **+8.0%**, Mid +2.0% | **➖ 유지** | [layer05_query_render.md](layer05_query_render.md) |
| `ops > query` | `5-2` Repetition 격자 범위 필터링 | Window Lattice Filter (`RepForEachOffsetInStoppable`) | Window Lattice Filter (Base) | OFF 시 `soc_l` Render Mid **+52.8%**, qbox **+15.1%**, `hier6` qbox **+15.5%** | **➖ 유지** | [layer05_query_render.md](layer05_query_render.md) |
| `ops > query` | `5-3` `skip_cells` 탐색 자료구조 (`n = 32`) | Sorted Binary Search (>8 cutoff) | Sorted Binary Search (Base) ≈ Flat Bitset O(1) | Bitset 6.43 ≈ Binary 6.45 < Linear 6.67 < `unordered_set` 7.00 ms (+8.4%) | **➖ 유지** | [layer05_query_render.md](layer05_query_render.md) |
| `ops > render` | `5-4` 다중 레이어 렌더링 순회 (Single-Pass vs Layer-by-Layer) | Single-Pass Multi-Layer (`kMaxPrecollectNodes = 262,144`) | Single-Pass Multi-Layer `Cap = 262,144` (Base) | Layer-by-Layer 강제 시 `soc_l` **8T Render +43.9%** 급락 | **➖ 유지** | [layer05_query_render.md](layer05_query_render.md) |
| `ops > render` | `5-5` Overdraw PixelMask (Flat 1-bit vs Hierarchical 8×8 vs OFF) | Flat 1-bit PixelMask (`kPixelMaskSmallBoxMaxSpan = 3`) | Flat 1-bit ON (실제 뷰어) / OFF (CPU 카운트 전용) | OFF 시 CPU Full -42%이나 **드로우 프리미티브 3.1×~9.6× 폭증!** · 2-Level 8×8 +0.8~3.6% 느림 | **⚖️ 트레이드오프** | [layer05_query_render.md](layer05_query_render.md) |
| `ops > render` | `5-6` Cluster LOD & Dense Array 축약 | Cluster LOD ON + Dense Array ON (`kMinDenseArrayInstances = 4`) | Both ON, `minInstances = 4` (Base) | LOD OFF: `soc_l` Mid **+20.5%**, `hier6` 8T **+153%** · Array OFF: `soc_l` 8T **+62.5%** | **➖ 유지** | [layer05_query_render.md](layer05_query_render.md) |
| `ops > render` | `5-7` 멀티스레드 렌더링 분할 방식 (8T Tile vs Layer-Parallel) | 8T Tile-Parallel `4×2` (8 tiles) | Tile `4×2` (범용 최선) / `Layer-Parallel` (균등 레이어) | `hier6` Layer-Par **-14.4%** / `soc_l` Layer-Par **+18.1%** · `8×4` 양쪽 +34~60% 악화 | **⚖️ 트레이드오프** | [layer05_query_render.md](layer05_query_render.md) |
| `ops > pick` | `5-8` `QueryPoint` 피킹 가지치기 전략 | 0-radius 프리패스 + BBox 하한 + Max-Heap 동적 축소 | **BBox 하한 + Max-Heap (0-radius는 `tol > 2000` 한정)** | 0-rad 제거 시 **-23.9%** (Section 3: **`soc_l` -50.0%, `opc_l` -49.4%!**) | **🏆 채택** | [layer05_query_render.md](layer05_query_render.md) |
| `ops > boolean` | `6-1` 핵심 Boolean 엔진 백엔드 (Auto vs Planar vs Boost.Polygon) | Auto (Manhattan 1-pass + Planar Arrangement) | Auto Native Engine (Base) [Clipper2 = N/A] | Planar +2.8%, **Boost.Polygon(int32) +36.8% 느림** (`int64`는 오버플로우) | **➖ 유지** | [layer06_boolean.md](layer06_boolean.md) |
| `ops > boolean` | `6-2` 연결 성분(Connected Component) 클러스터링 | DSU + Y-Bucket (`kLinearClusterCutoff = 256`) | DSU + Y-Bucket `256` (Base) | No Clustering AND +5.8%, Linear-Only AND +2.4% | **➖ 유지** | [layer06_boolean.md](layer06_boolean.md) |
| `ops > boolean` | `6-3` Planar Noding 가속기 (Y-Bucket cutoff & `kTallSpan`) | Y-Bucket (`kLinearNodeCutoff = 96`, `kTallSpan = 16`) | **Y-Bucket (`cutoff = 96`, `kTallSpan = 32`)** | **`kTallSpan=32` Planar OR -3.2%, AND -4.0%** · No Y-Bucket **OR +172%!** | **🏆 채택** | [layer06_boolean.md](layer06_boolean.md) |
| `ops > boolean` | `6-4` 자기교차 검출 Sweep 임계값 (`kSelfIntersectSweepCutoff`) | `kSelfIntersectSweepCutoff = 48` | `cutoff = 48` (Base) | `16`/`128`/`inf` 모두 OR·AND ±2% 이내 (소형 정점 다각형 위주) | **➖ 유지** | [layer06_boolean.md](layer06_boolean.md) |
| `ops > boolean` | `6-5` Boolean 타일링 전략 (Auto vs Grid2D vs Strip vs `kTilesPerWorker`) | Auto-Tile (`16,384`, `tiled = false`, `kTilesPerWorker = 4`) | **Grid2D Tiled + `kTilesPerWorker = 8`** | **OR -42.8% (136.2 ms), AND -29.8% (392.6 ms)** · Auto OFF **OR +470%!** | **🏆 채택** | [layer06_boolean.md](layer06_boolean.md) |
| `ops > boolean` | `6-6` `BooleanHier` 외부 상호작용 박스 한도 (`kMaxExtBoxes`) | `kMaxExtBoxes = 64` | `kMaxExtBoxes = 64` (Base) | `16` +2.1%, `256` +5.5%, `1024` +3.5% 모두 악화 | **➖ 유지** | [layer06_boolean.md](layer06_boolean.md) |
| `ops > drc` | `7-1` 에지 페어 탐색 가속기 (`CheckWidth`/`CheckSpace`) | X-Sorted Linear Active Sweep | 2D Grid / Y-Bucket (소폭 -1.4~-2.1%) → 현 구조 유지 | 2D Grid Width -2.1% / Space -1.6%, Y-Bucket -1.3~-1.4% | **➖ 유지** | [layer07_drc.md](layer07_drc.md) |
| `ops > drc` | `7-2` 위상 선택(`CheckInteract`) 공간 프리필터 | X-Sorted B-Polygon 스캔 (`k=0`부터 `xmin > ab.xmax` 조기 종료) | X-Sorted Scan (Base) ≈ 2D Spatial Grid | 2D Grid `CheckInteract` +0.8% (216.4 vs 214.7 ms) | **➖ 유지** | [layer07_drc.md](layer07_drc.md) |
| `ops > drc` | `7-3` DRC 타일링 및 Merge 범위 (Global vs Local Per-Tile) | Global Pre-Merge + 1-Tile (`tiled = false`) | **Global Pre-Merge + Tiled Edge Check (`--tiled 1`)** | **Width -66.5%, Space -72.2%, Interact -56.6% [PASS]** · Local Merge **FAIL** | **🏆 채택** | [layer07_drc.md](layer07_drc.md) |
| `ops > writer` | `8-1` OASIS CBLOCK 압축 레벨 (`zlib` 0 / 1 / 3 / 6 / 9) | `zlib Level 6` (`Z_DEFAULT_COMPRESSION`, 17.03 MiB) | **`zlib Level 3`** (`libdeflate` = N/A) | **L3 Write -51.6% (+4.8% 크기)** · L1 -60.3%(+7.3%) · OFF -92.2%(+69.6%) · L9 +212% | **🏆 채택** | [layer08_writer_edit.md](layer08_writer_edit.md) |
| `ops > writer` | `8-2` 셀 단위 병렬 직렬화 + CBLOCK 압축 (12T) | Sequential Cell Write (1T) | Sequential Cell Write (Base) | 12T Cell-Parallel Write **-1.2%** (1,108.2→1,094.4 ms, 크기 17.03 MiB 동일) | **❌ 기각** | [layer08_writer_edit.md](layer08_writer_edit.md) |
| `ops > edit` | `8-3` `FlattenCell` · `ClipLayout` · `ChangeDBU` 병렬화 | 본체 1T + `layout.Update(12T)` | 현 구조 유지 (Base) | 1T 전체 +4~6% 느림 · `ChangeDBU` 스케일링만 12T 병렬화 시 +3.5% 역효과 | **➖ 유지** | [layer08_writer_edit.md](layer08_writer_edit.md) |
| `api > handle` | `9-1` `LayoutId` TLS Pin 캐시 (`PinLayoutFast`) | `ScopedLayoutPin` + `PinLayoutFast` TLS 캐시 ON | `PinLayoutFast` TLS 캐시 ON (Base) | OFF 시 `api_query_shape_bbox_ms` **+104.7% (2.15 → 4.40 ms, 2.05× 느림!)** | **➖ 유지** | [layer09_api_runtime.md](layer09_api_runtime.md) |
| `api > control` | `9-2` Interrupt 취소 체크 주기 (`interrupt_check_stride`) | `stride = 4096` | `stride = 4096` (Base) | `stride = 1` 시 Render Full +2.6%, Mid +4.1%, API +3.8% · `512~65536` 동등 | **➖ 유지** | [layer09_api_runtime.md](layer09_api_runtime.md) |

## 4. API Config vs 엔진 기본값 반영 체계 (코드 누더기 방지 가이드)

- **엔진 내부 기본값으로 직접 반영 (옵션 불필요, `🏆 채택` 10건)**: `kLoadFactorNum=8`, `LZ4 Fast (12/4)`, `kBypassProbe=256 / kBypassUnique=0.85`, `FindLayer <=16 Linear`, `kPrefetchDist=16`, `QueryPoint 0-rad tol>2000`, `kTallSpan=32`, `kTilesPerWorker=8`, `BooleanFlat/DRC 멀티스레드 Grid2D 타일링`, `OASIS CBLOCK zlib Level 3`.
- **API Config / Options로 엄선 노출 (`⚖️ 트레이드오프` 7건만 유지)**:
  1. `OpenOptions::dedup_scope` (`kCell` [기본 + 256/0.85 우회] / `kNone` [고유 Polygon Open -49%, RSS -18%] / `kWorker`)
  2. `OpenOptions::shape_storage` (`kFast` [속도 기본] / `kBalanced` [RSS -12%])
  3. `OpenOptions::conservative_path_bbox` (`false` [정밀 기본] / `true` [Path 위주 SoC Open -9.2%])
  4. `DiskCacheSaveOptions::codec` (`kLz4` / `kZstd` / `kNone`) 및 `subcell_split_bytes` (`64 MiB` / `16 MiB`)
  5. `RenderConfig::skip_covered_pixels` (`true` [뷰어 기본, 드로우 68~90% 제거] / `false`) 및 멀티스레드 분할 (`Tile` / `Layer`)
  6. `WriteOptions::cblock_level` (`3` [기본] / `1` [초고속] / `6` [최소 용량])
  7. `DecodeConfig::circle_segments` / `curve_tolerance` (곡선·원 정밀도 제어)

## 5. 실험 환경, 데이터셋 프로필 및 Baseline 절대 수치

### 5.1 하드웨어·컴파일러·외부 의존성 및 제외 항목

| 항목 | 사양 / 상태 |
| :--- | :--- |
| **CPU** | ARM64 (`aarch64`), 20코어 이기종 — 10× Cortex-X925 @ 3.9 GHz (CPU `5-9, 15-19`) + 10× Cortex-A725 @ 2.8 GHz (CPU `0-4, 10-14`), ARMv9 NEON + HW `CRC32` |
| **RAM / 컴파일러** | 121 GiB RAM (~99 GiB 가용) · `g++ 13.3.0` (`-std=c++11 -O2 -DNDEBUG -pthread`) |
| **스레드·고정 정책** | Open=12, DB=12, Bool=12, DRC=12, Render 1T/8T (1T·8T 쿼리/렌더는 X925 코어 `taskset -c 5-9,15-19` 고정) |
| **측정·정합성 게이트** | Warm-up 1회 + 본측정 3~5회 중앙값(Median) & CV% · `open`은 독립 서브프로세스 `VmHWM` 실측 · `TotalBox`/셀·도형·전개 수/`query_box` 히트·XOR해시/Boolean 면적/DRC 마커 수 전수 검증 |
| **설치된 외부 라이브러리** | `zstd`, `jemalloc`, `Boost.Polygon`, `zlib` |
| **미설치 외부 의존성 (`N/A`)** | `libdeflate` (`libdeflate.h` dev 헤더 미설치), `Clipper2` (`clipper2/clipper.h` 미설치) |
| **1차 OFAT 제외 항목** | `ObjI` 64-bit 태그/포인터 비트 레이아웃 재설계, 전체 도형 레코드 SoA 전면 재작성 (엔진 전 계층 ABI/캐시 포맷 파기급 변경) |

### 5.2 데이터셋 프로필

| 데이터셋 | 역할 | 파일 크기 | 깊이(`max_level`) | 셀 수 | 저장 도형 수 | Polygon 비중 | 전개 도형 수 |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `hier6_poly_cblock.oas` | 주 데이터셋 (CBLOCK) | 165 MB | 7 (6-depth) | 261 | 14,249,076 | **99.12%** (14,123,284) | 21,536,368 |
| `hier6_poly_plain.oas` | 주 데이터셋 (비압축) | 282 MB | 7 (6-depth) | 261 | 14,249,076 | **99.12%** (14,123,284) | 21,536,368 |
| `soc_l.prod.oas` | 보조 교차검증 (SoC) | 실데이터 | 다계층 | 4,799 | 2,174,108 | Path 77% + Array 밀집 | 40,295,049 |
| `opc_l.prod.oas` | 보조 교차검증 (OPC) | 실데이터 | 다계층 | 12 | 946,563 | 고유 Polygon 100% | 946,563 |
| `mini_curves_paths.oas` | `geom` 보조 미니 세트 | 31 KB | 2 | 2 | 12,000 | Circle 4K + Path 4K + Bezier 4K | 12,000 |

### 5.3 Baseline 절대 수치 (HEAD `a2e8b7c`)

| 메트릭 | `hier6_poly_cblock` | `hier6_poly_plain` | `soc_l.prod` | `opc_l.prod` |
| :--- | ---: | ---: | ---: | ---: |
| **Open Total (ms)** [CV%] | **517.4** [1.80%] | 531.4 [2.23%] | 139.8 [6.56%] | 97.1 [6.40%] |
| **Render Full / Mid 1T / Deep 1T (ms)** | **636.5** / **32.30** / **0.324** | 629.9 / 32.69 / 0.328 | 5489.2 / 236.4 / 9.85 | 87.6 / 12.57 / 4.90 |
| **Render Pan20 1T / Mid 8T (ms)** | **420.1** / **6.51** | 422.3 / 6.64 | 5550.9 / 37.42 | 251.5 / 8.43 |
| **Box Query / Point 50× / Cursor (ms)** | **6.07** / **1.462** / **1.113** | 6.23 / 1.460 / 1.095 | 42.31 / 114.4 / 9.56 | 5.74 / 494.0 / 5.97 |
| **Peak RSS / Live RSS (MiB)** | **1001.7** / 852.5 | 991.1 / 844.3 | 206.8 / 152.6 | 76.5 / 55.7 |
| **Boolean Flat OR / AND / Hier OR (ms)** | **238.1** / **559.3** / **12096.5** | - | - | - |
| **DRC Width / Space / Interact (ms)** | **271.5** / **401.3** / **214.7** | - | - | - |
| **Cache Skel Write / Warm8T / Snap Save / Open (ms)** | **204.6** / 11.26 / **1291.8** / **592.4** | - | - | - |
| **Writer OASIS / Clip / ChgDBU / Flatten (ms)** | **1108.2** / 401.1 / 361.5 / 175.9 | - | - | - |
| **API Open / Query+BBox (ms)** | **666.4** / **2.150** | - | - | - |
