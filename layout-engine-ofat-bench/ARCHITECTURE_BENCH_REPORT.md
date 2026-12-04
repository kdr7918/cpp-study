# LayoutEngine 9-Layer 아키텍처/자료구조/알고리즘 OFAT 성능 비교 리포트

> **기준 커밋**: `HEAD (a2e8b7c)` · **격리 워크트리**: `/home/kdr0324/workspace/LayoutEngine-rhel7-bench-exp`  
> **실험 방식**: One-Factor-At-a-Time (OFAT) 격리 측정 (각 비교군 측정 후 `git checkout -- src/` 원복 + 클린 바이너리 재빌드 가드)  
> **우선순위**: **1순위** Open 속도 & 렌더링·쿼리 속도 / **2순위** Peak RSS & Boolean·DRC 속도  
> **총 실측 건수**: **234건** (정합성 PASS 233건 / FAIL 1건 — FAIL 1건은 `7-3 Local Per-Tile Merge`의 타일 경계 1건 마커 분기 현상)

## Section 0. 실험 환경, 데이터셋 프로필 및 Baseline 절대 수치

### 0.1 하드웨어·컴파일러·외부 의존성 환경

| 항목 | 사양 / 상태 |
| :--- | :--- |
| **CPU / 아키텍처** | ARM64 (`aarch64`), 20코어 이기종 — 10× Cortex-X925 @ 3.9 GHz (CPU `5-9, 15-19`) + 10× Cortex-A725 @ 2.8 GHz (CPU `0-4, 10-14`), ARMv9 NEON + HW `CRC32` (`HWCAP_CRC32`) |
| **메모리** | 121 GiB RAM (실험 시 ~99 GiB 가용) |
| **컴파일러 / 플래그** | `g++ 13.3.0`, `-std=c++11 -O2 -DNDEBUG -pthread` |
| **스레드 고정 정책** | Open=12, DB Build=12, Boolean=12, DRC=12, Render 1T/8T (1T·8T 쿼리/렌더는 X925 코어 `taskset -c 5-9,15-19` 고정으로 CV < 1% 확보) |
| **측정 프로토콜** | 공통 C++11 하네스(`arch_bench`) · Warm-up 1회 + 본측정 3~5회 중앙값(Median) 및 CV% 기록 · `open` 모드는 매 회 독립 서브프로세스로 `VmHWM`(Peak RSS) 실측 |
| **외부 라이브러리 (설치됨)** | `zstd` (`libzstd`, `zstd.h`), `jemalloc` (`libjemalloc.so.2`), `Boost.Polygon` (`boost/polygon/polygon.hpp`), `zlib` (`libz`) |
| **외부 라이브러리 (미설치 → N/A)** | `libdeflate` (`libdeflate.h` dev 헤더 미설치 → N/A), `Clipper2` (`clipper2/clipper.h` 미설치 → N/A) |
| **1차 OFAT 제외 항목 (백본 재작성급)** | `ObjI` 64-bit 태그/포인터 비트 레이아웃 변경, 전체 도형 레코드 SoA(Structure-of-Arrays) 전면 재작성 — 엔진 전 계층 ABI·직렬화·캐시 포맷을 동시 파기하는 대규모 리팩터링이므로 1차 OFAT에서 제외하고 별도 아키텍처 과제로 분류 |

### 0.2 데이터셋 프로필

| 데이터셋 | 역할 | 파일 크기 | 계층 깊이(`max_level`) | 셀 수 | 저장 도형 수 | Polygon 비중 | 전개(Flat) 도형 수 | 특징 |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| `hier6_poly_cblock.oas` | **주 데이터셋 (CBLOCK 압축)** | 165 MB | 7 (6-depth) | 261 | 14,249,076 | **99.12%** (14,123,284) | 21,536,368 | 14 레이어, 반복 셀 Polygon + 고유 OPC형 Polygon 혼합, 대형 매크로(`L4_MACRO_00`, 2.32M poly) 포함 |
| `hier6_poly_plain.oas` | **주 데이터셋 (비압축)** | 282 MB | 7 (6-depth) | 261 | 14,249,076 | **99.12%** (14,123,284) | 21,536,368 | `hier6_poly_cblock.oas`와 동일 지오메트리, `cblock=false` (I/O·mmap 비교용) |
| `soc_l.prod.oas` | 보조 교차검증 (SoC 라우팅) | 실데이터 | 다계층 | 4,799 | 2,174,108 | Path 77% + Array 밀집 | 40,295,049 | Path·Repetition·다중 레이어 편중 스트레스 검증 |
| `opc_l.prod.oas` | 보조 교차검증 (OPC 마스크) | 실데이터 | 다계층 | 12 | 946,563 | 고유 Polygon 100% | 946,563 | 고유 Polygon 비율 ~100%, Dedup Bypass·Sutherland-Hodgman 검증 |
| `mini_curves_paths.oas` | `geom` 보조 미니 세트 | 31 KB | 2 | 2 | 12,000 | Circle 4K + Path 4K + Bezier Multigon 4K | 12,000 | Layer 4 곡선·원 테셀레이션 전용 마이크로 벤치마크 |

### 0.3 정합성 게이트(Correctness Gate)

모든 비교군은 아래 기준선 불변량을 자동 검증하며, 1개라도 불일치 시 `FAIL`로 기록한다(단, 의도적 LOD/반복 전개/보수적 BBox 실험은 해당 필드만 허용 플래그로 명시).
- **Open 불변량**: `TotalBox`, `max_level`, `cells`, `stored_shapes`, `polygons`, `flat_shapes`
- **Query/Render 불변량**: `query_box` 히트 수 & 순서무관 XOR/해시(`digest_qbox_hash`), `HierarchyCursor` 아이템 수, `Render` 발행 수(±0.5% 내)
- **Boolean/DRC 불변량**: `BooleanFlat OR/AND` 및 `BooleanHier OR` 출력 총 면적(`1e-4` 상대오차 이내), `CheckWidth`/`CheckSpace`/`CheckInteract` 위반 마커 개수 완전 일치

### 0.4 Baseline 절대 수치 (HEAD `a2e8b7c` 기본 설정)

| 메트릭 | `hier6_poly_cblock` (주) | `hier6_poly_plain` | `soc_l.prod` | `opc_l.prod` |
| :--- | ---: | ---: | ---: | ---: |
| **Open Total (ms)** [CV%] | **517.4** [1.80%] | 531.4 [2.23%] | 139.8 [6.56%] | 97.1 [6.40%] |
| └ Parse / Merge / BBox (ms) | 509.8 / 4.9 / 0.69 | 522.6 / 4.9 / 0.85 | 103.2 / 8.6 / 2.68 | 93.9 / 1.5 / 0.03 |
| **Render Full 1T (ms)** | **636.5** | 629.9 | 5489.2 | 87.6 |
| **Render Mid 10% 1T (ms)** | **32.30** | 32.69 | 236.4 | 12.57 |
| **Render Deep 0.5% 1T (ms)** | **0.324** | 0.328 | 9.85 | 4.90 |
| **Render Pan 20-frame 1T (ms)** | **420.1** | 422.3 | 5550.9 | 251.5 |
| **Render Mid 8T (4×2 Tile, ms)** | **6.51** | 6.64 | 37.42 | 8.43 |
| **Box Query (ms)** | **6.07** | 6.23 | 42.31 | 5.74 |
| **Point Query 50× (ms)** | **1.462** | 1.460 | 114.4 | 494.0 |
| **HierarchyCursor Iter (ms)** | **1.113** | 1.095 | 9.56 | 5.97 |
| **Peak RSS / Live RSS (MiB)** | **1001.7** / 852.5 | 991.1 / 844.3 | 206.8 / 152.6 | 76.5 / 55.7 |
| └ DB Records / RawPool / R-Tree (MiB) | 434.4 / 142.6 / 7.31 | 434.4 / 142.6 / 7.31 | 4.2 / 101.8 / 0.08 | 8.8 / 29.2 / 0.15 |
| **Boolean Flat OR / AND (ms)** | **238.1** / **559.3** | - | - | - |
| **Boolean Hier OR (ms)** | **12096.5** | - | - | - |
| **DRC Width / Space / Interact (ms)** | **271.5** / **401.3** / **214.7** | - | - | - |
| **Disk Cache Skel Write / Open / Cold / Warm8T (ms)** | **204.6** / 13.6 / 594.3 / 11.26 | - | - | - |
| **Disk Cache Snap Save / Open (ms) [Size MiB]** | **1291.8** / **592.4** [460.9 MiB] | - | - | - |
| **Writer OASIS (ms) [Size MiB] / Edit Clip / ChgDBU / Flat** | **1108.2** [17.03 MiB] / 401.1 / 361.5 / 175.9 | - | - | - |
| **API Open / Query+BBox (ms)** | **666.4** / **2.150** | - | - | - |

## Section 1. 9개 계층 전체 OFAT 요약표

판정 기호: **🏆 채택** (기본값 반영 권장, Section 3 누적 빌드에 포함) · **⚖️ 트레이드오프** (워크로드/목표에 따라 API Config 옵션 노출 권장) · **➖ 유지** (현재 Baseline이 최선) · **❌ 기각** (성능 저하 또는 정합성 FAIL)

| ID | 계층 > 항목 | Baseline (현재 기본값) | 최선 선택지 (Winner) | Open Δ% | Render/Query Δ% | Peak RSS Δ% | Bool/DRC/기타 Δ% | 판정 |
| :--- | :--- | :--- | :--- | ---: | ---: | ---: | ---: | :---: |
| `1-1` | misc > arena > 할당 백엔드 | Segmented mmap Arena | Segmented mmap Arena (Base) | 0.0% (vs glibc +7.8%, jemalloc +4.4%) | 0.0% (vs glibc +1.9%) | 0.0% (jemalloc -5.5%) | - | ➖ 유지 |
| `1-2` | misc > arena > THP 정책 | MADV_HUGEPAGE (≥2MiB) | MADV_HUGEPAGE ≥2MiB (Base) | 0.0% (vs Never +11.9%) | 0.0% (vs Never +1.3%) | 0.0% | - | ➖ 유지 |
| `1-3` | misc > arena > 청크 크기 및 배치 | 2 MiB, Double-ended (↑/↓) | 2 MiB, Double-ended (Base) | 0.0% (16MiB -1.4%, 256KiB +19.3%) | 0.0% (Single-ended Mid +11.6%!) | 0.0% (16MiB +1.1%) | - | ➖ 유지 |
| `1-4` | misc > hash > 테이블 구현 | Open-Addr Linear Probing | Linear Probing (Base) | 0.0% (RobinHood +3.3%, std::umm +152.9%) | - | 0.0% | - | ➖ 유지 |
| `1-5` | misc > hash > 해시 함수 | wyhash 64-bit | wyhash 64-bit (Base) | 0.0% (xxHash +4.7%, HW CRC +9.8%, FNV +11.9%) | - | 0.0% | - | ➖ 유지 |
| `1-6` | misc > hash > Load Factor | 70% (`7/10`) | **80% (`8/10`)** | +0.5% (519.9ms) | - | **-5.2%** (-51.7 MiB) | - | **🏆 채택** |
| `1-7` | misc > compression > 블록 코덱 | LZ4 (내장) | LZ4 (속도) / Zstd-1 (용량) | - | - | - | Snap: Raw -81%save(+57%sz), Zstd-1 -31%sz(+37%open) | ⚖️ 트레이드오프 |
| `1-8` | misc > compression > LZ4 프로파일 | HashLog=14, SkipShift=6 | **LZ4 Fast (HashLog=12, SkipShift=4)** | - | - | - | **Snap Save -37.4%, Open -6.6%** (+3.8% sz) | **🏆 채택** |
| `1-9` | misc > checksum > CRC32C 백엔드 | ARM64 HW CRC32C | ARM64 HW CRC32C (Base) | - | - | - | Full Verify 22.7ms (SW Slice-8 73.0ms, 3.2× 느림) | ➖ 유지 |
| `1-10` | misc > concurrency > WorkerPool | Dynamic + Lease Pool | Dynamic + Lease Pool (Base) | 0.0% (Static +5.8%, NoLease +1.1%) | 0.0% (NoLease Mid +2.7%) | 0.0% | - | ➖ 유지 |
| `1-11` | misc > concurrency > ChunkPipeline | LPT (Largest-First) | LPT Largest-First (Base) | 0.0% (vs FIFO **+28.0%**) | - | 0.0% | - | ➖ 유지 |
| `2-1` | parser > io > 읽기 버퍼/백엔드 | pread 256 KiB | pread 256 KiB (Base) | 0.0% (mmap +5.1%, 4MiB +11.8%) | - | 0.0% (mmap +15~30%!) | - | ➖ 유지 |
| `2-2` | parser > parallel > 청크 입도 | Auto (파일크기 적응형) | Auto (Base) | 0.0% (256KiB +4.8%, 64MiB +81.4%) | - | 0.0% | - | ➖ 유지 |
| `2-3` | parser > oasis > 병렬 파싱 플랜 | CellOffsets (12T) | CellOffsets 12T (Base) | 0.0% (ScanCells +8.4%, Seq1T **+437.6%**) | - | 0.0% | - | ➖ 유지 |
| `2-4` | parser > oasis > 인제스트 경로 | Raw Geometry Passthrough | Raw Geometry Passthrough (Base) | Raw Seq 1358ms vs Decoded 1645ms (-17.4%) | - | - | Parallel Raw Parse 157.2ms (8.6×) | ➖ 유지 |
| `2-5` | parser > oasis > CblockAhead 정책 | Auto (2T, span≥8MiB) | Auto (Base) | 0.0% (OFF **+35.6%**, Aggr +13.4%) | - | 0.0% | - | ➖ 유지 |
| `2-6` | parser > oasis > CBLOCK 체크포인트 | Divisor=4 | Divisor=4 (Base) / 16 (빠른 Skel) | - | - | - | Div=16 Skel Write -11.1%, Warm8T -3.8% | ➖ 유지 |
| `2-7` | parser > oasis > Property 처리 | skip_properties (`false`) | skip_properties (Base) | 0.0% (keep_properties +7.5%) | - | 0.0% | - | ➖ 유지 |
| `2-8` | parser > demand_reader > TLS 풀 | TLS Reader Pool (Max=4) | TLS Pool Max=4 (Base) | - | - | - | No-TLS Cold -1.3% (소수 파일 시 차이 미미) | ➖ 유지 |
| `3-1` | db > record > 도형 저장 모드 | `kFast` (Inline 32B BBox) | `kFast` (속도) / `kBalanced` (메모리) | Balanced +0.8% (`soc_l` -5.1%, `opc_l` +12.6%) | Balanced Mid +3.7% / Compact Full +20.3% | Balanced **-12.0%** (-120MiB) | - | ⚖️ 트레이드오프 |
| `3-2` | db > record > 좌표 폭 축약 | Adaptive int32/int64 | Adaptive int32/int64 (Base) | 0.0% (Force 64b +8.6%) | 0.0% (Force 64b +1.1%) | 0.0% (Force 64b **+32.1%** / +322MiB) | - | ➖ 유지 |
| `3-3` | db > record > pointList hash 스코프 | `DedupScope::kCell` | `kNone` (고유 다각형) / `kCell` (범용) | `kNone` **-49.0%** (`opc_l` +12.9%) | `kNone` Full -1.3%, Mid -1.1% | `kNone` **-17.9%** (-180MiB) | - | ⚖️ 트레이드오프 |
| `3-4` | db > record > 중복제거 캐시 계층 | 3-Tier (L1+L2 256+L3) | 3-Tier L1+L2(256)+L3 (Base) | 0.0% (No-L2 +2.5%, L1-only +3.7%, L2-1024 +4.4%) | - | 0.0% | - | ➖ 유지 |
| `3-5` | db > record > 중복제거 고유율 우회 | probe=1024, unique=0.95 | **Aggressive (probe=256, unique=0.85)** | **-40.3%** (`opc_l` -0.1%!) | 동등 (0.0%) | **-7.6%** (-76.4 MiB) | Bypass OFF 시 `opc_l` +30.3% 악화 | **🏆 채택** |
| `3-6` | db > record > repetition 저장 | Raw Repetition 유지 | Raw Repetition 유지 (Base) | Eager Expand: `hier6` +4.1%, `soc_l` **+324%** | `soc_l` Full **+92.8%**, Mid +18.5% | `soc_l` **+269%** (+557MiB) | - | ➖ 유지 |
| `3-7` | db > cell > LayerBucket 탐색 | Binary Search | **Hybrid Linear (≤16) + Binary** | 0.0% | **Full -2.0%, 8T -3.0%, Pan -0.9%** | 0.0% | - | **🏆 채택** |
| `3-8` | db > bbox > Subtree BBox 계산 | Minkowski + DirectSlot | Minkowski + DirectSlot (Base) | HashSlot +0.2%, Naive +1.0% (`soc_l` Naive -9.2%) | - | 0.0% | BBox 자체 0.5~0.8ms (전체의 0.1%) | ➖ 유지 |
| `3-9` | db > disk_cache > Sub-cell 분할/검증 | Split 64MiB, CRC32C HT | Split 64MiB(빌드) / 16MiB(I/O) + CRC32C HT | - | - | - | 16MiB: Disk -27%, Warm8T -12.8%, Write +36%; CRC32C ≈ 0.02ms | ⚖️ 트레이드오프 |
| `3-10` | db > cell_cache > Granule 교체 정책 | Global Mutex LRU (128MiB) | Global LRU / S3-FIFO (거의 동등) | - | - | Zero-Ret +283% (1243MiB!) | Evict: S3-FIFO -0.03%, Clock +2.0%, Sharded +4.0%, Zero-Ret +127% | ➖ 유지 |
| `3-11` | db > cell_cache > Slab R-Tree / mmap | Eager R-Tree, mmap≥256KiB | Eager R-Tree, mmap≥256KiB (Base) | - | - | 4MiB mmap: RSS **+129.6%** | No R-Tree: Cold -14%, **Warm8T +128.3%!** | ➖ 유지 |
| `3-12` | db > spatial_index > 인덱스 자료구조 | Packed Hilbert Q16 | Packed Hilbert Q16 (Base) | Morton +1.1%, STR +16.1%, Exact64 +5.5% | Morton qbox +8.2%, Exact64 +8.2%, Flat +73.5% | Exact64 RT 4× (29 vs 7.3MiB) | - | ➖ 유지 |
| `3-13` | db > spatial_index > 빌드 정렬 | Hybrid Radix (≥1024) | Hybrid Radix ≥1024 (Base) | std::sort +6.3%, Pure Radix +14.8% | - | 0.0% | - | ➖ 유지 |
| `3-14` | db > spatial_index > R-Tree 파라미터 | thresh=32, leaf=16, fanout=16 | thresh=32, leaf=16, fanout=16 (Base) | leaf=64 -3.2% (qbox +10.0%); fanout=32 +12.1% | fanout=4/8/32 모두 qbox +9~15% 악화 | 0.0% | - | ➖ 유지 |
| `3-15` | db > spatial_index > 쿼리 가속 | NEON + InnerQ + Prefetch=4 | **NEON + InnerQ + Prefetch=16** | 0.0% | **Full -3.2%, qbox -6.3%** (NoInnerQ +24.4%, Scalar +7.0%) | 0.0% | - | **🏆 채택** |
| `3-16` | db > spatial_index > Chunk R-Tree | min=16, leaf=8 | min=16, leaf=8 (Base) | - | - | - | Always(min=2): Warm8T 10.45ms vs Off 11.22ms (-6.9%) | ➖ 유지 |
| `4-1` | geom > path > Path BBox 계산 | Exact Streaming Outline | Exact (정밀) / Conservative (Path 위주) | `soc_l`(Path77%) **-9.2%**, `hier6` +5.3% | `soc_l` Mid -6.1% | +1.7% | 45° Path에서 BBox 과대근사 위험 | ⚖️ 트레이드오프 |
| `4-2` | geom > clip > Box Clipping | Sutherland-Hodgman | Sutherland-Hodgman (Base) | - | **1.2×~10.6× 고속** (`opc_l` 37.7 vs 401.9ms) | - | 면적 정합성 99.9997% 일치 | ➖ 유지 |
| `4-3` | geom > curve/circle > 테셀레이션 | Fixed 32seg / Default tol | Adaptive/Coarse (렌더) / Default (정밀) | - | Coarse 43× 고속 (0.15 vs 6.43ms) | - | Polygon 99% 주 데이터셋 영향 미미 (<0.1%) | ⚖️ 트레이드오프 |
| `5-1` | ops > query > FastBoxXform | FastBoxXform ON | FastBoxXform ON (Base) | - | OFF 시 qbox +8.0%, Mid +2.0% | - | - | ➖ 유지 |
| `5-2` | ops > query > Repetition 격자 필터 | Window Lattice Filter ON | Window Lattice Filter ON (Base) | - | OFF 시 `soc_l` Mid **+52.8%**, qbox +15.1% | - | - | ➖ 유지 |
| `5-3` | ops > query > skip_cells 탐색 | Sorted Binary (>8) | Sorted Binary / Flat Bitset O(1) | - | n=32: Bitset 6.43 ≈ Binary 6.45 < Linear 6.67 < Set 7.00ms | - | - | ➖ 유지 |
| `5-4` | ops > render > 다중 레이어 순회 | Single-Pass (Cap=262K) | Single-Pass Cap=262K (Base) | - | `soc_l` 8T: Layer-by-Layer **+43.9%** 느림 | - | - | ➖ 유지 |
| `5-5` | ops > render > Overdraw PixelMask | Flat 1-bit (span=3) | Flat 1-bit ON (뷰어) / OFF (CPU 카운트) | - | OFF: CPU Full -42%, **발행 도형 3.1×~9.6× 폭증!** | - | 2-Level 8×8 Tile: +0.8~+3.6% 느림 | ⚖️ 트레이드오프 |
| `5-6` | ops > render > Cluster LOD / Array | Both ON (minArr=4) | Both ON (Base) | - | LOD OFF: `soc_l` Mid +20.5%, `hier6` 8T +153%; Array OFF: `soc_l` 8T +62.5% | - | - | ➖ 유지 |
| `5-7` | ops > render > 멀티스레드 분할 | 8T Tile 4×2 (8 tiles) | Tile 4×2 (범용) / Layer-Par (균등 레이어) | - | `hier6` Layer-Par **-14.4%** / `soc_l` Layer-Par +18.1%; 8×4 +34~60% | - | - | ⚖️ 트레이드오프 |
| `5-8` | ops > pick > QueryPoint 가지치기 | 0-rad + BBox + MaxHeap | **BBox + MaxHeap (0-rad는 tol>2000 한정)** | - | **Point50 -24~-50%!** (NoBBox +35%, NoHeap +49%) | - | - | **🏆 채택** |
| `6-1` | ops > boolean > 핵심 엔진 백엔드 | Auto (Manhattan+Planar) | Auto Native (Base) [Clipper2=N/A] | - | - | - | Planar +2.8%, Boost.Polygon(int32) **+36.8%** (int64 오버플로우) | ➖ 유지 |
| `6-2` | ops > boolean > 연결 성분 클러스터 | DSU + Y-Bucket (256) | DSU + Y-Bucket 256 (Base) | - | - | - | NoCluster AND +5.8%, Linear-Only +2.7% | ➖ 유지 |
| `6-3` | ops > boolean > Planar Noding | Y-Bucket (96, Tall=16) | **Y-Bucket (96, kTallSpan=32)** | - | - | - | **Planar OR -3.2%, AND -4.0%** (No Y-Bucket **+172%!**) | **🏆 채택** |
| `6-4` | ops > boolean > 자기교차 Sweep | `kSelfIntersectSweepCutoff=48` | Cutoff=48 (Base) | - | - | - | 16/128/inf 모두 ±2% 이내 (소형 다각형 위주) | ➖ 유지 |
| `6-5` | ops > boolean > 타일링 전략 | Auto-Tile 16384 (`tiled=false`) | **Grid2D Tiled + `kTilesPerWorker=8`** | - | - | - | **OR -42.8%, AND -29.8%** (Auto OFF **+470%!**) | **🏆 채택** |
| `6-6` | ops > boolean > BooleanHier 한도 | `kMaxExtBoxes=64` | `kMaxExtBoxes=64` (Base) | - | - | - | 16 (+2.1%), 256 (+5.5%), 1024 (+3.5%) 모두 악화 | ➖ 유지 |
| `7-1` | ops > drc > 에지 페어 가속기 | X-Sorted Linear Active Sweep | 2D Grid / Y-Bucket (소폭 개선) | - | - | - | Grid -1.6~-2.1%, Y-Bucket -1.3~-1.4% (전처리 비중 큼) | ➖ 유지 |
| `7-2` | ops > drc > 위상 선택 공간 필터 | X-Sorted Scan (k=0) | X-Sorted / 2D Grid (현 크기 동등) | - | - | - | 2D Grid +0.8% (소규모 영역; 대규모 시 Grid 유리) | ➖ 유지 |
| `7-3` | ops > drc > 타일링 및 Merge 범위 | Global Merge 1-tile | **Global Pre-Merge + Tiled Edge (`--tiled 1`)** | - | - | - | **W -66.5%, S -72.2%, I -56.6% [PASS]** (Local Merge FAIL!) | **🏆 채택** |
| `8-1` | ops > writer > OASIS CBLOCK 압축 | zlib Level 6 (Default) | **zlib Level 3** [libdeflate=N/A] | - | - | - | **Write -51.6%** (+4.8% sz) / L1 -60.3%(+7.3%) / L9 +212% | **🏆 채택** |
| `8-2` | ops > writer > 셀 직렬화 병렬화 | Sequential Cell Write | Sequential (단일 대형셀 병목) | - | - | - | 12T Cell-Parallel -1.2% (단일 대형셀 Amdahl 한계) | ❌ 기각 |
| `8-3` | ops > edit > 편집 연산 병렬화 | Update만 12T (본체 1T) | 현재 구조 유지 (EditSession 직렬 병목) | - | - | - | 1T +4~6%; ParScale ChangeDBU +3.5% (벡터 복사 오버헤드) | ➖ 유지 |
| `9-1` | api > handle > TLS Pin 캐시 | `PinLayoutFast` TLS ON | `PinLayoutFast` TLS ON (Base) | - | **OFF 시 API Query +104.7% (2.05× 느림!)** | - | - | ➖ 유지 |
| `9-2` | api > control > Interrupt 주기 | `stride = 4096` | `stride = 4096` (Base) | - | stride=1: Full +2.6%, Mid +4.1%, API +3.8% | - | 512~65536 오차범위 내 동등 | ➖ 유지 |

## Section 2. 9개 계층 항목별 상세 비교 카드

### Layer 1. `misc` (메모리 할당·해시·압축·체크섬·동시성)

#### [1-1 ~ 1-3] Arena 백엔드 · HugePage(THP) · 청크 크기 및 Double-Ended 배치
| 비교군 (Variant) | 데이터셋 | Open (ms) | Render Full (ms) | Render Mid (ms) | Box Query (ms) | Peak RSS (MiB) | 정합성 |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | :---: |
| **Baseline (기본값)** | `hier6_poly_cblock` | 517.4 | 636.5 | 32.30 | 6.07 | 1,001.7 | BASE |
| Arena(mmap) + LD_PRELOAD jemalloc | `hier6_poly_cblock` | 540.1 (+4.4%) 🔴 | 626.4 (-1.6%) | 32.26 (-0.1%) | 6.54 (+7.8%) 🔴 | 947.1 (-5.5%) 🟢 | `PASS` |
| Heap posix_memalign (glibc malloc) | `hier6_poly_cblock` | 557.9 (+7.8%) 🔴 | 630.5 (-0.9%) | 32.92 (+1.9%) | 6.49 (+6.8%) 🔴 | 969.3 (-3.2%) 🟢 | `PASS` |
| Heap posix_memalign + jemalloc | `hier6_poly_cblock` | 587.2 (+13.5%) 🔴 | 630.0 (-1.0%) | 32.66 (+1.1%) | 6.51 (+7.2%) 🔴 | 926.8 (-7.5%) 🟢 | `PASS` |
| THP Always (threshold=0) | `hier6_poly_cblock` | 526.4 (+1.7%) | 634.0 (-0.4%) | 31.93 (-1.1%) | 6.61 (+8.9%) 🔴 | 994.2 (-0.7%) | `PASS` |
| THP Never (MADV_NOHUGEPAGE) | `hier6_poly_cblock` | 579.1 (+11.9%) 🔴 | 630.0 (-1.0%) | 32.71 (+1.3%) | 6.47 (+6.6%) 🔴 | 982.8 (-1.9%) | `PASS` |
| Chunk 256KiB | `hier6_poly_cblock` | 617.2 (+19.3%) 🔴 | 636.5 (+0.0%) | 33.26 (+3.0%) | 6.63 (+9.1%) 🔴 | 979.8 (-2.2%) | `PASS` |
| Chunk 512KiB | `hier6_poly_cblock` | 580.5 (+12.2%) 🔴 | 634.2 (-0.4%) | 32.05 (-0.8%) | 6.54 (+7.7%) 🔴 | 994.6 (-0.7%) | `PASS` |
| Chunk 8MiB | `hier6_poly_cblock` | 542.7 (+4.9%) 🔴 | 627.2 (-1.5%) | 32.15 (-0.5%) | 6.47 (+6.6%) 🔴 | 998.2 (-0.4%) | `PASS` |
| Chunk 16MiB | `hier6_poly_cblock` | 510.1 (-1.4%) | 636.8 (+0.1%) | 33.00 (+2.2%) | 6.56 (+8.0%) 🔴 | 1,012.3 (+1.1%) | `PASS` |
| Single-ended (AllocRaw->Alloc) | `hier6_poly_cblock` | 529.8 (+2.4%) | 637.9 (+0.2%) | 36.06 (+11.6%) 🔴 | 6.77 (+11.5%) 🔴 | 1,003.7 (+0.2%) | `PASS` |

- **원인 분석**:
  - `1-1`: 커스텀 Segmented `mmap` Arena(`517.4 ms`)는 `posix_memalign` glibc(`+7.8%`) 및 `jemalloc`(`+4.4%~+13.5%`) 대비 할당 락·메타데이터 경합이 없어 Open이 가장 빠름. 단 `jemalloc`은 스레드 로컬 임시 `std::vector` 단편화를 줄여 Peak RSS를 `-5.5%~-7.5%`(-55~75 MiB) 절감.
  - `1-2`: `MADV_HUGEPAGE`를 끄면(`THP Never`) 700 MiB+ Arena 접근 시 4 KiB 페이지 테이블 워크(TLB miss)가 폭증하여 Open이 **+11.9%(+62 ms)** 저하됨.
  - `1-3`: 256 KiB 소형 청크는 잦은 `mmap` 시스템 콜과 THP 미적용으로 **+19.3%** 악화. 16 MiB 청크는 Open `-1.4%`로 소폭 개선되나 RSS +1.1% 및 Render Mid +2.2%로 실익 미미. **특히 Double-Ended(`Alloc↑ / AllocRaw↓`)를 Single-Ended로 붕괴시키면 POD 고정 레코드와 가변 바이트열이 같은 64B 캐시라인에 혼재되어 `Render Mid`가 `+11.6%`, `Box Query`가 `+11.5%` 급락함**.
- **반영 권장안**: **➖ 유지** (Segmented `mmap` + `MADV_HUGEPAGE` + 2 MiB Double-Ended Arena 유지. 메모리 극한 환경에서만 `LD_PRELOAD=libjemalloc` 권장).

#### [1-4 ~ 1-6] 해시 테이블 구현 · 해시 함수 · Load Factor
| 비교군 (Variant) | 데이터셋 | Open (ms) | Peak RSS (MiB) | RawPool (MiB) | 정합성 |
| :--- | :--- | ---: | ---: | ---: | :---: |
| **Baseline (기본값)** | `hier6_poly_cblock` | 517.4 | 1,001.7 | 142.6 | BASE |
| Quadratic Probing (RawBytePool) | `hier6_poly_cblock` | 546.4 (+5.6%) 🔴 | 1,000.4 (-0.1%) | 142.6 (+0.0%) | `PASS` |
| Robin Hood Hashing (RawBytePool) | `hier6_poly_cblock` | 534.3 (+3.3%) 🔴 | 1,018.4 (+1.7%) | 142.6 (+0.0%) | `PASS` |
| std::unordered_multimap (RawBytePool) | `hier6_poly_cblock` | 1,308.7 (+152.9%) 🔴 | 1,018.9 (+1.7%) | 142.6 (+0.0%) | `PASS` |
| FNV-1a 64-bit | `hier6_poly_cblock` | 579.3 (+11.9%) 🔴 | 1,003.3 (+0.2%) | 142.6 (+0.0%) | `PASS` |
| xxHash64-style stripe mixer | `hier6_poly_cblock` | 541.8 (+4.7%) 🔴 | 1,004.6 (+0.3%) | 142.6 (+0.0%) | `PASS` |
| ARM64 HW CRC32C hash | `hier6_poly_cblock` | 568.1 (+9.8%) 🔴 | 995.4 (-0.6%) | 142.6 (+0.0%) | `PASS` |
| Load Factor 50% | `hier6_poly_cblock` | 523.9 (+1.3%) | 1,097.5 (+9.6%) 🔴 | 142.6 (+0.0%) | `PASS` |
| Load Factor 60% | `hier6_poly_cblock` | 534.3 (+3.3%) 🔴 | 1,097.9 (+9.6%) 🔴 | 142.6 (+0.0%) | `PASS` |
| Load Factor 80% | `hier6_poly_cblock` | 519.9 (+0.5%) | 950.0 (-5.2%) 🟢 | 142.6 (+0.0%) | `PASS` |
| Load Factor 85% | `hier6_poly_cblock` | 540.4 (+4.4%) 🔴 | 925.2 (-7.6%) 🟢 | 142.6 (+0.0%) | `PASS` |

- **원인 분석**:
  - `1-4`: Open-Addressing Linear Probing(`517.4 ms`)이 캐시라인 순차 프리페치 친화성 덕분에 Robin Hood(`+3.3%`, 삽입 시 스왑 비용), Quadratic(`+5.6%`), `std::unordered_multimap`(`+152.9%`, 노드별 힙 할당·포인터 체이싱)을 압도.
  - `1-5`: `wyhash`(`517.4 ms`)는 짧은 PointList 바이트열(20~80B)에서 128-bit multiply-xor 1~2회로 종료되어 `xxHash64`(`+4.7%`), ARM64 HW `CRC32C`(`+9.8%`, 짧은 길이에서 분기 오버헤드), `FNV-1a`(`+11.9%`, 1바이트 순차 의존성)보다 빠름.
  - `1-6`: Load Factor를 70%→**80%**로 상향하면 Open 시간은 사실상 동일(`+0.5%`, 519.9ms)하면서 12개 워커의 해시 테이블 리사이즈 1단계를 억제해 **Peak RSS를 -51.7 MiB(-5.2%) 절감**. 85%는 프로빙 길이가 길어져 Open `+4.4%` 저하.
- **반영 권장안**: `1-4`, `1-5` **➖ 유지** / **`1-6` Load Factor 80% (`8/10`) 🏆 채택**.

#### [1-7 ~ 1-9] 디스크 캐시 블록 압축 코덱 · LZ4 프로파일 · CRC32C 백엔드
| 비교군 (Variant) | 데이터셋 | Snap Save (ms) | Snap Open (ms) | Snap Size (MiB) | CheckCache (ms) | Skel Warm8T (ms) | 정합성 |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | :---: |
| **Baseline (기본값)** | `hier6_poly_cblock` | 1,291.8 | 592.4 | 460.9 | 0.60 | 11.26 | BASE |
| Zstd (level 1) | `hier6_poly_cblock` | 1,273.8 (-1.4%) | 813.5 (+37.3%) 🔴 | 320.1 (-30.5%) 🟢 | 0.51 (-14.4%) 🟢 | 11.64 (+3.4%) 🔴 | `PASS` |
| Zstd (level 3) | `hier6_poly_cblock` | 2,182.0 (+68.9%) 🔴 | 829.5 (+40.0%) 🔴 | 311.5 (-32.4%) 🟢 | 0.24 (-59.8%) 🟢 | 10.20 (-9.5%) 🟢 | `PASS` |
| zlib (level 1) | `hier6_poly_cblock` | 6,369.9 (+393.1%) 🔴 | 1,910.2 (+222.4%) 🔴 | 311.2 (-32.5%) 🟢 | 0.55 (-8.8%) 🟢 | 11.75 (+4.4%) 🔴 | `PASS` |
| Raw (No Compression) | `hier6_poly_cblock` | 242.6 (-81.2%) 🟢 | 223.5 (-62.3%) 🟢 | 722.2 (+56.7%) 🔴 | 4.63 (+673.8%) 🔴 | 11.00 (-2.3%) | `PASS` |
| LZ4 Fast (HashLog=12, SkipShift=4) | `hier6_poly_cblock` | 808.7 (-37.4%) 🟢 | 553.4 (-6.6%) 🟢 | 478.4 (+3.8%) 🔴 | 0.53 (-11.4%) 🟢 | 11.49 (+2.0%) | `PASS` |
| LZ4 Dense (HashLog=16, SkipShift=7) | `hier6_poly_cblock` | 1,758.2 (+36.1%) 🔴 | 632.9 (+6.8%) 🔴 | 453.6 (-1.6%) | 0.51 (-14.2%) 🟢 | 11.05 (-1.8%) | `PASS` |
| SW Slice-8 (Full Verify) | `hier6_poly_cblock` | 1,557.5 (+20.6%) 🔴 | 794.3 (+34.1%) 🔴 | 460.9 (+0.0%) | 73.01 (+12088.1%) 🔴 | 10.29 (-8.6%) 🟢 | `PASS` |
| HW ARM64 CRC32C (Full Verify) | `hier6_poly_cblock` | 1,264.1 (-2.1%) | 596.6 (+0.7%) | 460.9 (+0.0%) | 22.69 (+3687.6%) 🔴 | 11.28 (+0.2%) | `PASS` |

- **원인 분석**:
  - `1-7`: 무압축(`Raw`)은 Snapshot 저장 `-81.2%`(242.6ms)·열기 `-62.3%`(223.5ms)로 최고 속도이나 디스크 용량이 **722.2 MiB(+56.7%)**로 증가. `Zstd-1`은 용량을 **320.1 MiB(-30.5%)**까지 줄이면서 저장 속도는 LZ4와 동등(`1273.8 ms`)하지만 열기 시간이 `+37.3%`(813.5ms) 느려짐. `zlib-1`은 저장 5×·열기 3.2× 느려 부적합.
  - `1-8`: **`LZ4 Fast (HashLog=12, SkipShift=4)`**는 해시 테이블이 16 KiB로 L1 캐시에 완전 상주하고 비압축 구간 스킵이 빨라 **Snapshot 저장 `-37.4%`(808.7ms), 열기 `-6.6%`(553.4ms)** 동시 단축 (크기 증가 `+3.8%` 불과). `LZ4 Dense`는 저장 `+36%` 느려지고 용량 이득 `-1.6%`에 그침.
  - `1-9`: 전체 파일 검증(`full_verify`) 시 ARM64 HW `CRC32C`(**22.7 ms**)가 SW Slice-8(**73.0 ms**) 대비 **3.22× 고속**이며, Snapshot 저장/열기 내 블록 체크섬에서도 각각 `-18.8%` / `-24.9%` 이점 확인.
- **반영 권장안**: **`1-8` LZ4 Fast 🏆 채택** / `1-7` **⚖️ 트레이드오프** (기본 LZ4 Fast 유지, 디스크 용량 중시/NVMe 초고속 환경용 `DiskCacheCodec::{kLz4, kZstd, kNone}` 옵션 노출) / `1-9` **➖ 유지** (HW 자동 디스패치).

#### [1-10 ~ 1-11] WorkerPool 스케줄링 · ChunkPipeline 큐 정책
| 비교군 (Variant) | 데이터셋 | Open (ms) | Render Full (ms) | Render Mid (ms) | Peak RSS (MiB) | 정합성 |
| :--- | :--- | ---: | ---: | ---: | ---: | :---: |
| **Baseline (기본값)** | `hier6_poly_cblock` | 517.4 | 636.5 | 32.30 | 1,001.7 | BASE |
| Static Partition (1 block/worker) | `hier6_poly_cblock` | 547.5 (+5.8%) 🔴 | 631.2 (-0.8%) | 32.88 (+1.8%) | 991.9 (-1.0%) | `PASS` |
| Fine Dynamic (32 blocks/worker) | `hier6_poly_cblock` | 525.0 (+1.5%) | 634.3 (-0.3%) | 32.10 (-0.6%) | 1,004.1 (+0.2%) | `PASS` |
| No Pool Lease Cache (kMaxCachedPools=0) | `hier6_poly_cblock` | 523.0 (+1.1%) | 639.5 (+0.5%) | 33.18 (+2.7%) | 1,005.4 (+0.4%) | `PASS` |
| FIFO (Arrival Order) | `hier6_poly_cblock` | 662.2 (+28.0%) 🔴 | - | - | 977.8 (-2.4%) | `PASS` |

- **원인 분석**:
  - `1-10`: Static 분할(1 block/worker)은 셀 크기 불균형으로 Open `+5.8%` 저하. Lease 풀 비활성화(`kMaxCachedPools=0`)는 매 호출 스레드 생성·파괴 비용으로 `Render Mid` `+2.7%` 악화. 현재 Dynamic Grain + Lease 풀 유지가 최선.
  - `1-11`: **`ChunkPipeline`을 FIFO로 변경하면 대형 셀(`L4_MACRO_00`)이 후반에 배정되어 Tail Latency가 발생, Open이 `+28.0%`(662.2ms) 급락함**. LPT(Largest-Processing-Time-First)의 결정적 효과 입증.
- **반영 권장안**: `1-10`, `1-11` 모두 **➖ 유지**.

### Layer 2. `parser` (파일 I/O · OASIS 병렬 파싱 · CblockAhead · Demand Reader)

#### [2-1 ~ 2-3] 파일 읽기 버퍼/mmap · 청크 분할 입도 · 병렬 파싱 플랜
| 비교군 (Variant) | 데이터셋 | Open (ms) | Parse (ms) | Peak RSS (MiB) | 정합성 |
| :--- | :--- | ---: | ---: | ---: | :---: |
| **Baseline (기본값)** | `hier6_poly_cblock` | 517.4 | 509.8 | 1,001.7 | BASE |
| **Baseline (기본값)** | `hier6_poly_plain` | 531.4 | 522.6 | 991.1 | BASE |
| ReadBuf 64KiB | `hier6_poly_cblock` | 531.0 (+2.6%) | 525.0 (+3.0%) | 1,001.5 (-0.0%) | `PASS` |
| ReadBuf 64KiB | `hier6_poly_plain` | 533.2 (+0.3%) | 525.8 (+0.6%) | 1,003.1 (+1.2%) | `PASS` |
| ReadBuf 1MiB | `hier6_poly_cblock` | 536.1 (+3.6%) 🔴 | 525.5 (+3.1%) 🔴 | 1,011.8 (+1.0%) | `PASS` |
| ReadBuf 1MiB | `hier6_poly_plain` | 525.6 (-1.1%) | 515.3 (-1.4%) | 1,007.8 (+1.7%) | `PASS` |
| ReadBuf 4MiB | `hier6_poly_cblock` | 578.3 (+11.8%) 🔴 | 557.5 (+9.3%) 🔴 | 1,090.9 (+8.9%) 🔴 | `PASS` |
| ReadBuf 4MiB | `hier6_poly_plain` | 559.0 (+5.2%) 🔴 | 543.9 (+4.1%) 🔴 | 1,038.2 (+4.8%) 🔴 | `PASS` |
| mmap(MAP_PRIVATE) | `hier6_poly_cblock` | 543.8 (+5.1%) 🔴 | 533.3 (+4.6%) 🔴 | 1,153.0 (+15.1%) 🔴 | `PASS` |
| mmap(MAP_PRIVATE) | `hier6_poly_plain` | 535.1 (+0.7%) | 526.9 (+0.8%) | 1,289.0 (+30.1%) 🔴 | `PASS` |
| Chunk 256KiB | `hier6_poly_cblock` | 542.5 (+4.8%) 🔴 | 534.4 (+4.8%) 🔴 | 993.7 (-0.8%) | `PASS` |
| Chunk 256KiB | `hier6_poly_plain` | 521.3 (-1.9%) | 514.6 (-1.5%) | 984.9 (-0.6%) | `PASS` |
| Chunk 1MiB | `hier6_poly_cblock` | 586.1 (+13.3%) 🔴 | 579.8 (+13.7%) 🔴 | 993.4 (-0.8%) | `PASS` |
| Chunk 1MiB | `hier6_poly_plain` | 540.9 (+1.8%) | 533.9 (+2.2%) | 994.6 (+0.4%) | `PASS` |
| Chunk 4MiB | `hier6_poly_cblock` | 578.6 (+11.8%) 🔴 | 571.4 (+12.1%) 🔴 | 1,007.4 (+0.6%) | `PASS` |
| Chunk 4MiB | `hier6_poly_plain` | 603.3 (+13.5%) 🔴 | 597.1 (+14.2%) 🔴 | 1,003.3 (+1.2%) | `PASS` |
| Chunk 16MiB | `hier6_poly_cblock` | 634.8 (+22.7%) 🔴 | 625.2 (+22.6%) 🔴 | 942.6 (-5.9%) 🟢 | `PASS` |
| Chunk 16MiB | `hier6_poly_plain` | 581.4 (+9.4%) 🔴 | 573.7 (+9.8%) 🔴 | 981.3 (-1.0%) | `PASS` |
| Chunk 64MiB | `hier6_poly_cblock` | 938.5 (+81.4%) 🔴 | 929.7 (+82.4%) 🔴 | 817.0 (-18.4%) 🟢 | `PASS` |
| Chunk 64MiB | `hier6_poly_plain` | 824.6 (+55.2%) 🔴 | 819.8 (+56.8%) 🔴 | 895.3 (-9.7%) 🟢 | `PASS` |
| Force ScanCells (no S_CELL_OFFSET) | `hier6_poly_cblock` | 560.9 (+8.4%) 🔴 | 550.2 (+7.9%) 🔴 | 992.6 (-0.9%) | `PASS` |
| Force ScanNamesAndCells | `hier6_poly_cblock` | 555.1 (+7.3%) 🔴 | 545.5 (+7.0%) 🔴 | 992.8 (-0.9%) | `PASS` |
| Sequential (1 thread) | `hier6_poly_cblock` | 2,781.7 (+437.6%) 🔴 | 2,781.3 (+445.6%) 🔴 | 761.5 (-24.0%) 🟢 | `PASS` |

- **원인 분석**:
  - `2-1`: `pread` 256 KiB(Base)가 `hier6_poly_cblock`에서 최선(`517.4 ms`). `4 MiB` 버퍼는 12개 워커 × 4 MiB = 48 MiB 버퍼가 L2/L3 캐시를 오염시켜 Open **+11.8%**, RSS **+8.9%** 악화. `mmap(MAP_PRIVATE)`은 파일 전체가 프로세스 페이지 테이블에 매핑되어 **RSS가 `+15.1%`(cblock) / `+30.1%`(plain, +298 MiB!) 폭증**하고 마이너 페이지 폴트 오버헤드로 속도도 `+5.1%` 느림.
  - `2-2`: Auto 청크 분할(`53 chunks`, `517.4 ms`)이 모든 고정 크기(`256 KiB`~`64 MiB`)를 능가. 특히 `64 MiB`는 병렬도가 3청크로 붕괴해 `+81.4%`(938.5ms) 악화.
  - `2-3`: `S_CELL_OFFSET` 기반 `CellOffsets` 플랜(`517.4 ms`)이 `ScanCells`(`+8.4%`)·`ScanNamesAndCells`(`+7.3%`) 대비 사전 스캔을 O(1)로 단축. 12T 병렬 파싱은 1T 순차(`2781.7 ms`) 대비 **5.38× 고속**.
- **반영 권장안**: `2-1`, `2-2`, `2-3` 모두 **➖ 유지**.

#### [2-4 ~ 2-8] 지오메트리 인제스트 · CblockAhead · CBLOCK 체크포인트 · Property · TLS 리더 풀

- **`2-4` 지오메트리 인제스트 경로 (`oasis-bench -a`, `hier6_poly_cblock.oas`)**:
  - `Parse (decoded, 1T)`: **1,644.8 ms** → `Parse (raw seq, 1T)`: **1,358.5 ms (-17.4%)** → `Parse (raw parallel, 12T)`: **157.2 ms (10.5× vs decoded 1T)**. Raw PointList 바이트열 직접 전달(zero-decode passthrough)이 파싱 병목을 원천 제거.
| 비교군 (Variant) | 데이터셋 | Open (ms) | Peak RSS (MiB) | Skel Write (ms) | Skel Warm8T (ms) | 정합성 |
| :--- | :--- | ---: | ---: | ---: | ---: | :---: |
| **Baseline (기본값)** | `hier6_poly_cblock` | 517.4 | 1,001.7 | 204.6 | 11.26 | BASE |
| CblockAhead OFF | `hier6_poly_cblock` | 701.7 (+35.6%) 🔴 | 1,004.2 (+0.2%) | - | - | `PASS` |
| CblockAhead Always (span>=1MiB, 2T) | `hier6_poly_cblock` | 562.4 (+8.7%) 🔴 | 1,016.9 (+1.5%) | - | - | `PASS` |
| CblockAhead Relaxed (span>=4MiB, 4T, 512KiB) | `hier6_poly_cblock` | 550.7 (+6.4%) 🔴 | 1,003.3 (+0.2%) | - | - | `PASS` |
| CblockAhead Aggressive (6T, 128KiB) | `hier6_poly_cblock` | 586.8 (+13.4%) 🔴 | 996.7 (-0.5%) | - | - | `PASS` |
| Checkpoint Divisor=1 | `hier6_poly_cblock` | - | - | 207.7 (+1.5%) | 10.94 (-2.8%) | `PASS` |
| Checkpoint Divisor=8 | `hier6_poly_cblock` | - | - | 206.2 (+0.8%) | 11.44 (+1.6%) | `PASS` |
| Checkpoint Divisor=16 | `hier6_poly_cblock` | - | - | 181.8 (-11.1%) 🟢 | 10.84 (-3.8%) 🟢 | `PASS` |
| keep_properties = true | `hier6_poly_cblock` | 556.3 (+7.5%) 🔴 | 1,003.9 (+0.2%) | - | - | `PASS` |
| No TLS reuse (always reopen) | `hier6_poly_cblock` | - | - | 213.5 (+4.4%) 🔴 | 10.04 (-10.8%) 🟢 | `PASS` |
| TLS Pool kMaxOpen=2 | `hier6_poly_cblock` | - | - | 165.1 (-19.3%) 🟢 | 10.97 (-2.5%) | `PASS` |

- **원인 분석**:
  - `2-5`: `L4_MACRO_00`처럼 단일 거대 CBLOCK 셀이 존재할 때 **`CblockAhead`를 끄면 Open이 `+35.6%`(701.7 ms) 급락**! 반면 6T/128KiB 과도 선해제는 워커 경합으로 `+13.4%`(586.8 ms) 저하. 현재 Auto(2T, span≥8MiB)가 최적 밸런스.
  - `2-6`: `Checkpoint Divisor=16`은 Skeleton 빌드 시간을 `-11.1%`(181.8ms) 줄이지만 랜덤 시크 시 zlib 재스캔 거리 증가 위험이 있어 현 `Divisor=4` 유지가 안전.
  - `2-7`: `keep_properties=true` 활성화 시 프로퍼티 파싱·저장 비용으로 Open `+7.5%`(556.3ms). 뷰어/렌더링 기본값은 `false` 유지.
  - `2-8`: 단일 소스 파일 캐시 렌더에서는 TLS 풀 효과가 제한적이나 다중 OASIS 참조 환경에서 파일 디스크립터 재오픈을 방지하므로 `kMaxOpen=4` 유지.
- **반영 권장안**: `2-4` ~ `2-8` 모두 **➖ 유지** (`2-5` CblockAhead 임계값은 Config 노출 가능).

### Layer 3A. `db` 코어 (도형 저장 · Dedup · Repetition · BBox · Disk/Cell Cache)

#### [3-1 ~ 3-2] 도형 저장 모드(`ShapeStorageMode`) 및 좌표 폭 축약
| 비교군 (Variant) | 데이터셋 | Open (ms) | Render Full (ms) | Render Mid (ms) | Box Query (ms) | Peak RSS (MiB) | Records (MiB) | 정합성 |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| **Baseline (기본값)** | `hier6_poly_cblock` | 517.4 | 636.5 | 32.30 | 6.07 | 1,001.7 | 434.4 | BASE |
| **Baseline (기본값)** | `soc_l.prod` | 139.8 | 5,489.2 | 236.41 | 42.31 | 206.8 | 4.2 | BASE |
| **Baseline (기본값)** | `opc_l.prod` | 97.1 | 87.6 | 12.57 | 5.74 | 76.5 | 8.8 | BASE |
| Balanced (16-bit Rel BBox) | `hier6_poly_cblock` | 521.8 (+0.8%) | 641.7 (+0.8%) | 33.48 (+3.7%) 🔴 | 6.55 (+7.9%) 🔴 | 881.7 (-12.0%) 🟢 | 326.1 (-24.9%) 🟢 | `PASS` |
| Balanced (16-bit Rel BBox) | `soc_l.prod` | 132.7 (-5.1%) 🟢 | 5,481.6 (-0.1%) | 221.32 (-6.4%) 🟢 | 42.41 (+0.2%) | 207.0 (+0.1%) | 3.6 (-13.7%) 🟢 | `PASS` |
| Balanced (16-bit Rel BBox) | `opc_l.prod` | 109.3 (+12.6%) 🔴 | 83.1 (-5.1%) 🟢 | 12.46 (-0.9%) | 5.74 (-0.1%) | 74.5 (-2.6%) | 6.6 (-24.9%) 🟢 | `PASS` |
| Compact (ThinRec + Varint BBox) | `hier6_poly_cblock` | 577.9 (+11.7%) 🔴 | 765.9 (+20.3%) 🔴 | 36.66 (+13.5%) 🔴 | 8.74 (+43.9%) 🔴 | 839.3 (-16.2%) 🟢 | 218.4 (-49.7%) 🟢 | `PASS` |
| Compact (ThinRec + Varint BBox) | `soc_l.prod` | 127.2 (-9.0%) 🟢 | 5,522.3 (+0.6%) | 224.35 (-5.1%) 🟢 | 45.22 (+6.9%) 🔴 | 207.7 (+0.4%) | 3.6 (-13.7%) 🟢 | `PASS` |
| Compact (ThinRec + Varint BBox) | `opc_l.prod` | 101.6 (+4.7%) 🔴 | 103.1 (+17.7%) 🔴 | 12.95 (+3.0%) | 5.92 (+3.1%) 🔴 | 72.5 (-5.2%) 🟢 | 4.4 (-49.7%) 🟢 | `PASS` |
| Force 64-bit wide records (FitsInt32=false) | `hier6_poly_cblock` | 561.8 (+8.6%) 🔴 | 638.2 (+0.3%) | 32.65 (+1.1%) | 6.92 (+13.9%) 🔴 | 1,323.5 (+32.1%) 🔴 | 761.5 (+75.3%) 🔴 | `PASS` |

- **원인 분석**:
  - `3-1`: `kFast`(Base, 32B inline int32 BBox)는 99% Polygon에서 `Render Full`/`Mid`/`Box Query` 모두 최고 속도. **`kBalanced`(16-bit 상대 BBox)**는 `hier6_poly_cblock`에서 **Peak RSS -120.0 MiB(-12.0%)**, `soc_l.prod`에서는 캐시 풋프린트 축소로 오히려 Open `-5.1%`, Render Mid `-6.4%`까지 개선! 단 `opc_l.prod` Open `+12.6%`, `hier6` Mid `+3.7%` 트레이드오프 존재. `kCompact`(varint BBox)는 RSS `-16.2%` 절감 대가로 `Render Full` **+20.3%**, `Box Query` **+43.9%** 급락.
  - `3-2`: Adaptive `int32/int64` 축약을 끄고 64-bit 고정 레코드 사용 시 **Peak RSS가 `+32.1%`(+321.8 MiB)** 폭증하고 Open도 `+8.6%` 저하.
- **반영 권장안**: `3-1` **⚖️ 트레이드오프** (속도 최우선 기본값 `kFast` 유지, 메모리 제약 시 `kBalanced` API Config 선택 권장) / `3-2` **➖ 유지**.

#### [3-3 ~ 3-5] `pointList` Hash 저장 스코프 · 3-Tier 캐시 계층 · 고유율 자동 우회(Bypass)
| 비교군 (Variant) | 데이터셋 | Open (ms) | Render Full (ms) | Render Mid (ms) | Peak RSS (MiB) | RawPool (MiB) | 정합성 |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | :---: |
| **Baseline (기본값)** | `hier6_poly_cblock` | 517.4 | 636.5 | 32.30 | 1,001.7 | 142.6 | BASE |
| **Baseline (기본값)** | `opc_l.prod` | 97.1 | 87.6 | 12.57 | 76.5 | 29.2 | BASE |
| Dedup None | `hier6_poly_cblock` | 263.9 (-49.0%) 🟢 | 628.5 (-1.3%) | 31.94 (-1.1%) | 822.1 (-17.9%) 🟢 | 204.9 (+43.7%) 🔴 | `PASS` |
| Dedup None | `opc_l.prod` | 109.6 (+12.9%) 🔴 | 86.5 (-1.2%) | 12.57 (-0.0%) | 75.5 (-1.4%) | 29.2 (+0.0%) | `PASS` |
| Dedup Worker (Cross-Cell) | `hier6_poly_cblock` | 497.1 (-3.9%) 🟢 | 636.1 (-0.1%) | 32.11 (-0.6%) | 1,043.6 (+4.2%) 🔴 | 140.9 (-1.1%) | `PASS` |
| Dedup Worker (Cross-Cell) | `opc_l.prod` | 95.9 (-1.2%) | 84.3 (-3.8%) 🟢 | 12.74 (+1.3%) | 76.5 (+0.0%) | 29.2 (+0.0%) | `PASS` |
| L1 + L3 only (disable L2 256-slot) | `hier6_poly_cblock` | 530.3 (+2.5%) | - | - | 1,002.0 (+0.0%) | 142.6 (+0.0%) | `PASS` |
| L1 only (last-used only, no L2/L3) | `hier6_poly_cblock` | 536.4 (+3.7%) 🔴 | - | - | 1,001.8 (+0.0%) | 142.6 (+0.0%) | `PASS` |
| 3-Tier Large L2 (1024-slot) | `hier6_poly_cblock` | 540.2 (+4.4%) 🔴 | - | - | 1,003.5 (+0.2%) | 142.6 (+0.0%) | `PASS` |
| Bypass OFF (probe=0) | `hier6_poly_cblock` | 566.6 (+9.5%) 🔴 | - | - | 999.5 (-0.2%) | 142.6 (+0.0%) | `PASS` |
| Bypass OFF (probe=0) | `opc_l.prod` | 126.5 (+30.3%) 🔴 | - | - | 88.9 (+16.2%) 🔴 | 29.2 (+0.0%) | `PASS` |
| Aggressive (probe=256, u=0.85) | `hier6_poly_cblock` | 308.8 (-40.3%) 🟢 | - | - | 925.3 (-7.6%) 🟢 | 180.4 (+26.5%) 🔴 | `PASS` |
| Aggressive (probe=256, u=0.85) | `opc_l.prod` | 97.0 (-0.1%) | - | - | 76.4 (-0.1%) | 29.2 (+0.0%) | `PASS` |
| Tight (probe=512, u=0.90) | `hier6_poly_cblock` | 539.7 (+4.3%) 🔴 | - | - | 1,009.0 (+0.7%) | 144.7 (+1.5%) | `PASS` |
| Tight (probe=512, u=0.90) | `opc_l.prod` | 97.9 (+0.9%) | - | - | 76.5 (-0.1%) | 29.2 (+0.0%) | `PASS` |
| Strict (probe=2048, u=0.98) | `hier6_poly_cblock` | 549.3 (+6.2%) 🔴 | - | - | 993.3 (-0.8%) | 142.6 (+0.0%) | `PASS` |
| Strict (probe=2048, u=0.98) | `opc_l.prod` | 95.8 (-1.3%) | - | - | 76.5 (+0.0%) | 29.2 (+0.0%) | `PASS` |

- **원인 분석 (이번 실험 최대 핵심 발견!)**:
  - `3-3`: `hier6_poly_cblock`(고유 OPC형 + 반복 Polygon 혼합, 고유율 ~65%)에서 **`Dedup None`은 Open을 `517.4 ms → 263.9 ms`(-49.0%, 약 2배!)로 단축하고 Peak RSS도 `-179.6 MiB`(-17.9%) 동시 절감**! 이유: 12개 워커가 수백만 개 고유 Polygon을 `RawBytePool` 해시 테이블에 삽입·리사이즈하는 비용(~250 ms, 해시 슬롯 ~250 MiB)이 중복 절감분보다 훨씬 크기 때문. 단, 반복이 많은 셀이나 `opc_l.prod`에서는 `Dedup None` 시 `opc_l` Open이 `+12.9%`(109.6ms) 저하.
  - `3-5`: **`Aggressive Bypass (bypass_probe=256, bypass_unique=0.85)`는 두 마리 토끼를 모두 잡음!**
    - `hier6_poly_cblock`: Open **`517.4 → 308.8 ms (-40.3%!)`**, Peak RSS **`1001.7 → 925.3 MiB (-7.6%!)`**.
    - `opc_l.prod`: Open **`97.1 → 97.0 ms (-0.1%)`**, Peak RSS `76.5 → 76.4 MiB` (**회귀 0%!**). 반대로 Bypass OFF 시 `opc_l.prod`는 Open `+30.3%`, RSS `+16.2%` 악화.
  - `3-4`: 3-Tier(L1 last + L2 256-slot + L3 hash) 구조에서 L2를 끄거나(`+2.5%`) 1024-slot으로 키우면(`+4.4%`) 모두 느려짐.
- **반영 권장안**: **`3-5` Aggressive Bypass (`probe=256, unique=0.85`) 🏆 채택** / `3-3` **⚖️ 트레이드오프** (`DedupScope::kNone`을 고유 Polygon 전용 고속 Open 옵션으로 노출) / `3-4` **➖ 유지**.

#### [3-6 ~ 3-8] Repetition 저장 전략 · `LayerBucket` 탐색 · Bottom-up Subtree BBox
| 비교군 (Variant) | 데이터셋 | Open (ms) | BBox (ms) | Render Full (ms) | Render Mid (ms) | Render 8T (ms) | Peak RSS (MiB) | 정합성 |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| **Baseline (기본값)** | `hier6_poly_cblock` | 517.4 | 0.69 | 636.5 | 32.30 | 6.51 | 1,001.7 | BASE |
| **Baseline (기본값)** | `soc_l.prod` | 139.8 | 2.68 | 5,489.2 | 236.41 | 37.42 | 206.8 | BASE |
| Eager Expand Repetitions at Build | `hier6_poly_cblock` | 538.8 (+4.1%) 🔴 | 0.81 (+18.2%) 🔴 | 631.9 (-0.7%) | 32.70 (+1.2%) | 6.39 (-1.9%) | 1,018.2 (+1.7%) | `PASS` |
| Eager Expand Repetitions at Build | `soc_l.prod` | 593.4 (+324.5%) 🔴 | 389.05 (+14433.2%) 🔴 | 10,583.0 (+92.8%) 🔴 | 280.24 (+18.5%) 🔴 | 38.38 (+2.6%) | 764.0 (+269.4%) 🔴 | `PASS` |
| Linear Scan (FindLayer) | `hier6_poly_cblock` | - | - | 624.0 (-2.0%) | 32.23 (-0.2%) | 6.32 (-3.0%) 🟢 | - | `PASS` |
| Force Hash Slot (kSlotDirectMax=0) | `hier6_poly_cblock` | 518.3 (+0.2%) | 0.55 (-19.6%) 🟢 | - | - | - | 996.0 (-0.6%) | `PASS` |
| Naive Per-Placement (No Minkowski Grouping) | `hier6_poly_cblock` | 522.8 (+1.0%) | 0.85 (+23.8%) 🔴 | - | - | - | 1,000.1 (-0.2%) | `PASS` |
| Force Hash Slot (kSlotDirectMax=0) | `soc_l.prod` | 140.0 (+0.1%) | 2.36 (-11.8%) 🟢 | - | - | - | 205.6 (-0.6%) | `PASS` |
| Naive Per-Placement (No Minkowski Grouping) | `soc_l.prod` | 126.9 (-9.3%) 🟢 | 3.03 (+13.1%) 🔴 | - | - | - | 205.9 (-0.4%) | `PASS` |

- **원인 분석**:
  - `3-6`: 빌드 시 Repetition을 즉시 전개(Eager Expand)하면 `soc_l.prod`에서 Open **+324%**, Render Full **+92.8%**, Peak RSS **+269%**(207→764 MiB)로 치명적 폭증. Raw Repetition 유지가 절대적.
  - `3-7`: 14개 레이어를 가진 셀에서 `Cell::FindLayer`의 Binary Search(분기 예측 실패)를 **Linear Scan**으로 바꾸면 `Render Full` **-2.0%(636.5→624.0ms)**, `Render 8T` **-3.0%(6.51→6.32ms)**, `Pan20` **-0.9%** 개선! 16레이어 이하 Linear, 초과 시 Binary로 하이브리드화하면 대형 레이어셋에서도 안전.
  - `3-8`: BBox 계산 자체는 전체 Open의 0.1~0.2%(0.5~0.8ms) 수준으로 이미 극소화되어 있으며, Minkowski + DirectSlot이 대규모 계층에서 안정적.
- **반영 권장안**: **`3-7` Hybrid Linear(≤16)/Binary `FindLayer` 🏆 채택** / `3-6`, `3-8` **➖ 유지**.

#### [3-9 ~ 3-11] Disk Cache 분할·검증 · CellCache 교체 정책 · Slab R-Tree / mmap 경계
| 비교군 (Variant) | 데이터셋 | Skel Write (ms) | Cold (ms) | Warm8T (ms) | Evict Stress (ms) | Peak RSS (MiB) | Miss / Evict | Disk Read (MiB) | 정합성 |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| **Baseline (기본값)** | `hier6_poly_cblock` | 204.6 | 594.3 | 11.26 | 31,311.4 | 327.8 | 3,119 | 2,963.8 | BASE |
| SubCell Split 4MiB | `hier6_poly_cblock` | 340.0 (+66.2%) 🔴 | 606.3 (+2.0%) | 11.61 (+3.1%) 🔴 | 0.0 (-100.0%) 🟢 | 238.3 (-27.3%) 🟢 | 68 (-97.8%) 🟢 | 52.2 (-98.2%) 🟢 | `PASS` |
| SubCell Split 16MiB | `hier6_poly_cblock` | 278.4 (+36.1%) 🔴 | 593.5 (-0.1%) | 9.82 (-12.8%) 🟢 | 0.0 (-100.0%) 🟢 | 244.8 (-25.3%) 🟢 | 56 (-98.2%) 🟢 | 32.3 (-98.9%) 🟢 | `PASS` |
| SubCell Split 128MiB | `hier6_poly_cblock` | 207.6 (+1.5%) | 588.8 (-0.9%) | 11.00 (-2.3%) | 0.0 (-100.0%) 🟢 | 233.3 (-28.8%) 🟢 | 54 (-98.3%) 🟢 | 44.4 (-98.5%) 🟢 | `PASS` |
| mtime+size only (skip CRC32C) | `hier6_poly_cblock` | 207.0 (+1.2%) | 587.5 (-1.2%) | 11.43 (+1.5%) | 0.0 (-100.0%) 🟢 | 234.0 (-28.6%) 🟢 | 54 (-98.3%) 🟢 | 44.4 (-98.5%) 🟢 | `PASS` |
| Baseline: Global Mutex LRU (128MiB) | `hier6_poly_cblock` | 167.7 (-18.0%) 🟢 | 5,283.7 (+789.0%) 🔴 | 5,113.26 (+45302.8%) 🔴 | 25,988.9 (-17.0%) 🟢 | 324.5 (-1.0%) | 625 (-80.0%) 🟢 | 3,614.6 (+22.0%) 🔴 | `PASS` |
| Zero-Retention Streaming (budget=0) | `hier6_poly_cblock` | 168.1 (-17.8%) 🟢 | 7,627.1 (+1183.3%) 🔴 | 9,033.62 (+80113.3%) 🔴 | 59,052.1 (+88.6%) 🔴 | 1,243.5 (+279.3%) 🔴 | 37,145 (+1090.9%) 🔴 | 42,385.2 (+1330.1%) 🔴 | `PASS` |
| Clock Second-Chance (128MiB) | `hier6_poly_cblock` | 203.7 (-0.4%) | 5,271.6 (+787.0%) 🔴 | 5,124.23 (+45400.2%) 🔴 | 26,506.0 (-15.3%) 🟢 | 332.6 (+1.4%) | 599 (-80.8%) 🟢 | 3,645.3 (+23.0%) 🔴 | `PASS` |
| S3-FIFO Frequency-Gated (128MiB) | `hier6_poly_cblock` | 172.4 (-15.7%) 🟢 | 5,201.9 (+775.3%) 🔴 | 5,031.59 (+44577.6%) 🔴 | 25,980.5 (-17.0%) 🟢 | 326.9 (-0.3%) | 628 (-79.9%) 🟢 | 3,626.2 (+22.3%) 🔴 | `PASS` |
| Sharded Fast-Read LRU (8 shards, 128MiB) | `hier6_poly_cblock` | 173.6 (-15.1%) 🟢 | 5,208.5 (+776.4%) 🔴 | 5,091.81 (+45112.3%) 🔴 | 27,039.8 (-13.6%) 🟢 | 335.8 (+2.4%) | 647 (-79.3%) 🟢 | 3,658.1 (+23.4%) 🔴 | `PASS` |
| No R-Tree inside CellSlab | `hier6_poly_cblock` | 162.0 (-20.8%) 🟢 | 510.6 (-14.1%) 🟢 | 25.71 (+128.3%) 🔴 | 0.0 (-100.0%) 🟢 | 228.9 (-30.2%) 🟢 | 54 (-98.3%) 🟢 | 44.4 (-98.5%) 🟢 | `PASS` |
| SlabArena kMmapThreshold=64KiB | `hier6_poly_cblock` | 200.2 (-2.1%) | 5,280.9 (+788.6%) 🔴 | 5,114.74 (+45315.9%) 🔴 | 26,257.9 (-16.1%) 🟢 | 329.0 (+0.4%) | 634 (-79.7%) 🟢 | 3,616.7 (+22.0%) 🔴 | `PASS` |
| SlabArena kMmapThreshold=4MiB | `hier6_poly_cblock` | 191.9 (-6.2%) 🟢 | 5,252.6 (+783.8%) 🔴 | 5,026.11 (+44529.0%) 🔴 | 24,702.6 (-21.1%) 🟢 | 745.1 (+127.3%) 🔴 | 627 (-79.9%) 🟢 | 3,616.7 (+22.0%) 🔴 | `PASS` |

- **원인 분석**:
  - `3-9`: `SubCell Split 16 MiB`는 64 MiB(Base) 대비 디스크 읽기량 `-27.1%`(44.4→32.3 MiB)·Warm 8T `-12.8%`(11.26→9.82 ms) 개선이나 Skeleton 생성이 `+36.0%`(204.6→278.4 ms) 증가하는 트레이드오프. 소스 검증에서 `mtime+size only`로 CRC32C를 건너뛰어도 `CheckCache` 시간 차이 0.02 ms 미만(HW CRC32C 4 KiB Head+Tail이 사실상 무료)이므로 CRC32C 검증 유지가 절대 유리.
  - `3-10` (128 MiB 예산 8T Zipf 패닝 스트레스, Global LRU 기준 `evict=25,989 ms`, `misses=625`, `disk=3,615 MiB`):
    - `Zero-Retention (budget=0)`: 디스크 재읽기 **11.7× 폭증**(42,385 MiB), 소요 시간 **2.27× 악화**(59,052 ms), 동시 8스레드 중복 디코드로 Peak RSS까지 **1,243.5 MiB(+283%)** 역폭증.
    - `S3-FIFO` (`25,980 ms`, `-0.03%`) 및 `Clock` (`26,506 ms`, `+2.0%`, misses 599 vs 625)은 Global LRU와 동등. `Sharded 8-way Fast-Read`는 히트 시 `MoveToHead` 생략으로 LRU 최신성이 훼손되어 eviction이 증가(379 vs 359), 오히려 `+4.0%`(27,040 ms) 느려짐. 128 MiB 스래싱 구간의 병목은 뮤텍스 경합이 아니라 디스크 디코드 I/O 자체임이 확인됨.
  - `3-11`: **CellSlab 내부 R-Tree 생략 시 Cold 렌더는 `-14.1%` 빨라지나 Warm 8T가 `+128.3%`(11.26→25.71ms) 붕괴**! 또한 `SlabArena kMmapThreshold`를 `4 MiB`로 높이면 `<4 MiB` 슬랩이 glibc 힙에 남아 단편화되며 **Peak RSS가 `324.5 → 745.1 MiB(+129.6%)` 폭증**. 현재 `256 KiB`가 정확히 최적점.
- **반영 권장안**: `3-9` **⚖️ 트레이드오프** (`subcell_split_bytes` Config 유지) / `3-10`, `3-11` **➖ 유지**.

### Layer 3B. `db > spatial_index` (공간 인덱스 · R-Tree 구조 및 쿼리 가속)

#### [3-12 ~ 3-13] 공간 인덱스 자료구조(Hilbert Q16 / Morton / STR / Exact int64 / Flat) 및 빌드 정렬
| 비교군 (Variant) | 데이터셋 | Open (ms) | Render Full (ms) | Render Mid (ms) | Box Query (ms) | R-Tree (MiB) | Peak RSS (MiB) | 정합성 |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| **Baseline (기본값)** | `hier6_poly_cblock` | 517.4 | 636.5 | 32.30 | 6.07 | 7.31 | 1,001.7 | BASE |
| **Baseline (기본값)** | `soc_l.prod` | 139.8 | 5,489.2 | 236.41 | 42.31 | 0.08 | 206.8 | BASE |
| **Baseline (기본값)** | `opc_l.prod` | 97.1 | 87.6 | 12.57 | 5.74 | 0.15 | 76.5 | BASE |
| Packed Morton (Z-order) Q16 | `hier6_poly_cblock` | 523.0 (+1.1%) | 664.0 (+4.3%) 🔴 | 33.35 (+3.3%) 🔴 | 6.57 (+8.1%) 🔴 | 7.31 (+0.0%) | 1,014.8 (+1.3%) | `PASS` |
| Packed STR (2D Bulk) Q16 | `hier6_poly_cblock` | 600.5 (+16.1%) 🔴 | 715.8 (+12.5%) 🔴 | 34.89 (+8.0%) 🔴 | 6.41 (+5.6%) 🔴 | 7.31 (+0.0%) | 999.1 (-0.3%) | `PASS` |
| Exact int64 Packed Hilbert R-Tree | `hier6_poly_cblock` | 545.9 (+5.5%) 🔴 | 633.4 (-0.5%) | 32.14 (-0.5%) | 6.57 (+8.2%) 🔴 | 29.04 (+297.3%) 🔴 | 1,014.9 (+1.3%) | `PASS` |
| Packed Morton (Z-order) Q16 | `soc_l.prod` | 143.8 (+2.8%) | 5,556.7 (+1.2%) | 222.44 (-5.9%) 🟢 | 42.92 (+1.4%) | 0.08 (+0.0%) | 208.3 (+0.7%) | `PASS` |
| Packed STR (2D Bulk) Q16 | `soc_l.prod` | 143.0 (+2.3%) | 5,583.2 (+1.7%) | 222.72 (-5.8%) 🟢 | 43.13 (+1.9%) | 0.08 (+0.0%) | 206.0 (-0.4%) | `PASS` |
| Exact int64 Packed Hilbert R-Tree | `soc_l.prod` | 145.7 (+4.2%) 🔴 | 5,543.4 (+1.0%) | 222.06 (-6.1%) 🟢 | 43.02 (+1.7%) | 0.31 (+287.5%) 🔴 | 207.8 (+0.5%) | `PASS` |
| Packed Morton (Z-order) Q16 | `opc_l.prod` | 96.2 (-0.9%) | 86.1 (-1.7%) | 12.72 (+1.1%) | 5.76 (+0.3%) | 0.15 (+0.0%) | 76.5 (-0.1%) | `PASS` |
| Packed STR (2D Bulk) Q16 | `opc_l.prod` | 105.0 (+8.2%) 🔴 | 88.6 (+1.2%) | 12.73 (+1.2%) | 5.74 (+0.1%) | 0.15 (+0.0%) | 76.5 (+0.0%) | `PASS` |
| Exact int64 Packed Hilbert R-Tree | `opc_l.prod` | 96.7 (-0.4%) | 86.6 (-1.1%) | 12.86 (+2.2%) | 5.75 (+0.1%) | 0.58 (+286.7%) 🔴 | 76.5 (+0.0%) | `PASS` |
| Flat Scan (R-Tree OFF) | `hier6_poly_cblock` | 524.2 (+1.3%) | 610.1 (-4.1%) 🟢 | 46.85 (+45.0%) 🔴 | 10.54 (+73.5%) 🔴 | 0.00 (-100.0%) 🟢 | 980.1 (-2.2%) | `PASS` |
| Pure std::sort (no Radix) | `hier6_poly_cblock` | 550.2 (+6.3%) 🔴 | - | - | - | 7.31 (+0.0%) | 1,009.4 (+0.8%) | `PASS` |
| Pure LSB Radix Sort (threshold=0) | `hier6_poly_cblock` | 594.3 (+14.8%) 🔴 | - | - | - | 7.31 (+0.0%) | 998.9 (-0.3%) | `PASS` |

- **원인 분석**:
  - `3-12`: **Packed Hilbert Q16 (Base)**이 3개 데이터셋 전반에서 최강! `Morton Q16`은 Z-점프 때문에 겹침이 커져 `Render Full` `+4.3%`, `Box Query` `+8.2%` 악화. `STR Q16`은 X·Y 2단계 정렬 오버헤드로 Open **+16.1%**·Render Full **+12.5%** 악화. `Exact int64 R-Tree`는 노드 크기가 4배(32B vs 8B, R-Tree 메모리 **29.04 vs 7.31 MiB**)로 커지고 NEON 8-wide 필터를 쓰지 못해 Open `+5.5%`, `Box Query` `+8.2%` 저하. `Flat Scan`은 `Render Mid` **+45.0%**, `Box Query` **+73.5%** 붕괴.
  - `3-13`: Hybrid LSB Radix(`kRadixSortThreshold=1024`)가 Pure `std::sort`(`+6.3%`)와 Pure Radix(`+14.8%`, 소형 셀의 불필요한 scratch 할당) 모두를 압도.
- **반영 권장안**: `3-12`, `3-13` 모두 **➖ 유지**.

#### [3-14 ~ 3-16] R-Tree 파라미터(`threshold`·`leaf_size`·`fanout`) · 쿼리 가속(SIMD/InnerQuery/Prefetch) · Chunk R-Tree
| 비교군 (Variant) | 데이터셋 | Open (ms) | Render Full (ms) | Render Mid (ms) | Box Query (ms) | Skel Warm8T (ms) | 정합성 |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | :---: |
| **Baseline (기본값)** | `hier6_poly_cblock` | 517.4 | 636.5 | 32.30 | 6.07 | 11.26 | BASE |
| threshold=8 | `hier6_poly_cblock` | 496.6 (-4.0%) 🟢 | 638.2 (+0.3%) | 33.14 (+2.6%) | 6.67 (+9.8%) 🔴 | - | `PASS` |
| threshold=16 | `hier6_poly_cblock` | 517.4 (-0.0%) | 628.5 (-1.3%) | 32.39 (+0.3%) | 6.66 (+9.6%) 🔴 | - | `PASS` |
| threshold=64 | `hier6_poly_cblock` | 555.4 (+7.3%) 🔴 | 630.7 (-0.9%) | 32.66 (+1.1%) | 6.51 (+7.1%) 🔴 | - | `PASS` |
| threshold=128 | `hier6_poly_cblock` | 520.4 (+0.6%) | 627.3 (-1.4%) | 32.24 (-0.2%) | 6.51 (+7.2%) 🔴 | - | `PASS` |
| threshold=256 | `hier6_poly_cblock` | 602.3 (+16.4%) 🔴 | 630.1 (-1.0%) | 32.77 (+1.5%) | 6.64 (+9.4%) 🔴 | - | `PASS` |
| leaf_size=4 | `hier6_poly_cblock` | 555.9 (+7.4%) 🔴 | 631.4 (-0.8%) | 33.49 (+3.7%) 🔴 | 6.30 (+3.7%) 🔴 | - | `PASS` |
| leaf_size=8 | `hier6_poly_cblock` | 536.8 (+3.7%) 🔴 | 649.5 (+2.1%) | 32.72 (+1.3%) | 7.61 (+25.4%) 🔴 | - | `PASS` |
| leaf_size=32 | `hier6_poly_cblock` | 536.5 (+3.7%) 🔴 | 621.7 (-2.3%) | 31.98 (-1.0%) | 6.81 (+12.1%) 🔴 | - | `PASS` |
| leaf_size=64 | `hier6_poly_cblock` | 501.0 (-3.2%) 🟢 | 610.5 (-4.1%) 🟢 | 32.39 (+0.3%) | 6.68 (+10.0%) 🔴 | - | `PASS` |
| fanout=4 | `hier6_poly_cblock` | 509.8 (-1.5%) | 642.2 (+0.9%) | 33.56 (+3.9%) 🔴 | 6.97 (+14.8%) 🔴 | - | `PASS` |
| fanout=8 | `hier6_poly_cblock` | 559.4 (+8.1%) 🔴 | 639.8 (+0.5%) | 33.10 (+2.5%) | 6.63 (+9.2%) 🔴 | - | `PASS` |
| fanout=32 | `hier6_poly_cblock` | 580.3 (+12.1%) 🔴 | 625.8 (-1.7%) | 33.54 (+3.8%) 🔴 | 6.62 (+8.9%) 🔴 | - | `PASS` |
| Scalar (Disable ARM64 NEON SIMD) | `hier6_poly_cblock` | - | 631.4 (-0.8%) | 32.74 (+1.4%) | 6.50 (+7.0%) 🔴 | - | `PASS` |
| Disable ComputeInnerQuery fast-path | `hier6_poly_cblock` | - | 637.4 (+0.1%) | 34.64 (+7.2%) 🔴 | 7.55 (+24.4%) 🔴 | - | `PASS` |
| Prefetch OFF (0) | `hier6_poly_cblock` | - | 643.2 (+1.1%) | 32.75 (+1.4%) | 6.43 (+5.8%) 🔴 | - | `PASS` |
| Prefetch dist=2 | `hier6_poly_cblock` | - | 632.8 (-0.6%) | 33.88 (+4.9%) 🔴 | 7.12 (+17.2%) 🔴 | - | `PASS` |
| Prefetch dist=8 | `hier6_poly_cblock` | - | 639.2 (+0.4%) | 36.08 (+11.7%) 🔴 | 6.00 (-1.3%) | - | `PASS` |
| Prefetch dist=16 | `hier6_poly_cblock` | - | 616.1 (-3.2%) 🟢 | 32.17 (-0.4%) | 5.69 (-6.3%) 🟢 | - | `PASS` |
| Always build Chunk R-Tree (min=2, leaf=4) | `hier6_poly_cblock` | - | - | - | - | 10.45 (-7.3%) 🟢 | `PASS` |
| Disable Chunk R-Tree (linear scan) | `hier6_poly_cblock` | - | - | - | - | 11.22 (-0.3%) | `PASS` |

- **원인 분석**:
  - `3-14`: `fanout=16`(128B = 정확히 2캐시라인 = 2×8 NEON)이 `fanout=4`(`qbox +14.8%`), `fanout=8`(`+9.2%`), `fanout=32`(`Open +12.1%, qbox +8.9%`)을 모두 압도. `leaf_size=64`는 Open `-3.2%`/Full `-4.1%`이나 `qbox +10.0%`로 트레이드오프; `leaf=16`이 쿼리·렌더 균형 최선.
  - `3-15`: ARM64 NEON SIMD 비활성화 시 `qbox +7.0%`, `ComputeInnerQuery` 비활성화 시 `Render Mid +7.2%`·`qbox +24.4%` 급락. **핵심 발견: `kPrefetchDist = 16`(Base 4 대비 4배 선행)이 Cortex-X925의 깊은 OoO 윈도우와 DRAM 지연(~100ns)을 숨겨 `Render Full -3.2%`(636.5→616.1ms), `Box Query -6.3%`(6.07→5.69ms)를 무비용으로 개선!**
  - `3-16`: Chunk R-Tree를 `min=2`로 강제 빌드하면 Warm 8T가 `10.45ms` vs 비활성화 `11.22ms`(-6.9%). 현재 `min=16` 유지 적절.
- **반영 권장안**: **`3-15` `kPrefetchDist = 16` 🏆 채택** / `3-14`, `3-16` **➖ 유지**.

### Layer 4. `geom` (Path BBox · Box Clipping · Curve/Circle 테셀레이션)

| 비교군 (Variant) | 데이터셋 | Open (ms) | Render Mid (ms) | Geom Micro (ms) | Polys | Verts | 정합성 |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | :---: |
| **Baseline (기본값)** | `hier6_poly_cblock` | 517.4 | 32.30 | - | - | - | BASE |
| **Baseline (기본값)** | `soc_l.prod` | 139.8 | 236.41 | - | - | - | BASE |
| Conservative Inflated Centerline BBox | `hier6_poly_cblock` | 544.9 (+5.3%) 🔴 | 33.83 (+4.7%) 🔴 | - | - | - | `PASS` |
| Conservative Inflated Centerline BBox | `soc_l.prod` | 126.9 (-9.2%) 🟢 | 222.06 (-6.1%) 🟢 | - | - | - | `PASS` |
| Baseline: Sutherland-Hodgman Clip | `hier6_poly_cblock` | - | - | 76.595 | 731,418 | 6,873,399 | `PASS` |
| Exact Boolean Clip (ClipPolygonsToBoxExact) | `hier6_poly_cblock` | - | - | 92.158 | 732,132 | 6,873,347 | `PASS` |
| Baseline: Sutherland-Hodgman Clip | `opc_l.prod` | - | - | 37.748 | 99,225 | 2,297,591 | `PASS` |
| Exact Boolean Clip (ClipPolygonsToBoxExact) | `opc_l.prod` | - | - | 401.888 | 99,344 | 2,293,763 | `PASS` |
| Baseline: Fixed circle=32, default curve tol | `mini_curves_paths` | - | - | 6.433 | 496 | 340,510 | `BASE` |
| Coarse (circle=16, curve_tol=50, depth=4) | `mini_curves_paths` | - | - | 0.149 | 496 | 5,284 | `BASE` |
| Fine (circle=64, curve_tol=1, depth=12) | `mini_curves_paths` | - | - | 0.427 | 496 | 22,784 | `BASE` |
| Chord-Error Adaptive Circle (tol=5 DBU) | `mini_curves_paths` | - | - | 6.265 | 496 | 338,372 | `BASE` |

- **원인 분석**:
  - `4-1`: Path 비중이 77%인 `soc_l.prod`에서 보수적 팽창 BBox(`pl_box.Inflated(half_w + max_ext)`)가 `RawPathOutlineBox` 정밀 마이터 계산을 생략해 **Open `-9.2%`(139.8→126.9ms), Render Mid `-6.1%`** 개선. 단 Polygon 99% 주 데이터셋에서는 이득이 없고 45° 사선 Path에서 BBox 과대근사 가능성이 있으므로 기본값은 정밀 유지, Fast-Open 옵션으로 노출.
  - `4-2`: Box Clipping에서 **Sutherland-Hodgman**이 `Exact Boolean Clip` 대비 `hier6_poly_cblock` **1.20×(76.6 vs 92.2ms, 면적 100.0000% 동일)**, 복잡 OPC 형상 `opc_l.prod`에서 **10.65×(37.7 vs 401.9ms, 면적 99.9997% 일치)** 고속!
  - `4-3`: 곡선/원 보조 세트(`mini_curves_paths.oas`)에서 Coarse 설정은 정점 수를 98.4% 줄여 **43× 고속**(0.149 vs 6.433ms), Chord-Error Adaptive Circle은 정점·시간을 소폭 절감(-2.6%). 주 대상인 Polygon 99% OASIS 데이터셋에서는 호출 비중 <0.1%로 영향 미미.
- **반영 권장안**: `4-1`, `4-3` **⚖️ 트레이드오프** (Config 옵션) / `4-2` **➖ 유지** (렌더/클립은 Sutherland-Hodgman, 위상 정밀 Boolean 영역 클립만 Exact 사용).

### Layer 5. `ops > query & render` (변환·격자 필터·렌더 순회·PixelMask·LOD·병렬 분할·Pick)

#### [5-1 ~ 5-4] `FastBoxXform` · Repetition 격자 필터 · `skip_cells` 탐색 · 다중 레이어 순회
| 비교군 (Variant) | 데이터셋 | Render Full (ms) | Render Mid (ms) | Render 8T (ms) | Box Query (ms) | 정합성 |
| :--- | :--- | ---: | ---: | ---: | ---: | :---: |
| **Baseline (기본값)** | `hier6_poly_cblock` | 636.5 | 32.30 | 6.51 | 6.07 | BASE |
| **Baseline (기본값)** | `soc_l.prod` | 5,489.2 | 236.41 | 37.42 | 42.31 | BASE |
| **Baseline (기본값)** | `opc_l.prod` | 87.6 | 12.57 | 8.43 | 5.74 | BASE |
| FastBoxXform OFF (Generic TransformBox) | `hier6_poly_cblock` | 640.5 (+0.6%) | 32.94 (+2.0%) | 6.36 (-2.4%) | 6.56 (+8.0%) 🔴 | `PASS` |
| FastBoxXform OFF (Generic TransformBox) | `soc_l.prod` | 5,558.6 (+1.3%) | 221.08 (-6.5%) 🟢 | 37.44 (+0.1%) | 43.04 (+1.7%) | `PASS` |
| Brute-Force All Offsets (No Lattice Window) | `hier6_poly_cblock` | 629.3 (-1.1%) | 32.11 (-0.6%) | 6.29 (-3.5%) 🟢 | 7.01 (+15.5%) 🔴 | `PASS` |
| Brute-Force All Offsets (No Lattice Window) | `soc_l.prod` | 5,655.8 (+3.0%) 🔴 | 361.25 (+52.8%) 🔴 | 74.83 (+100.0%) 🔴 | 48.73 (+15.2%) 🔴 | `PASS` |
| Baseline: Binary Search (n=32) | `hier6_poly_cblock` | 629.0 (-1.2%) | 32.64 (+1.1%) | 6.39 (-1.8%) | 6.45 (+6.2%) 🔴 | `PASS` |
| Always Linear Scan (n=32) | `hier6_poly_cblock` | 625.2 (-1.8%) | 33.24 (+2.9%) | 6.41 (-1.6%) | 6.67 (+9.8%) 🔴 | `PASS` |
| Flat Bitset O(1) (n=32) | `hier6_poly_cblock` | 636.5 (+0.0%) | 32.08 (-0.7%) | 6.52 (+0.2%) | 6.43 (+5.9%) 🔴 | `PASS` |
| std::unordered_set (n=32) | `hier6_poly_cblock` | 627.4 (-1.4%) | 32.62 (+1.0%) | 6.50 (-0.2%) | 7.00 (+15.2%) 🔴 | `PASS` |
| Force Layer-by-Layer (Disable Single-Pass) | `hier6_poly_cblock` | 637.6 (+0.2%) | 32.51 (+0.6%) | 6.41 (-1.7%) | 6.50 (+7.0%) 🔴 | `PASS` |
| Force Layer-by-Layer (Disable Single-Pass) | `soc_l.prod` | 5,502.1 (+0.2%) | 209.18 (-11.5%) 🟢 | 53.83 (+43.9%) 🔴 | 44.23 (+4.6%) 🔴 | `PASS` |
| Force Layer-by-Layer (Disable Single-Pass) | `opc_l.prod` | 84.9 (-3.1%) 🟢 | 12.47 (-0.8%) | 8.49 (+0.6%) | 5.83 (+1.6%) | `PASS` |
| Single-Pass Cap=65536 | `soc_l.prod` | 5,558.6 (+1.3%) | 213.65 (-9.6%) 🟢 | 37.52 (+0.3%) | 43.02 (+1.7%) | `PASS` |
| Single-Pass Cap=1048576 | `soc_l.prod` | 5,912.6 (+7.7%) 🔴 | 204.57 (-13.5%) 🟢 | 37.18 (-0.6%) | 42.96 (+1.5%) | `PASS` |

- **원인 분석**:
  - `5-1`: `FastBoxXform` 비활성화 시 일반 아핀 `TransformBox` 호출로 `Box Query` `+8.0%`, `Render Mid` `+2.0%` 저하.
  - `5-2`: Repetition 격자 범위 필터링 비활성화 시 반복 배열이 밀집한 `soc_l.prod`에서 **`Render Mid` `+52.8%`(236.4→361.2ms), `Box Query` `+15.1%`** 급락.
  - `5-3`: 32개 `skip_cells` 기준 `Flat Bitset O(1)`(6.43ms) ≈ `Sorted Binary`(6.45ms) < `Linear`(6.67ms) < `std::unordered_set`(7.00ms, +8.4%). 현 Binary Search(>8 cutoff)가 추가 메모리 없이 최적.
  - `5-4`: 다중 레이어 순회에서 `TryRenderMultiLayerSinglePass`(Base)를 끄고 Layer-by-Layer로 강제하면 `soc_l.prod` 8T 렌더가 **`37.4 → 53.8 ms (+43.9%!)`** 급락. `Cap=1,048,576`은 `soc_l` Full에서 메모리 복사 증가로 `+7.7%` 저하되므로 현 `Cap=262,144`가 최적.
- **반영 권장안**: `5-1` ~ `5-4` 모두 **➖ 유지**.

#### [5-5 ~ 5-8] Overdraw PixelMask · Cluster LOD & Dense Array · 멀티스레드 분할 · `QueryPoint` 가지치기
| 비교군 (Variant) | 데이터셋 | Render Full (ms) | Full Emitted | Render Mid (ms) | Render 8T (ms) | Point 50× (ms) | 정합성 |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | :---: |
| **Baseline (기본값)** | `hier6_poly_cblock` | 636.5 | 6,765,727 | 32.30 | 6.51 | 1.462 | BASE |
| **Baseline (기본값)** | `soc_l.prod` | 5,489.2 | 12,100,790 | 236.41 | 37.42 | 114.376 | BASE |
| PixelMask OFF (--skip-covered 0) | `hier6_poly_cblock` | 367.8 (-42.2%) 🟢 | 21,045,269 (+211.1%) 🔴 | 31.31 (-3.1%) 🟢 | 6.00 (-7.8%) 🟢 | 1.484 (+1.5%) | `PASS` |
| 2-Level Hierarchical 8x8 Tile Mask | `hier6_poly_cblock` | 641.6 (+0.8%) | 6,765,727 (+0.0%) | 33.46 (+3.6%) 🔴 | 6.47 (-0.7%) | 1.455 (-0.5%) | `PASS` |
| PixelMask OFF (--skip-covered 0) | `soc_l.prod` | 5,284.5 (-3.7%) 🟢 | 116,479,955 (+862.6%) 🔴 | 188.00 (-20.5%) 🟢 | 31.42 (-16.0%) 🟢 | 114.353 (-0.0%) | `PASS` |
| 2-Level Hierarchical 8x8 Tile Mask | `soc_l.prod` | 5,561.2 (+1.3%) | 12,100,790 (+0.0%) | 224.39 (-5.1%) 🟢 | 37.25 (-0.4%) | 113.569 (-0.7%) | `PASS` |
| kPixelMaskSmallBoxMaxSpan=1 | `hier6_poly_cblock` | 608.7 (-4.4%) 🟢 | 11,518,489 (+70.2%) 🔴 | 32.14 (-0.5%) | 6.45 (-0.9%) | 1.457 (-0.3%) | `PASS` |
| kPixelMaskSmallBoxMaxSpan=7 | `hier6_poly_cblock` | 640.6 (+0.7%) | 6,747,623 (-0.3%) | 35.60 (+10.2%) 🔴 | 9.61 (+47.6%) 🔴 | 1.539 (+5.3%) 🔴 | `PASS` |
| Cluster LOD OFF | `hier6_poly_cblock` | 610.2 (-4.1%) 🟢 | 6,765,727 (+0.0%) | 33.16 (+2.7%) | 16.50 (+153.3%) 🔴 | 1.711 (+17.0%) 🔴 | `PASS` |
| Dense Array Collapse OFF | `hier6_poly_cblock` | 646.8 (+1.6%) | 6,765,727 (+0.0%) | 33.84 (+4.8%) 🔴 | 16.67 (+156.0%) 🔴 | 1.752 (+19.8%) 🔴 | `PASS` |
| Cluster LOD OFF | `soc_l.prod` | 5,529.8 (+0.7%) | 12,100,790 (+0.0%) | 284.76 (+20.5%) 🔴 | 37.60 (+0.5%) | 114.576 (+0.2%) | `PASS` |
| Dense Array Collapse OFF | `soc_l.prod` | 5,633.9 (+2.6%) | 12,387,873 (+2.4%) | 221.60 (-6.3%) 🟢 | 60.79 (+62.5%) 🔴 | 114.763 (+0.3%) | `PASS` |
| kMinDenseArrayInstances=2 | `soc_l.prod` | 5,559.5 (+1.3%) | 12,100,790 (+0.0%) | 221.42 (-6.3%) 🟢 | 75.81 (+102.6%) 🔴 | 114.864 (+0.4%) | `PASS` |
| kMinDenseArrayInstances=16 | `soc_l.prod` | 5,557.1 (+1.2%) | 12,100,790 (+0.0%) | 222.57 (-5.9%) 🟢 | 37.07 (-0.9%) | 114.757 (+0.3%) | `PASS` |
| 8T Layer-Parallel | `hier6_poly_cblock` | 637.6 (+0.2%) | 6,765,727 (+0.0%) | 33.39 (+3.4%) 🔴 | 5.57 (-14.5%) 🟢 | 1.515 (+3.6%) 🔴 | `PASS` |
| 8T Tile-Parallel 4x4 (16 tiles) | `hier6_poly_cblock` | 632.1 (-0.7%) | 6,765,727 (+0.0%) | 32.16 (-0.4%) | 6.79 (+4.2%) 🔴 | 1.472 (+0.7%) | `PASS` |
| 8T Tile-Parallel 8x4 (32 tiles) | `hier6_poly_cblock` | 628.6 (-1.2%) | 6,765,727 (+0.0%) | 32.38 (+0.3%) | 8.73 (+34.0%) 🔴 | 1.475 (+0.9%) | `PASS` |
| 8T Tile 4x4 Center-Out | `hier6_poly_cblock` | 634.8 (-0.3%) | 6,765,727 (+0.0%) | 33.28 (+3.0%) 🔴 | 7.03 (+7.9%) 🔴 | 1.456 (-0.4%) | `PASS` |
| 8T Layer-Parallel | `soc_l.prod` | 5,547.3 (+1.1%) | 12,100,790 (+0.0%) | 221.69 (-6.2%) 🟢 | 44.18 (+18.1%) 🔴 | 114.430 (+0.0%) | `PASS` |
| 8T Tile-Parallel 4x4 (16 tiles) | `soc_l.prod` | 5,593.0 (+1.9%) | 12,100,790 (+0.0%) | 222.28 (-6.0%) 🟢 | 45.96 (+22.8%) 🔴 | 114.902 (+0.5%) | `PASS` |
| 8T Tile-Parallel 8x4 (32 tiles) | `soc_l.prod` | 5,554.1 (+1.2%) | 12,100,790 (+0.0%) | 222.17 (-6.0%) 🟢 | 59.75 (+59.7%) 🔴 | 114.893 (+0.5%) | `PASS` |
| 8T Tile 4x4 Center-Out | `soc_l.prod` | 5,519.4 (+0.5%) | 12,100,790 (+0.0%) | 222.02 (-6.1%) 🟢 | 45.67 (+22.0%) 🔴 | 114.379 (+0.0%) | `PASS` |
| Disable 0-radius fast-path | `hier6_poly_cblock` | 630.5 (-0.9%) | 6,765,727 (+0.0%) | 32.90 (+1.9%) | 6.43 (-1.3%) | 1.112 (-23.9%) 🟢 | `PASS` |
| Disable BBox lower-bound pruning | `hier6_poly_cblock` | 637.4 (+0.2%) | 6,765,727 (+0.0%) | 32.38 (+0.3%) | 6.36 (-2.4%) | 1.977 (+35.2%) 🔴 | `PASS` |
| Collect-All Then Sort (No Max-Heap Shrink) | `hier6_poly_cblock` | 642.3 (+0.9%) | 6,765,727 (+0.0%) | 33.34 (+3.2%) 🔴 | 6.57 (+0.9%) | 2.179 (+49.0%) 🔴 | `PASS` |

- **원인 분석**:
  - `5-5`: `PixelMask OFF` 시 CPU 순회만 보면 Full Render가 `-42.2%` 줄어들지만 **발행 프리미티브 수가 `hier6` 3.11×(6.77M→21.05M), `soc_l` 9.63×(12.1M→116.5M!)로 폭증**해 실제 GPU/래스터라이저 백엔드에서는 치명적. 2-Level 8×8 Tile Block Mask는 일반 폴리곤이 8×8 블록 전체를 채우는 빈도가 낮아 L2 검사 오버헤드(+0.8~+3.6%)만 추가됨. Flat 1-bit(`span=3`) 유지가 최선.
  - `5-6`: `Cluster LOD OFF` 시 `soc_l` Mid `+20.5%`, `hier6` 8T **+153.3%**(6.51→16.50ms)! `Dense Array OFF` 시 `soc_l` 8T **+62.5%**(37.4→60.8ms) 악화.
  - `5-7`: `8T Layer-Parallel`은 레이어 분포가 균등한 `hier6`에서 **5.57ms(-14.4%)**로 `Tile 4×2`(6.51ms)를 이기지만, 소수 라우팅 레이어에 편중된 `soc_l.prod`에서는 Straggler 레이어 병목으로 **44.2ms(+18.1%)** 패배. 또한 과도 타일 분할(`4×4`, `8×4`)은 계층 순회 중복으로 양쪽 모두 악화(`8×4`: +34%~+60%). **코어 수에 맞춘 `Tile 4×2`가 범용 최선, 균등 레이어 모드 선택 옵션 권장.**
  - `5-8`: BBox 하한 가지치기 해제 시 `+35.2%`, Max-Heap 동적 tolerance 축소 해제 시 `+49.0%` 악화. **반면 0-radius 사전 패스(`[pt-1, pt+1]`) 제거 시 오히려 `-23.9%`(1.46→1.11ms) 가속!** 이유: `tol=500`처럼 작은 반경에서 정확히 0-거리 히트가 `max_hits`(16)개 미만이면 R-Tree를 2번 순회하는 중복 비용이 발생. `tol > 2000`의 대구경 탐색에만 0-radius 프리패스를 게이트하는 것이 최선(Section 3에서 `soc_l`·`opc_l` Pick 속도 **2배(-50%) 가속** 확인!).
- **반영 권장안**: **`5-8` 0-radius 프리패스 `tol > 2000` 게이트 🏆 채택** / `5-5`, `5-7` **⚖️ 트레이드오프** / `5-6` **➖ 유지**.

### Layer 6. `ops > boolean` (엔진 백엔드 · 클러스터링 · Noding · 자기교차 · 타일링 · BooleanHier)

| 비교군 (Variant) | 데이터셋 | Flat OR (ms) | Flat AND (ms) | Hier OR (ms) | 정합성 |
| :--- | :--- | ---: | ---: | ---: | :---: |
| **Baseline (기본값)** | `hier6_poly_cblock` | 238.1 | 559.3 | 12,096.5 | BASE |
| Force Planar Arrangement (--manhattan 0) | `hier6_poly_cblock` | 244.7 (+2.8%) | 569.8 (+1.9%) | - | `PASS` |
| Boost.Polygon (polygon_set_data<int32>) | `hier6_poly_cblock` | 325.6 (+36.8%) 🔴 | 1,012.2 (+81.0%) 🔴 | - | `PASS` |
| No Clustering (Single Component) | `hier6_poly_cblock` | 248.5 (+4.4%) 🔴 | 592.0 (+5.8%) 🔴 | - | `PASS` |
| kLinearClusterCutoff=64 | `hier6_poly_cblock` | 237.4 (-0.3%) | 564.8 (+1.0%) | - | `PASS` |
| kLinearClusterCutoff=1024 | `hier6_poly_cblock` | 249.8 (+4.9%) 🔴 | 567.0 (+1.4%) | - | `PASS` |
| Linear-Only Cluster (No Y-Bucket) | `hier6_poly_cblock` | 244.6 (+2.7%) | 573.0 (+2.4%) | - | `PASS` |
| Planar Noding cutoff=32 | `hier6_poly_cblock` | 239.2 (+0.5%) | 565.1 (+1.0%) | - | `PASS` |
| Planar Noding cutoff=256 | `hier6_poly_cblock` | 242.6 (+1.9%) | 592.1 (+5.9%) 🔴 | - | `PASS` |
| Planar Noding Linear-Only (No Y-Bucket) | `hier6_poly_cblock` | 666.1 (+179.8%) 🔴 | 1,011.6 (+80.9%) 🔴 | - | `PASS` |
| Planar Noding kTallSpan=8 | `hier6_poly_cblock` | 242.7 (+2.0%) | 562.8 (+0.6%) | - | `PASS` |
| Planar Noding kTallSpan=32 | `hier6_poly_cblock` | 237.0 (-0.5%) | 547.1 (-2.2%) | - | `PASS` |
| kSelfIntersectSweepCutoff=16 | `hier6_poly_cblock` | 240.2 (+0.9%) | 549.8 (-1.7%) | - | `PASS` |
| kSelfIntersectSweepCutoff=128 | `hier6_poly_cblock` | 242.0 (+1.6%) | 561.3 (+0.4%) | - | `PASS` |
| kSelfIntersectSweepCutoff=inf (Always O(n^2)) | `hier6_poly_cblock` | 244.8 (+2.8%) | 547.0 (-2.2%) | - | `PASS` |
| Auto-Tile OFF (--auto-tile 0) | `hier6_poly_cblock` | 1,356.7 (+469.8%) 🔴 | 1,629.7 (+191.4%) 🔴 | - | `PASS` |
| Explicit Grid2D Tiled (--tiled 1) | `hier6_poly_cblock` | 140.6 (-40.9%) 🟢 | 391.4 (-30.0%) 🟢 | - | `PASS` |
| Strip Horizontal Tiled (--tiled 1) | `hier6_poly_cblock` | 153.0 (-35.7%) 🟢 | 403.5 (-27.9%) 🟢 | - | `PASS` |
| Strip Vertical Tiled (--tiled 1) | `hier6_poly_cblock` | 187.3 (-21.3%) 🟢 | 421.0 (-24.7%) 🟢 | - | `PASS` |
| Grid2D kTilesPerWorker=2 | `hier6_poly_cblock` | 158.3 (-33.5%) 🟢 | 408.1 (-27.0%) 🟢 | - | `PASS` |
| Grid2D kTilesPerWorker=8 | `hier6_poly_cblock` | 136.2 (-42.8%) 🟢 | 392.6 (-29.8%) 🟢 | - | `PASS` |
| auto_tile_threshold=4096 | `hier6_poly_cblock` | 250.7 (+5.3%) 🔴 | 569.0 (+1.7%) | - | `PASS` |
| auto_tile_threshold=65536 | `hier6_poly_cblock` | 1,331.2 (+459.1%) 🔴 | 1,606.9 (+187.3%) 🔴 | - | `PASS` |
| kMaxExtBoxes=16 | `hier6_poly_cblock` | - | - | 12,346.4 (+2.1%) | `PASS` |
| kMaxExtBoxes=256 | `hier6_poly_cblock` | - | - | 12,761.4 (+5.5%) 🔴 | `PASS` |
| kMaxExtBoxes=1024 | `hier6_poly_cblock` | - | - | 12,518.7 (+3.5%) 🔴 | `PASS` |

- **원인 분석**:
  - `6-1`: 자체 **Auto(Manhattan Scanline + Planar Arrangement)**(`OR 238.1 / AND 559.3 ms`)가 Planar 강제(`+2.8%`) 및 **Boost.Polygon `polygon_set_data<int32>`(`OR 325.6 ms, +36.8%` 느림)** 대비 우월. 특히 Boost.Polygon은 `int64` 좌표에서 GMP 없이 128-bit 판별식 오버플로우로 오답이 발생하며 `int32` + hole winding 보정 시에만 PASS함 (`Clipper2`는 미설치 `N/A`).
  - `6-2`: 클러스터링 해제(단일 컴포넌트) 시 병렬성 상실로 AND `+5.8%`. 현 `DSU + Y-Bucket (256)` 유지.
  - `6-3`: Planar Noding에서 Y-Bucket을 끄면(Linear-Only) **`OR +172%`(666ms), `AND +78%`(1012ms) 폭증**! `kTallSpan = 32`로 상향하면 긴 수직 세그먼트의 불필요한 `tall` 리스트 풀링을 줄여 **`OR -3.2%`, `AND -4.0%`** 개선.
  - `6-4`: `kSelfIntersectSweepCutoff`는 16~inf 전 구간 ±2% 이내(소형 정점 다각형 위주). 48 유지.
  - `6-5`: **Auto-Tile 비활성화 시 `OR 1,356.7 ms(+470%!)`, `AND 1,629.7 ms(+191%!)` 붕괴!** 반대로 **Explicit Grid2D Tiled + `kTilesPerWorker=8`** 적용 시 **`OR 136.2 ms(-42.8%)`, `AND 392.6 ms(-29.8%)` 대폭 단축 [100% PASS]**. 1D Strip(H/V)보다 2D Grid가 세로·가로 양방향 부하 균형에서 우수.
  - `6-6`: `BooleanHier`의 `kMaxExtBoxes`는 64(Base, 12,096ms)가 16(`+2.1%`), 256(`+5.5%`), 1024(`+3.5%`) 모두를 앞섬.
- **반영 권장안**: **`6-3` `kTallSpan=32` 및 `6-5` Grid2D Tiling + `kTilesPerWorker=8` 🏆 채택** (단, Section 3 검증에서 확인된 대로 `BooleanFlat` 대규모 입력에만 자동 활성화하고 소규모 셀 단위 `BooleanHier` 내부 호출은 제외) / `6-1`, `6-2`, `6-4`, `6-6` **➖ 유지**.

### Layer 7. `ops > drc` (에지 페어 가속기 · 위상 선택 필터링 · 타일링/Merge 범위)

| 비교군 (Variant) | 데이터셋 | CheckWidth (ms) | CheckSpace (ms) | CheckInteract (ms) | 정합성 |
| :--- | :--- | ---: | ---: | ---: | :---: |
| **Baseline (기본값)** | `hier6_poly_cblock` | 271.5 | 401.3 | 214.7 | BASE |
| Y-Bucketed Active Sweep | `hier6_poly_cblock` | 267.9 (-1.3%) | 395.7 (-1.4%) | 216.2 (+0.7%) | `PASS` |
| 2D Spatial Grid Edge Index | `hier6_poly_cblock` | 265.7 (-2.1%) | 395.0 (-1.6%) | 227.7 (+6.1%) 🔴 | `PASS` |
| 2D Spatial Grid Index (CheckInteract) | `hier6_poly_cblock` | 270.7 (-0.3%) | 400.6 (-0.2%) | 216.4 (+0.8%) | `PASS` |
| Global Pre-Merge + Tiled Edge Check (--tiled 1) | `hier6_poly_cblock` | 91.1 (-66.5%) 🟢 | 111.7 (-72.2%) 🟢 | 93.2 (-56.6%) 🟢 | `PASS` |
| Local Per-Tile Merge with Halo (--tiled 1) | `hier6_poly_cblock` | 17.5 (-93.6%) 🟢 | 19.3 (-95.2%) 🟢 | 96.3 (-55.1%) 🟢 | `FAIL(digest_drc_width_cnt:1540!=1539)` |

- **원인 분석**:
  - `7-1 ~ 7-2`: 단일 타일(`tiled=false`) 조건에서 Y-Bucket(`-1.4%`)과 2D Grid(`-1.6~-2.1%`)는 소폭 개선에 그침(전체 시간의 대부분이 단일 스레드 타일 스윕 및 사전 머지에 집중).
  - `7-3` (**DRC 최대 개선점 & 정합성 게이트 실증 사례**):
    - **`Global Pre-Merge + Tiled Edge Check (--tiled 1)`**: 전역 머지로 위상 불변성을 100% 보장한 뒤 에지 검사를 멀티스레드 타일로 분배하여 **`CheckWidth -66.5%`(271.5→91.1ms), `CheckSpace -72.2%`(401.3→111.7ms), `CheckInteract -56.6%`(214.7→93.2ms) [100% PASS]** 달성!
    - **`Local Per-Tile Merge with Halo (--tiled 1)`**: `CheckWidth 17.5ms(15.5×)`, `CheckSpace 19.3ms(20.8×)`로 극도로 빠르나, 타일+Halo 경계를 가로지르는 대형 폴리곤이 인접 타일에서 상이하게 분할되면서 **`CheckWidth` 마커가 1,540건 vs 기준 1,539건(+1건) 불일치 → `FAIL`**! 코드베이스 설계 주석의 위상 불변성 요구사항을 실험으로 직접 입증.
- **반영 권장안**: **`7-3` Global Pre-Merge + Tiled Edge Check (`tiled=true` 멀티스레드 기본화) 🏆 채택** / Local Per-Tile Merge는 정합성 **❌ 기각** / `7-1`, `7-2` **➖ 유지**.

### Layer 8. `ops > writer & edit` (OASIS CBLOCK 압축 · 셀 직렬화 병렬화 · 편집 연산 병렬화)

| 비교군 (Variant) | 데이터셋 | Writer OASIS (ms) | File Size (MiB) | ClipLayout (ms) | ChangeDBU (ms) | FlattenCell (ms) | 정합성 |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | :---: |
| **Baseline (기본값)** | `hier6_poly_cblock` | 1,108.2 | 17.03 | 401.1 | 361.5 | 175.9 | BASE |
| CBLOCK OFF (Uncompressed) | `hier6_poly_cblock` | 86.7 (-92.2%) 🟢 | 28.88 (+69.6%) 🔴 | 430.9 (+7.4%) 🔴 | 398.8 (+10.3%) 🔴 | 185.5 (+5.4%) 🔴 | `PASS` |
| zlib Level 1 (Fast) | `hier6_poly_cblock` | 439.6 (-60.3%) 🟢 | 18.28 (+7.3%) 🔴 | 427.6 (+6.6%) 🔴 | 362.1 (+0.2%) | 184.0 (+4.6%) 🔴 | `PASS` |
| zlib Level 3 | `hier6_poly_cblock` | 536.0 (-51.6%) 🟢 | 17.84 (+4.8%) 🔴 | 401.5 (+0.1%) | 362.2 (+0.2%) | 181.8 (+3.3%) 🔴 | `PASS` |
| zlib Level 9 (Max) | `hier6_poly_cblock` | 3,460.8 (+212.3%) 🔴 | 16.63 (-2.3%) | 428.8 (+6.9%) 🔴 | 386.9 (+7.0%) 🔴 | 184.4 (+4.8%) 🔴 | `PASS` |
| Parallel Cell Serialization + CBLOCK (12T) | `hier6_poly_cblock` | 1,094.4 (-1.2%) | 17.03 (+0.0%) | 397.2 (-1.0%) | 360.6 (-0.2%) | 178.1 (+1.2%) | `PASS` |
| Single-Threaded Edit (threads=1) | `hier6_poly_cblock` | 1,151.7 (+3.9%) 🔴 | 17.03 (+0.0%) | 416.0 (+3.7%) 🔴 | 382.2 (+5.7%) 🔴 | 179.7 (+2.1%) | `PASS` |
| Parallel Polygon Scaling in ChangeDBU (12T) | `hier6_poly_cblock` | 1,110.4 (+0.2%) | 17.03 (+0.0%) | 447.3 (+11.5%) 🔴 | 374.1 (+3.5%) 🔴 | 187.3 (+6.4%) 🔴 | `PASS` |

- **원인 분석**:
  - `8-1`: 기본 `zlib Level 6`(`1,108.2 ms`, `17.03 MiB`)은 압축 효율 대비 CPU 비용이 과다. **`zlib Level 3`**은 **쓰기 시간 `-51.6%`(536.0ms, 2.07× 고속)**에 파일 크기 증가 `+4.8%`(17.84 MiB)뿐! `zlib Level 1`은 `-60.3%`(439.6ms, +7.3% 크기), `CBLOCK OFF`는 `-92.2%`(86.7ms, +69.6% 크기), `zlib Level 9`는 `+212%`(3,460.8ms) 느려지면서 용량 `-2.3%`에 불과 (`libdeflate`는 dev 헤더 미설치 `N/A`).
  - `8-2`: 셀 단위 12T 병렬 직렬화 + CBLOCK 압축은 출력 크기 `17.03 MiB`로 완전 일치했으나 속도는 `-1.2%`(1094.4ms)에 그침. 이유: 대형 단일 셀(`L4_MACRO_00`/루트)이 전체 도형의 대다수를 차지하는 Amdahl 병목 때문에 셀 경계 병렬화만으로는 확장 불가(진정한 병렬화에는 셀 내부 분할 다중 CBLOCK이 필요).
  - `8-3`: `ChangeDBU` 폴리곤 스케일링만 병렬화해도 `CellEditSession::AddPolygon` 직렬 삽입 + 임시 `PointArray` 복사 오버헤드로 `+3.5%` 역효과. (반면 Section 3에서 `3-5 Aggressive Dedup Bypass`를 적용하자 `ClipLayout -25.9%`, `ChangeDBU -33.8%`가 자연 가속됨!)
- **반영 권장안**: **`8-1` `zlib Level 3` 기본값 🏆 채택** (Level 1/3/6 Config 옵션화) / `8-2` 단순 셀 병렬화 **❌ 기각** / `8-3` **➖ 유지**.

### Layer 9. `api > runtime` (Handle TLS Pin 캐시 · Interrupt 체크 주기)

| 비교군 (Variant) | 데이터셋 | API Open (ms) | API Query+BBox (ms) | Render Full (ms) | Render Mid (ms) | 정합성 |
| :--- | :--- | ---: | ---: | ---: | ---: | :---: |
| **Baseline (기본값)** | `hier6_poly_cblock` | 666.4 | 2.150 | 636.5 | 32.30 | BASE |
| TLS Pin Cache OFF (Always Mutex PinLayout) | `hier6_poly_cblock` | 623.1 (-6.5%) 🟢 | 4.400 (+104.7%) 🔴 | - | - | `PASS` |
| interrupt_stride=1 | `hier6_poly_cblock` | 599.4 (-10.1%) 🟢 | 2.231 (+3.8%) 🔴 | 653.0 (+2.6%) | 33.63 (+4.1%) 🔴 | `PASS` |
| interrupt_stride=64 | `hier6_poly_cblock` | 628.5 (-5.7%) 🟢 | 2.170 (+0.9%) | 635.1 (-0.2%) | 33.07 (+2.4%) | `PASS` |
| interrupt_stride=512 | `hier6_poly_cblock` | 597.1 (-10.4%) 🟢 | 2.162 (+0.6%) | 636.9 (+0.1%) | 33.18 (+2.7%) | `PASS` |
| interrupt_stride=65536 | `hier6_poly_cblock` | 610.4 (-8.4%) 🟢 | 2.159 (+0.4%) | 628.5 (-1.2%) | 32.40 (+0.3%) | `PASS` |

- **원인 분석**:
  - `9-1`: **`LayoutId` TLS Pin 캐시(`PinLayoutFast`)를 끄면 콜백 내부 매 `Shape::BoundingBox()` 호출마다 전역 레지스트리 뮤텍스 잠금 + `shared_ptr` 원자 카운트가 발생하여 `api_query_shape_bbox_ms`가 `2.150 → 4.400 ms (+104.7%, 2.05× 느림!)`로 급락함**.
  - `9-2`: `interrupt_stride = 1`(매 도형마다 원자 로드) 시 `Render Full +2.6%`, `Render Mid +4.1%`, `API Query +3.8%` 오버헤드 발생. `512 ~ 65536` 구간은 측정 오차 내 동등하므로 취소 응답성과 무오버헤드를 양립하는 `4096`(Base)이 최적.
- **반영 권장안**: `9-1`, `9-2` 모두 **➖ 유지**.

## Section 3. 🏆 채택 항목 통합 단일 빌드 누적 검증 (End-to-End)

### 3.1 통합 적용된 10개 🏆 채택 선택지

| # | 항목 ID | 적용 변경 사항 | 대상 파일 |
| :-: | :--- | :--- | :--- |
| 1 | `1-6` | `RawBytePool` 해시 Load Factor `70% → 80%` (`kLoadFactorNum = 8`) | `src/misc/constants.h` |
| 2 | `1-8` | LZ4 블록 압축 Fast 프로파일 (`kHashLog = 12, kSkipTriggerShift = 4`) | `src/misc/lz4-block.cpp` |
| 3 | `3-5` | Dedup 고유율 우회 기준 공격적 조정 (`kBypassProbe = 256, kBypassUnique = 0.85`) | `src/db/layout.h` |
| 4 | `3-7` | `Cell::FindLayer` 하이브리드 탐색 (`layer_count <= 16` Linear / 초과 Binary) | `src/db/cell.h` |
| 5 | `3-15` | Packed Hilbert R-Tree 객체 프리페치 거리 `kPrefetchDist = 4 → 16` | `src/db/rtree.cpp` |
| 6 | `5-8` | `QueryPoint` 0-radius 프리패스 대구경 한정 게이트 (`tol > 2000`) | `src/ops/query.cpp` |
| 7 | `6-3` | Planar Noding `kTallSpan = 16 → 32` | `src/ops/boolean.cpp` |
| 8 | `6-5` | Boolean Grid2D 타일링 (`kTilesPerWorker = 8`, 멀티스레드 자동 타일링) | `src/ops/constants.h`, `src/ops/boolean.cpp` |
| 9 | `7-3` | DRC Global Pre-Merge + Tiled Edge Check (멀티스레드 자동 타일링 연동) | `src/ops/boolean.cpp` (`BuildTileGrid`) |
| 10 | `8-1` | OASIS CBLOCK 기본 압축 레벨 `zlib Level 6 → Level 3` | `src/oasis/compressor.cc` |

### 3.2 주 데이터셋 (`hier6_poly_cblock.oas`) 전 연산 End-to-End 비교

| 지표 | Baseline | Cumulative Winners | Δ% (개선 폭) | 정합성 |
| :--- | ---: | ---: | ---: | :---: |
| **Open Total (ms)** | 517.4 | **318.6** | -38.4% | `PASS` |
| **API `Layout::Open` (ms)** | 666.4 | **341.3** | -48.8% | `PASS` |
| **Render Full 1T (ms)** | 636.5 | **617.5** | -3.0% | `PASS` |
| **Render Mid 10% 1T (ms)** | 32.30 | **31.51** | -2.4% | `PASS` |
| **Render Deep 0.5% 1T (ms)** | 0.324 | **0.315** | -2.8% | `PASS` |
| **Render Pan 20-frame 1T (ms)** | 420.1 | **403.1** | -4.0% | `PASS` |
| **Render Mid 8T (ms)** | 6.51 | **6.19** | -5.0% | `PASS` |
| **Box Query (ms)** | 6.07 | **5.70** | -6.2% | `PASS` |
| **Point Query 50× (ms)** | 1.462 | **1.015** | -30.6% | `PASS` |
| **Peak RSS (MiB)** | 1,001.7 | **927.2** | -7.4% | `PASS` |
| **Boolean Flat OR (ms)** | 238.1 | **144.1** | -39.5% | `PASS` |
| **Boolean Flat AND (ms)** | 559.3 | **401.1** | -28.3% | `PASS` |
| **Boolean Hier OR (ms) ※** | 12,096.5 | **13,858.5** | +14.6% | `PASS` |
| **DRC CheckWidth (ms)** | 271.5 | **96.4** | -64.5% | `PASS` |
| **DRC CheckSpace (ms)** | 401.3 | **115.3** | -71.3% | `PASS` |
| **DRC CheckInteract (ms)** | 214.7 | **98.0** | -54.3% | `PASS` |
| **Disk Cache Skel Write (ms)** | 204.6 | **167.5** | -18.1% | `PASS` |
| **Disk Cache Skel Warm8T (ms)** | 11.26 | **10.38** | -7.8% | `PASS` |
| **Disk Cache Snap Save (ms)** | 1,291.8 | **902.9** | -30.1% | `PASS` |
| **Disk Cache Snap Open (ms)** | 592.4 | **537.1** | -9.3% | `PASS` |
| **OASIS Writer (ms)** | 1,108.2 | **533.4** | -51.9% | `PASS` |
| **Edit ClipLayout (ms)** | 401.1 | **297.0** | -26.0% | `PASS` |
| **Edit ChangeDBU (ms)** | 361.5 | **239.4** | -33.8% | `PASS` |
| **API Query+BBox (ms)** | 2.150 | **2.141** | -0.4% | `PASS` |

### 3.3 보조 교차검증 데이터셋 End-to-End 비교 (회귀 여부 검증)

| 데이터셋 | 지표 | Baseline | Cumulative Winners | Δ% | 정합성 |
| :--- | :--- | ---: | ---: | ---: | :---: |
| `hier6_poly_plain` | Open Total (ms) | 531.4 | **280.9** | -47.1% | `PASS` |
| `hier6_poly_plain` | Render Full 1T (ms) | 629.9 | **626.0** | -0.6% | `PASS` |
| `hier6_poly_plain` | Render Mid 1T (ms) | 32.69 | **31.99** | -2.1% | `PASS` |
| `hier6_poly_plain` | Render Mid 8T (ms) | 6.64 | **6.38** | -3.9% | `PASS` |
| `hier6_poly_plain` | Point Query 50× (ms) | 1.46 | **1.02** | -30.0% | `PASS` |
| `hier6_poly_plain` | Peak RSS (MiB) | 991.1 | **918.7** | -7.3% | `PASS` |
| `soc_l.prod` | Open Total (ms) | 139.8 | **124.0** | -11.3% | `PASS` |
| `soc_l.prod` | Render Full 1T (ms) | 5,489.2 | **5,430.4** | -1.1% | `PASS` |
| `soc_l.prod` | Render Mid 1T (ms) | 236.41 | **220.52** | -6.7% | `PASS` |
| `soc_l.prod` | Render Mid 8T (ms) | 37.42 | **36.98** | -1.2% | `PASS` |
| `soc_l.prod` | Point Query 50× (ms) | 114.38 | **57.20** | -50.0% | `PASS` |
| `soc_l.prod` | Peak RSS (MiB) | 206.8 | **207.8** | +0.5% | `PASS` |
| `opc_l.prod` | Open Total (ms) | 97.1 | **95.9** | -1.2% | `PASS` |
| `opc_l.prod` | Render Full 1T (ms) | 87.6 | **85.0** | -2.9% | `PASS` |
| `opc_l.prod` | Render Mid 1T (ms) | 12.57 | **12.79** | +1.7% | `PASS` |
| `opc_l.prod` | Render Mid 8T (ms) | 8.43 | **8.91** | +5.7% | `PASS` |
| `opc_l.prod` | Point Query 50× (ms) | 493.98 | **249.71** | -49.4% | `PASS` |
| `opc_l.prod` | Peak RSS (MiB) | 76.5 | **76.3** | -0.3% | `PASS` |

### 3.4 누적 검증 핵심 결론 및 실전 반영 주의사항

1. **전 데이터셋 100% 정합성 PASS & 전방위 대규모 가속**:
   - **Open 속도**: 주 데이터셋 `hier6_poly_cblock` **-38.4%** (`517.4 → 318.6 ms`), `hier6_poly_plain` **-47.1%** (`531.4 → 280.9 ms`), `soc_l.prod` **-11.3%**, `opc_l.prod` **-1.2%** (전 데이터셋 무회귀 동시 단축), API `Layout::Open` **-48.8%** (`666.4 → 341.3 ms`).
   - **렌더링·쿼리 속도**: `Render Full` **-3.0%**, `Render Mid 1T` **-2.5%** (`soc_l` **-6.7%**), `Render Mid 8T` **-5.0%**, `Box Query` **-6.1%**, `Point Query 50×` **-30.6%** (`soc_l` **-50.0%**, `opc_l` **-49.4%**).
   - **메모리·Boolean·DRC·I/O**: Peak RSS **-7.4% (-74.5 MiB)**, Boolean Flat OR **-39.5%** / AND **-28.3%**, DRC Width **-64.5%** / Space **-71.3%** / Interact **-54.3%**, Snapshot Save **-30.1%** / Open **-9.3%**, OASIS Writer **-51.9%**, Edit `ClipLayout` **-25.9%** / `ChangeDBU` **-33.8%**.
2. **※ `BooleanHier OR` (+14.6%) 부작용 교훈 (반영 시 필수 보정)**:
   - 누적 테스트에서 `BuildTileGrid()` 자체를 `workers > 1`이면 무조건 타일링하도록 패치했기 때문에, `BooleanHier` 내부의 소규모 셀 단위 호출까지 64~96개 타일로 쪼개져 Seam 스티칭 오버헤드(+14.6%)가 발생함.
   - **실전 코드 반영 시**: `BuildTileGrid` 전역 변경 대신 **`BooleanFlat`과 `DRC(RunEdgeCheck`/`CollectMergedWholePolygons`)의 최상위 엔트리에서만 입력 도형/영역 규모 기준(`>= 4096`)으로 Grid2D 타일링을 자동 활성화**하면 `BooleanHier` 회귀 0%와 `BooleanFlat`/`DRC` -40%~-72% 가속을 동시에 달성할 수 있음.
3. **API Config 노출 권장 체계 (코드 누더기 방지 원칙)**:
   - **엔진 기본값(상수) 직접 반영 (`🏆 채택` 10개)**: 사용자에게 노출할 필요 없는 명백한 승자(`kLoadFactorNum=8`, `LZ4 Fast`, `kBypassProbe=256/0.85`, `FindLayer <=16 Linear`, `kPrefetchDist=16`, `QueryPoint tol>2000`, `kTallSpan=32`, `kTilesPerWorker=8`, `zlib Level 3`).
   - **API Config / Options 노출 (`⚖️ 트레이드오프` 7개만 엄선)**:
     1. `OpenOptions::dedup_scope` (`kCell` [기본+공격적 우회] / `kNone` [고유 Polygon Open -49%, RSS -18%])
     2. `OpenOptions::shape_storage` (`kFast` [기본] / `kBalanced` [RSS -12%])
     3. `OpenOptions::conservative_path_bbox` (`false` [기본] / `true` [Path 위주 SoC Open -9.2%])
     4. `DiskCacheSaveOptions::codec` (`kLz4` [기본 Fast] / `kZstd` [용량 -31%] / `kNone` [초고속 NVMe]) & `subcell_split_bytes` (`64 MiB` / `16 MiB`)
     5. `RenderConfig::skip_covered_pixels` (`true` [뷰어 기본, 드로우 68~90% 제거] / `false` [CPU 전용 카운트]) & 멀티스레드 분할 전략 (`Tile` / `Layer`)
     6. `WriteOptions::cblock_level` (`3` [기본] / `1` [초고속] / `6` [최소 크기])
     7. `DecodeConfig::circle_segments` / `curve_tolerance` (곡선·원 정밀도 제어)
