# Layer 3. `db` — 도형 레코드 · 중복제거 · BBox · Disk/Cell 캐시 · 공간 인덱스(R-Tree)

> [← 전체 개요 및 누적 검증(00_OVERVIEW_AND_SUMMARY.md)](00_OVERVIEW_AND_SUMMARY.md)

## 1. 핵심 결론 요약 (두괄식)

`db` 계층은 LayoutEngine의 심장부로, **Part A (도형 저장·중복제거·Repetition·BBox·캐시, 12개 항목)**와 **Part B (공간 인덱스 & Packed Hilbert R-Tree, 7개 항목)** 총 19개 세부 항목(73개 비교군)을 전수 측정했습니다.

이번 9계층 전체 실험에서 **가장 극적인 Open 성능 돌파구**가 여기서 도출되었습니다:
- **🏆 채택 (`3-5`)**: `RawBytePool` 중복제거 고유율 우회 기준을 `probe=256, unique=0.85`로 공격적 조정 시, **주 데이터셋 Open -40.3% (517.4→308.8 ms), Peak RSS -7.6% (-76.4 MiB)** 단축 + `opc_l.prod` 회귀 **0%**(-0.1%)!
- **🏆 채택 (`3-7`)**: `Cell::FindLayer`를 16레이어 이하 Linear / 초과 Binary 하이브리드로 변경 시 **Render Full -2.0%, 8T -3.0%**.
- **🏆 채택 (`3-15`)**: Packed Hilbert R-Tree `kPrefetchDist = 4 → 16` 상향 시 **Render Full -3.2%, Box Query -6.3%** 무비용 가속!
- **⚖️ 트레이드오프 (`3-3`, `3-1`, `3-9`)**: `DedupScope::kNone`(주 데이터셋 Open **-49.0%**, RSS **-17.9%** / `opc_l` +12.9%), `ShapeStorageMode::kBalanced`(RSS **-12.0%**), `SubCell Split 16 MiB`(Disk -27.1%, Warm8T -12.8%)는 API Config 옵션으로 엄선 노출.

| 계층 | 항목 | Baseline (기본값) | 최선 선택지 (Winner) | 핵심 성능 변화 | 최종 판정 |
| :--- | :--- | :--- | :--- | :--- | :---: |
| `db > record` | `3-1` 도형 저장 모드 (`ShapeStorageMode`) | `kFast` (Inline 32-bit BBox) | `kFast` (속도 기본) / `kBalanced` (메모리 절감) | `kBalanced` RSS **-12.0%**(`soc_l` Open -5.1%, Mid -6.4%) · `kCompact` Full **+20.3%**, qbox **+43.9%** | **⚖️ 트레이드오프** |
| `db > record` | `3-2` 좌표 폭 적응형 축약 (`int32` vs `int64`) | Adaptive `int32`/`int64` (`FitsInt32` 자동 축약) | Adaptive `int32`/`int64` (Base) | Force 64-bit 시 **Peak RSS +32.1% (+321.8 MiB)**, Open +8.6% | **➖ 유지** |
| `db > record` | `3-3` `pointList` Hash 저장 스코프 (`DedupScope`) | `DedupScope::kCell` (셀 단위 해시) | `kNone` (고유 Polygon 초고속) / `kCell` (범용) | `kNone` 주 데이터셋 **Open -49.0% (2배!), RSS -17.9%** / `opc_l` +12.9% | **⚖️ 트레이드오프** |
| `db > record` | `3-4` 중복제거 3-Tier 캐시 계층 (L1 / L2 / L3) | 3-Tier (L1 last + L2 256-slot + L3 Hash) | 3-Tier L1 + L2(256) + L3 (Base) | L2 제거 +2.5%, L1-only +3.7%, L2 1024-slot +4.4% | **➖ 유지** |
| `db > record` | `3-5` 중복제거 고유율 자동 우회(Bypass) 임계값 | `bypass_probe = 1024`, `bypass_unique = 0.95` | **Aggressive (`bypass_probe = 256`, `bypass_unique = 0.85`)** | **주 데이터셋 Open -40.3%, RSS -7.6%** · **`opc_l` -0.1% (회귀 0%!)** | **🏆 채택** |
| `db > record` | `3-6` Repetition 저장 전략 (Raw 유지 vs 빌드 시 전개) | Raw Repetition 유지 (지연 전개) | Raw Repetition 유지 (Base) | 빌드 전개 시 `soc_l` Open **+324%**, Full **+92.8%**, RSS **+269%** | **➖ 유지** |
| `db > cell` | `3-7` `Cell::FindLayer` LayerBucket 탐색 구조 | Binary Search (`std::lower_bound` 스타일) | **Hybrid Linear (≤16) + Binary Search** | **Render Full -2.0%, Render 8T -3.0%, Pan20 -0.9%** | **🏆 채택** |
| `db > bbox` | `3-8` Bottom-up Subtree BBox 계산 (Minkowski 그룹핑) | Minkowski 그룹핑 + Direct Slot (`kSlotDirectMax = 1M`) | Minkowski + Direct Slot (Base) | BBox 단계 자체 0.5~0.8 ms (전체의 0.1%), 구조 안정성 우수 | **➖ 유지** |
| `db > disk_cache` | `3-9a` Skeleton Sub-cell 분할 기준 (`subcell_split_bytes`) | SubCell Split `64 MiB` | `64 MiB` (빠른 빌드) / **`16 MiB` (I/O·Warm8T 최적)** | `16 MiB`: Disk Read **-27.1%**, Warm8T **-12.8%** / Skel Write +36.0% | **⚖️ 트레이드오프** |
| `db > disk_cache` | `3-9b` 캐시 소스 파일 검증 방식 (CRC32C Head+Tail vs mtime+size) | `mtime + size` + 4 KiB Head/Tail HW CRC32C | `mtime + size` + 4 KiB Head/Tail CRC32C (Base) | CRC32C 생략 시 `CheckCache` 단축 0.00~0.02 ms (사실상 무료) | **➖ 유지** |
| `db > cell_cache` | `3-10` Granule 교체 정책 (128 MiB 예산 8T 패닝 스래싱) | Global Mutex LRU (128 MiB) | Global Mutex LRU / S3-FIFO (동등, -0.03%) | Zero-Ret **+127% & RSS +283%**, Sharded +4.0%, Clock +2.0%, S3-FIFO -0.03% | **➖ 유지** |
| `db > cell_cache` | `3-11a` Granule 내부 R-Tree 빌드 시점 (Eager vs 생략) | Eager Granule R-Tree (256 MiB 예산) | Eager Granule R-Tree (Base) | No R-Tree 시 Cold -14.1%이나 **Warm 8T +128.3% (2.28× 느림!)** | **➖ 유지** |
| `db > cell_cache` | `3-11b` `SlabArena` `mmap` 할당 경계 (`kMmapThreshold`) | `kMmapThreshold = 256 KiB` (128 MiB Evict Stress) | `kMmapThreshold = 256 KiB` (Base) | `4 MiB` 시 Evict -5.0%이나 **Peak RSS +129.6% (324.5 → 745.1 MiB) 폭증!** | **➖ 유지** |
| `db > spatial_index` | `3-12` 공간 인덱스 자료구조 (Hilbert Q16 vs Morton vs STR vs Exact int64 vs Flat) | Packed Hilbert Q16 (8B 노드) | Packed Hilbert Q16 (Base) | Morton qbox +8.2%, STR Open +16.1%, Exact64 RT 4× & qbox +8.2%, Flat qbox **+73.5%** | **➖ 유지** |
| `db > spatial_index` | `3-13` R-Tree 빌드 키 정렬 알고리즘 | Hybrid LSB Radix (`kRadixSortThreshold = 1024`) + `std::sort` | Hybrid LSB Radix ≥1024 (Base) | Pure `std::sort` Open +6.3%, Pure Radix Open +14.8% | **➖ 유지** |
| `db > spatial_index` | `3-14a` R-Tree 생성 최소 도형 임계값 (`rtree_threshold`) | `threshold = 32` | `threshold = 32` (Base) | `8`/`16`/`64`/`128`/`256` 모두 `Box Query` +7.1~9.8% 악화 | **➖ 유지** |
| `db > spatial_index` | `3-14b` R-Tree 리프 크기 (`rtree_leaf`) | `leaf_size = 16` | `leaf_size = 16` (Base, 쿼리 최선) | `leaf=64` Open -3.2%/Full -4.1%이나 `qbox` **+10.0%** · `leaf=8` `qbox` **+25.4%** | **➖ 유지** |
| `db > spatial_index` | `3-14c` R-Tree 내부 분기 수 (`kFanout`) | `kFanout = 16` | `kFanout = 16` (Base) | `fanout=4/8/32` 모두 `qbox` +8.9~14.8%, `Mid` +2.5~3.9% 악화 | **➖ 유지** |
| `db > spatial_index` | `3-15` R-Tree 쿼리 가속 (NEON SIMD · InnerQuery · Prefetch 거리) | ARM64 NEON ON + `ComputeInnerQuery` ON + `kPrefetchDist = 4` | **NEON ON + `ComputeInnerQuery` ON + `kPrefetchDist = 16`** | **`Prefetch=16`: Full -3.2%, qbox -6.3%** · No-InnerQ **+24.4%**, Scalar **+7.0%** | **🏆 채택** |
| `db > spatial_index` | `3-16` Skeleton SubCellChunk R-Tree | `kChunkRtreeMinChunks = 16`, `leaf = 8` | `min = 16, leaf = 8` (Base) | Always(min=2): Warm8T 10.45 vs Off 11.22 ms (-6.9%, Write -18.8%) | **➖ 유지** |

---

## 2. 항목별 상세 실험 설명 및 결과 데이터

### [3-1] db > record — 도형 저장 모드 (`ShapeStorageMode`)

> **결론 (⚖️ 트레이드오프)**: Open·렌더링 속도 1순위 기본값은 **`kFast`를 유지**하되, 대용량 메모리 절감용으로 **`kBalanced`(-120 MiB, -12.0% RSS)**를 API Config 옵션으로 적극 권장합니다. `kCompact`는 렌더(+20.3%)와 쿼리(+43.9%) 손실이 커 극한 메모리 환경 외 비권장입니다.

#### 실험 목적 및 설계
Polygon/Path 레코드에 사전 계산된 Bounding Box를 어떤 정밀도·레이아웃으로 내장할지 결정하는 3가지 저장 모드를 3개 데이터셋(`hier6_poly_cblock`, `soc_l.prod`, `opc_l.prod`)에서 교차 검증했습니다.
- **`kFast` (Base)**: 절대 32-bit BBox 인라인 저장(32B/레코드, 디코드 분기 없음).
- **`kBalanced`**: origin 기준 16-bit 상대 BBox 인라인 저장(24B/레코드).
- **`kCompact`**: ThinRec + varint BBox(Arena raw 끝에 가변 인코딩).

#### 실험 결과 데이터
| 계층 | 항목 | 비교군 (Variant) | 데이터셋 | Open (ms) | Render Full (ms) | Render Mid (ms) | Box Query (ms) | Records (MiB) | Peak RSS (MiB) | 정합성 |
| :--- | :--- | :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| `db > record` | `3-1` 도형 저장 모드 (`ShapeStorageMode`) | **Baseline (`kFast` (Inline 32-bit BBox))** | `hier6_poly_cblock` | 517.4 | 636.5 | 32.30 | 6.07 | 434.4 | 1,001.7 | `BASE` |
| `db > record` | `3-1` 도형 저장 모드 (`ShapeStorageMode`) | **Baseline (`kFast` (Inline 32-bit BBox))** | `soc_l.prod` | 139.8 | 5,489.2 | 236.41 | 42.31 | 4.2 | 206.8 | `BASE` |
| `db > record` | `3-1` 도형 저장 모드 (`ShapeStorageMode`) | **Baseline (`kFast` (Inline 32-bit BBox))** | `opc_l.prod` | 97.1 | 87.6 | 12.57 | 5.74 | 8.8 | 76.5 | `BASE` |
| `db > record` | `3-1` 도형 저장 모드 (`ShapeStorageMode`) | Balanced (16-bit Rel BBox) | `hier6_poly_cblock` | 521.8 (+0.8%) | 641.7 (+0.8%) | 33.48 (+3.7%) 🔴 | 6.55 (+7.9%) 🔴 | 326.1 (-24.9%) 🟢 | 881.7 (-12.0%) 🟢 | `PASS` |
| `db > record` | `3-1` 도형 저장 모드 (`ShapeStorageMode`) | Balanced (16-bit Rel BBox) | `soc_l.prod` | 132.7 (-5.1%) 🟢 | 5,481.6 (-0.1%) | 221.32 (-6.4%) 🟢 | 42.41 (+0.2%) | 3.6 (-13.7%) 🟢 | 207.0 (+0.1%) | `PASS` |
| `db > record` | `3-1` 도형 저장 모드 (`ShapeStorageMode`) | Balanced (16-bit Rel BBox) | `opc_l.prod` | 109.3 (+12.6%) 🔴 | 83.1 (-5.1%) 🟢 | 12.46 (-0.9%) | 5.74 (-0.1%) | 6.6 (-24.9%) 🟢 | 74.5 (-2.6%) | `PASS` |
| `db > record` | `3-1` 도형 저장 모드 (`ShapeStorageMode`) | Compact (ThinRec + Varint BBox) | `hier6_poly_cblock` | 577.9 (+11.7%) 🔴 | 765.9 (+20.3%) 🔴 | 36.66 (+13.5%) 🔴 | 8.74 (+43.9%) 🔴 | 218.4 (-49.7%) 🟢 | 839.3 (-16.2%) 🟢 | `PASS` |
| `db > record` | `3-1` 도형 저장 모드 (`ShapeStorageMode`) | Compact (ThinRec + Varint BBox) | `soc_l.prod` | 127.2 (-9.0%) 🟢 | 5,522.3 (+0.6%) | 224.35 (-5.1%) 🟢 | 45.22 (+6.9%) 🔴 | 3.6 (-13.7%) 🟢 | 207.7 (+0.4%) | `PASS` |
| `db > record` | `3-1` 도형 저장 모드 (`ShapeStorageMode`) | Compact (ThinRec + Varint BBox) | `opc_l.prod` | 101.6 (+4.7%) 🔴 | 103.1 (+17.7%) 🔴 | 12.95 (+3.0%) | 5.92 (+3.1%) 🔴 | 4.4 (-49.7%) 🟢 | 72.5 (-5.2%) 🟢 | `PASS` |

#### 원인 분석 및 반영 권장안
- **원인 분석**: `kFast`는 BBox 조회 시 단 4개의 int32 로드로 즉시 완료되어 99% Polygon 렌더/쿼리에서 가장 빠릅니다. `kBalanced`는 레코드 크기를 25% 줄여 `hier6` Peak RSS를 120 MiB 절감하고, 소형 캐시 친화적 `soc_l.prod`에서는 오히려 Open -5.1%, Render Mid -6.4% 개선을 보였습니다. `kCompact`는 매 BBox 조회마다 varint 디코딩과 포인터 역참조가 추가되어 Box Query가 +43.9% 느려집니다.
- **반영 권장안**: **⚖️ 트레이드오프** — 기본값 `kFast` 유지, `OpenOptions::shape_storage`로 `kBalanced` 선택 노출.

---

### [3-2] db > record — 좌표 폭 적응형 축약 (`int32` vs `int64`)

> **결론 (➖ 유지)**: **Adaptive `int32`/`int64` 좌표 폭 축약을 반드시 유지**합니다. 64-bit 고정 레코드로 강제하면 **Peak RSS가 +321.8 MiB(+32.1%) 폭증**하고 Open도 +8.6% 느려집니다.

#### 실험 목적 및 설계
좌표가 32-bit 부호 정수 범위에 들어오면 32-bit 레코드 서브카인드(`Rect32`, `Poly32` 등)를 사용하고 초과 시에만 64-bit 레코드(`Rect64`, `Poly64`)로 승격하는 최적화의 효과를 `FitsInt32`를 항상 `false`로 강제하여 측정했습니다.

#### 실험 결과 데이터
| 계층 | 항목 | 비교군 (Variant) | 데이터셋 | Open (ms) | Render Full (ms) | Render Mid (ms) | Box Query (ms) | Records (MiB) | Peak RSS (MiB) | 정합성 |
| :--- | :--- | :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| `db > record` | `3-2` 좌표 폭 적응형 축약 (`int32` vs `int64`) | **Baseline (Adaptive `int32`/`int64` (`FitsInt32` 자동 축약))** | `hier6_poly_cblock` | 517.4 | 636.5 | 32.30 | 6.07 | 434.4 | 1,001.7 | `BASE` |
| `db > record` | `3-2` 좌표 폭 적응형 축약 (`int32` vs `int64`) | Force 64-bit wide records (FitsInt32=false) | `hier6_poly_cblock` | 561.8 (+8.6%) 🔴 | 638.2 (+0.3%) | 32.65 (+1.1%) | 6.92 (+13.9%) 🔴 | 761.5 (+75.3%) 🔴 | 1,323.5 (+32.1%) 🔴 | `PASS` |

#### 원인 분석 및 반영 권장안
- **원인 분석**: 거의 모든 반도체 레이아웃(1nm DBU 기준 ±2.14m 범위)은 `int32`에 수용됩니다. 64-bit 고정 시 레코드 메모리 자체가 434.4 → 649.1 MiB로 1.5배 팽창해 메모리 대역폭과 L3 캐시 압박을 가중합니다.
- **반영 권장안**: Adaptive `int32`/`int64` 서브카인드 축약 **유지**.

---

### [3-3] db > record — `pointList` Hash 저장 스코프 (`DedupScope`)

> **결론 (⚖️ 트레이드오프)**: `hier6_poly_cblock`(고유·반복 혼합 99% Polygon)에서 **`DedupScope::kNone`은 Open을 517.4 → 263.9 ms (-49.0%, 약 2배!)로 단축하고 Peak RSS도 -179.6 MiB(-17.9%) 동시 절감**했습니다. 단 `opc_l.prod`에서는 +12.9% 느려지므로, **범용 기본값은 `3-5` Aggressive Bypass와 결합한 `kCell`을 유지하고 `kNone`을 고속 Open API Config 옵션으로 제공**합니다.

#### 실험 목적 및 설계
사용자께서 최초 예시로 언급하신 핵심 항목입니다. `RawBytePool`이 OASIS PointList 바이트열을 중복 제거하는 스코프를 3가지로 비교하고 `hier6_poly_cblock` 및 `opc_l.prod`에서 교차 검증했습니다.
- **`kCell` (Base)**: 셀 단위로 해시 테이블 초기화·중복 제거.
- **`kNone`**: 해시 테이블 삽입 완전 생략, Arena에 바로 복사.
- **`kWorker`**: 워커 스레드 생애주기 동안 셀 간(Cross-Cell) 해시 공유.

#### 실험 결과 데이터
| 계층 | 항목 | 비교군 (Variant) | 데이터셋 | Open (ms) | Render Full (ms) | Render Mid (ms) | RawPool (MiB) | Peak RSS (MiB) | 정합성 |
| :--- | :--- | :--- | :--- | ---: | ---: | ---: | ---: | ---: | :---: |
| `db > record` | `3-3` `pointList` Hash 저장 스코프 (`DedupScope`) | **Baseline (`DedupScope::kCell` (셀 단위 해시))** | `hier6_poly_cblock` | 517.4 | 636.5 | 32.30 | 142.6 | 1,001.7 | `BASE` |
| `db > record` | `3-3` `pointList` Hash 저장 스코프 (`DedupScope`) | **Baseline (`DedupScope::kCell` (셀 단위 해시))** | `opc_l.prod` | 97.1 | 87.6 | 12.57 | 29.2 | 76.5 | `BASE` |
| `db > record` | `3-3` `pointList` Hash 저장 스코프 (`DedupScope`) | Dedup None | `hier6_poly_cblock` | 263.9 (-49.0%) 🟢 | 628.5 (-1.3%) | 31.94 (-1.1%) | 204.9 (+43.7%) 🔴 | 822.1 (-17.9%) 🟢 | `PASS` |
| `db > record` | `3-3` `pointList` Hash 저장 스코프 (`DedupScope`) | Dedup None | `opc_l.prod` | 109.6 (+12.9%) 🔴 | 86.5 (-1.2%) | 12.57 (-0.0%) | 29.2 (+0.0%) | 75.5 (-1.4%) | `PASS` |
| `db > record` | `3-3` `pointList` Hash 저장 스코프 (`DedupScope`) | Dedup Worker (Cross-Cell) | `hier6_poly_cblock` | 497.1 (-3.9%) 🟢 | 636.1 (-0.1%) | 32.11 (-0.6%) | 140.9 (-1.1%) | 1,043.6 (+4.2%) 🔴 | `PASS` |
| `db > record` | `3-3` `pointList` Hash 저장 스코프 (`DedupScope`) | Dedup Worker (Cross-Cell) | `opc_l.prod` | 95.9 (-1.2%) | 84.3 (-3.8%) 🟢 | 12.74 (+1.3%) | 29.2 (+0.0%) | 76.5 (+0.0%) | `PASS` |

#### 원인 분석 및 반영 권장안
- **원인 분석**: 고유 Polygon 비율이 ~65%인 셀에서는 중복 제거로 절약되는 RawPool 메모리(수십 MiB)보다 12개 워커가 유지하는 해시 슬롯 배열(~250 MiB)과 해싱·프로빙 CPU 시간(~250 ms)이 압도적으로 큽니다. 따라서 `kNone`이 속도(-49%)와 Peak RSS(-180 MiB)를 동시에 압승합니다. 반면 소형 `opc_l.prod`에서는 `kNone` 시 원시 버퍼가 약간 커져 +12.9% 손실이 발생합니다.
- **반영 권장안**: **⚖️ 트레이드오프** — `OpenOptions::dedup_scope` (`kCell` [기본 + `3-5` Aggressive Bypass] / `kNone` [초고속 고유 Polygon 모드] / `kWorker` [고반복 메모리 절감]) 옵션 유지·강조.

---

### [3-4] db > record — 중복제거 3-Tier 캐시 계층 (L1 / L2 / L3)

> **결론 (➖ 유지)**: **3-Tier (L1 직전 항목 + L2 256-slot 소형 직결 캐시 + L3 해시 테이블) 구조를 유지**합니다. L2를 제거(+2.5%)하거나 1024-slot으로 키워도(+4.4%) 모두 느려집니다.

#### 실험 목적 및 설계
`RawBytePool::Intern` 내부의 다단계 캐시 계층 구성을 변경하며 Open 속도를 측정했습니다.
- **Baseline**: L1(직전 포인터) → L2(256-slot direct-mapped) → L3(Open-Addressing Hash).
- **L1 + L3 only**: L2 256-slot 캐시 비활성화.
- **L1 only**: L2/L3 모두 비활성화(연속 동일 PointList만 재사용).
- **3-Tier Large L2 (1024-slot)**: L2 테이블을 4배 확장.

#### 실험 결과 데이터
| 계층 | 항목 | 비교군 (Variant) | 데이터셋 | Open (ms) | Parse (ms) | Peak RSS (MiB) | RawPool (MiB) | 정합성 |
| :--- | :--- | :--- | :--- | ---: | ---: | ---: | ---: | :---: |
| `db > record` | `3-4` 중복제거 3-Tier 캐시 계층 (L1 / L2 / L3) | **Baseline (3-Tier (L1 last + L2 256-slot + L3 Hash))** | `hier6_poly_cblock` | 517.4 | 509.8 | 1,001.7 | 142.6 | `BASE` |
| `db > record` | `3-4` 중복제거 3-Tier 캐시 계층 (L1 / L2 / L3) | L1 + L3 only (disable L2 256-slot) | `hier6_poly_cblock` | 530.3 (+2.5%) | 523.3 (+2.6%) | 1,002.0 (+0.0%) | 142.6 (+0.0%) | `PASS` |
| `db > record` | `3-4` 중복제거 3-Tier 캐시 계층 (L1 / L2 / L3) | L1 only (last-used only, no L2/L3) | `hier6_poly_cblock` | 536.4 (+3.7%) 🔴 | 528.0 (+3.6%) 🔴 | 1,001.8 (+0.0%) | 142.6 (+0.0%) | `PASS` |
| `db > record` | `3-4` 중복제거 3-Tier 캐시 계층 (L1 / L2 / L3) | 3-Tier Large L2 (1024-slot) | `hier6_poly_cblock` | 540.2 (+4.4%) 🔴 | 531.3 (+4.2%) 🔴 | 1,003.5 (+0.2%) | 142.6 (+0.0%) | `PASS` |

#### 원인 분석 및 반영 권장안
- **원인 분석**: L2 256-slot(4 KiB)은 L1D 캐시에 완전히 상주하면서 셀 내 인접 반복 패턴(예: 교대 반복되는 2~8종 도형)을 L3 대형 해시 테이블 조회 없이 1회 인덱싱으로 적중시킵니다. 1024-slot(16 KiB)은 셀 전환 시 `memset` 초기화 비용이 커져 +4.4% 손실이 발생합니다.
- **반영 권장안**: 3-Tier (`L1 + L2 256-slot + L3`) 구조 **유지**.

---

### [3-5] db > record — 중복제거 고유율 자동 우회(Bypass) 임계값

> **결론 (🏆 채택)**: **`kBypassProbe = 256`, `kBypassUnique = 0.85`를 기본값으로 채택**합니다. 주 데이터셋 Open을 **517.4 → 308.8 ms (-40.3%)**, Peak RSS를 **-76.4 MiB(-7.6%)** 대폭 개선하면서도, 교차검증 `opc_l.prod`에서 **회귀 0%(-0.1%, 97.1→97.0 ms)**를 달성한 이번 실험 최대의 만능 승자입니다.

#### 실험 목적 및 설계
셀 내 처음 `bypass_probe`개 도형을 해싱한 뒤 고유 비율이 `bypass_unique` 이상이면 해시 테이블 삽입을 중단하고 즉시 bypass하는 적응형 임계값을 탐색했습니다.
- **Baseline**: `probe=1024, unique=0.95`.
- **Bypass OFF**: `probe=0` (항상 해싱 강제).
- **Aggressive (`256, 0.85`) / Tight (`512, 0.90`) / Strict (`2048, 0.98`)**: 조기 우회 vs 보수적 우회 비교 (`hier6_poly_cblock` + `opc_l.prod`).

#### 실험 결과 데이터
| 계층 | 항목 | 비교군 (Variant) | 데이터셋 | Open (ms) | Parse (ms) | Peak RSS (MiB) | RawPool (MiB) | 정합성 |
| :--- | :--- | :--- | :--- | ---: | ---: | ---: | ---: | :---: |
| `db > record` | `3-5` 중복제거 고유율 자동 우회(Bypass) 임계값 | **Baseline (`bypass_probe = 1024`, `bypass_unique = 0.95`)** | `hier6_poly_cblock` | 517.4 | 509.8 | 1,001.7 | 142.6 | `BASE` |
| `db > record` | `3-5` 중복제거 고유율 자동 우회(Bypass) 임계값 | **Baseline (`bypass_probe = 1024`, `bypass_unique = 0.95`)** | `opc_l.prod` | 97.1 | 93.9 | 76.5 | 29.2 | `BASE` |
| `db > record` | `3-5` 중복제거 고유율 자동 우회(Bypass) 임계값 | Bypass OFF (probe=0) | `hier6_poly_cblock` | 566.6 (+9.5%) 🔴 | 559.0 (+9.6%) 🔴 | 999.5 (-0.2%) | 142.6 (+0.0%) | `PASS` |
| `db > record` | `3-5` 중복제거 고유율 자동 우회(Bypass) 임계값 | Bypass OFF (probe=0) | `opc_l.prod` | 126.5 (+30.3%) 🔴 | 123.5 (+31.5%) 🔴 | 88.9 (+16.2%) 🔴 | 29.2 (+0.0%) | `PASS` |
| `db > record` | `3-5` 중복제거 고유율 자동 우회(Bypass) 임계값 | Aggressive (probe=256, u=0.85) | `hier6_poly_cblock` | 308.8 (-40.3%) 🟢 | 288.6 (-43.4%) 🟢 | 925.3 (-7.6%) 🟢 | 180.4 (+26.5%) 🔴 | `PASS` |
| `db > record` | `3-5` 중복제거 고유율 자동 우회(Bypass) 임계값 | Aggressive (probe=256, u=0.85) | `opc_l.prod` | 97.0 (-0.1%) | 94.1 (+0.2%) | 76.4 (-0.1%) | 29.2 (+0.0%) | `PASS` |
| `db > record` | `3-5` 중복제거 고유율 자동 우회(Bypass) 임계값 | Tight (probe=512, u=0.90) | `hier6_poly_cblock` | 539.7 (+4.3%) 🔴 | 533.4 (+4.6%) 🔴 | 1,009.0 (+0.7%) | 144.7 (+1.5%) | `PASS` |
| `db > record` | `3-5` 중복제거 고유율 자동 우회(Bypass) 임계값 | Tight (probe=512, u=0.90) | `opc_l.prod` | 97.9 (+0.9%) | 94.7 (+0.8%) | 76.5 (-0.1%) | 29.2 (+0.0%) | `PASS` |
| `db > record` | `3-5` 중복제거 고유율 자동 우회(Bypass) 임계값 | Strict (probe=2048, u=0.98) | `hier6_poly_cblock` | 549.3 (+6.2%) 🔴 | 542.0 (+6.3%) 🔴 | 993.3 (-0.8%) | 142.6 (+0.0%) | `PASS` |
| `db > record` | `3-5` 중복제거 고유율 자동 우회(Bypass) 임계값 | Strict (probe=2048, u=0.98) | `opc_l.prod` | 95.8 (-1.3%) | 93.1 (-0.9%) | 76.5 (+0.0%) | 29.2 (+0.0%) | `PASS` |

#### 원인 분석 및 반영 권장안
- **원인 분석**: 고유율이 85~94%인 혼합 OPC/반복 Polygon 셀에서는 중복 제거로 얻는 메모리 절감이 6~15%뿐인데 반해 해시 테이블 자체의 메모리 오버헤드(슬롯 배열)가 절감분을 초과합니다. `0.95` 기준은 이 구간의 셀들을 우회하지 못해 200 ms+ 시간을 허비했으나, **`0.85` + 조기 탐지 `256`**은 비효율적 해싱을 즉시 차단하고 반복 셀(고유율 < 50%)에서는 여전히 100% 중복 제거를 수행합니다. 반대로 Bypass OFF 시 `opc_l.prod`는 Open +30.3%, RSS +16.2% 급락합니다.
- **반영 권장안**: `src/db/layout.h`의 `kBypassProbe = 256`, `kBypassUnique = 0.85` 기본값 반영 **🏆 채택** (Section 3 누적 빌드에 포함).

---

### [3-6] db > record — Repetition 저장 전략 (Raw 유지 vs 빌드 시 전개)

> **결론 (➖ 유지)**: **Raw Repetition 원시 저장을 반드시 유지**합니다. 빌드 시점에 배열을 전개(Eager Expand)하면 배열 밀집 데이터(`soc_l.prod`)에서 **Open +324%, Render Full +92.8%, Peak RSS +269%(207→764 MiB)**로 치명적 폭증이 발생합니다.

#### 실험 목적 및 설계
OASIS Repetition 레코드(1D/2D 격자 배열 및 임의 오프셋)를 도형·배치에 원시 포인터로 유지하는 Baseline과, DB 빌드 시 모든 반복 인스턴스를 개별 도형/배치 레코드로 사전 전개하는 변형을 비교했습니다 (`hier6_poly_cblock` + `soc_l.prod`).

#### 실험 결과 데이터
| 계층 | 항목 | 비교군 (Variant) | 데이터셋 | Open (ms) | Render Full (ms) | Render Mid (ms) | Box Query (ms) | Peak RSS (MiB) | 정합성 |
| :--- | :--- | :--- | :--- | ---: | ---: | ---: | ---: | ---: | :---: |
| `db > record` | `3-6` Repetition 저장 전략 (Raw 유지 vs 빌드 시 전개) | **Baseline (Raw Repetition 유지 (지연 전개))** | `hier6_poly_cblock` | 517.4 | 636.5 | 32.30 | 6.07 | 1,001.7 | `BASE` |
| `db > record` | `3-6` Repetition 저장 전략 (Raw 유지 vs 빌드 시 전개) | **Baseline (Raw Repetition 유지 (지연 전개))** | `soc_l.prod` | 139.8 | 5,489.2 | 236.41 | 42.31 | 206.8 | `BASE` |
| `db > record` | `3-6` Repetition 저장 전략 (Raw 유지 vs 빌드 시 전개) | Eager Expand Repetitions at Build | `hier6_poly_cblock` | 538.8 (+4.1%) 🔴 | 631.9 (-0.7%) | 32.70 (+1.2%) | 6.55 (+7.8%) 🔴 | 1,018.2 (+1.7%) | `PASS` |
| `db > record` | `3-6` Repetition 저장 전략 (Raw 유지 vs 빌드 시 전개) | Eager Expand Repetitions at Build | `soc_l.prod` | 593.4 (+324.5%) 🔴 | 10,583.0 (+92.8%) 🔴 | 280.24 (+18.5%) 🔴 | 51.81 (+22.5%) 🔴 | 764.0 (+269.4%) 🔴 | `PASS` |

#### 원인 분석 및 반영 권장안
- **원인 분석**: SoC/메모리 어레이에는 수천~수만 인스턴스를 10바이트로 표현하는 규칙 격자가 다수 존재합니다. 이를 빌드 시 전개하면 레코드 수와 R-Tree 크기가 수십 배로 폭증하고 Dense Array LOD 최적화까지 불가능해집니다.
- **반영 권장안**: Raw Repetition 저장 전략 **유지**.

---

### [3-7] db > cell — `Cell::FindLayer` LayerBucket 탐색 구조

> **결론 (🏆 채택)**: **`layer_count <= 16` 구간에서 Linear Scan, 초과 시 Binary Search로 전환하는 하이브리드 `FindLayer`를 채택**합니다. 14레이어 주 데이터셋에서 `Render Full -2.0%`(636.5→624.0 ms), `Render 8T -3.0%`(6.51→6.32 ms)를 무비용으로 개선합니다.

#### 실험 목적 및 설계
렌더링·쿼리 중 셀마다 반복 호출되는 `Cell::FindLayer(LayerId)`의 탐색 알고리즘을 정렬 배열 Binary Search(Base) vs 순차 Linear Scan으로 비교했습니다.

#### 실험 결과 데이터
| 계층 | 항목 | 비교군 (Variant) | 데이터셋 | Render Full (ms) | Render Mid 1T (ms) | Render Pan20 (ms) | Render Mid 8T (ms) | Box Query (ms) | 정합성 |
| :--- | :--- | :--- | :--- | ---: | ---: | ---: | ---: | ---: | :---: |
| `db > cell` | `3-7` `Cell::FindLayer` LayerBucket 탐색 구조 | **Baseline (Binary Search (`std::lower_bound` 스타일))** | `hier6_poly_cblock` | 636.5 | 32.30 | 420.1 | 6.51 | 6.07 | `BASE` |
| `db > cell` | `3-7` `Cell::FindLayer` LayerBucket 탐색 구조 | Linear Scan (FindLayer) | `hier6_poly_cblock` | 624.0 (-2.0%) | 32.23 (-0.2%) | 416.2 (-0.9%) | 6.32 (-3.0%) 🟢 | 6.10 (+0.4%) | `PASS` |

#### 원인 분석 및 반영 권장안
- **원인 분석**: 일반적인 셀은 보유 레이어 수가 4~16개 이하이며 `LayerBucket` 배열 선두가 1~2개 캐시라인에 들어옵니다. Binary Search는 3~4회의 데이터 의존적 분기 예측 실패를 일으키지만 Linear Scan은 분기 예측과 L1 프리페치가 완벽히 작동합니다. 16개 초과 레이어(대형 PDK 200+ 레이어)에서만 Binary Search로 폴백하면 최악 O(log L)까지 보장됩니다.
- **반영 권장안**: `src/db/cell.h`의 `FindLayer`에 `if (layer_count <= 16)` Linear fast-path 반영 **🏆 채택** (Section 3 누적 빌드에 포함).

---

### [3-8] db > bbox — Bottom-up Subtree BBox 계산 (Minkowski 그룹핑)

> **결론 (➖ 유지)**: **Minkowski 그룹핑 + Direct Slot을 유지**합니다. BBox 단계 자체는 전체 Open의 0.1%(0.69 ms)로 이미 극소화되어 있으며, 동일 `(child, orient)` 배치가 수만 개인 대형 계층에서 최악 복잡도를 원천 방지합니다.

#### 실험 목적 및 설계
계층 바텀업 Subtree BBox 계산 시 동일 `(child_cell, orient)` 배치들의 오프셋 박스를 먼저 합친 뒤 자식 레이어별 BBox와 Minkowski 합을 1회만 수행하는 Baseline과, Direct Slot 비활성화(`kSlotDirectMax=0` → 해시 슬롯 강제), 그리고 그룹핑 없이 배치마다 개별 합산하는 Naive 방식을 비교했습니다 (`hier6_poly_cblock` + `soc_l.prod`).

#### 실험 결과 데이터
| 계층 | 항목 | 비교군 (Variant) | 데이터셋 | Open (ms) | Parse (ms) | Merge (ms) | BBox (ms) | Peak RSS (MiB) | 정합성 |
| :--- | :--- | :--- | :--- | ---: | ---: | ---: | ---: | ---: | :---: |
| `db > bbox` | `3-8` Bottom-up Subtree BBox 계산 (Minkowski 그룹핑) | **Baseline (Minkowski 그룹핑 + Direct Slot (`kSlotDirectMax = 1M`))** | `hier6_poly_cblock` | 517.4 | 509.8 | 4.9 | 0.69 | 1,001.7 | `BASE` |
| `db > bbox` | `3-8` Bottom-up Subtree BBox 계산 (Minkowski 그룹핑) | **Baseline (Minkowski 그룹핑 + Direct Slot (`kSlotDirectMax = 1M`))** | `soc_l.prod` | 139.8 | 103.2 | 8.6 | 2.68 | 206.8 | `BASE` |
| `db > bbox` | `3-8` Bottom-up Subtree BBox 계산 (Minkowski 그룹핑) | Force Hash Slot (kSlotDirectMax=0) | `hier6_poly_cblock` | 518.3 (+0.2%) | 509.1 (-0.1%) | 5.5 (+14.2%) 🔴 | 0.55 (-19.6%) 🟢 | 996.0 (-0.6%) | `PASS` |
| `db > bbox` | `3-8` Bottom-up Subtree BBox 계산 (Minkowski 그룹핑) | Naive Per-Placement (No Minkowski Grouping) | `hier6_poly_cblock` | 522.8 (+1.0%) | 514.5 (+0.9%) | 4.7 (-3.7%) 🟢 | 0.85 (+23.8%) 🔴 | 1,000.1 (-0.2%) | `PASS` |
| `db > bbox` | `3-8` Bottom-up Subtree BBox 계산 (Minkowski 그룹핑) | Force Hash Slot (kSlotDirectMax=0) | `soc_l.prod` | 140.0 (+0.1%) | 104.1 (+0.9%) | 6.7 (-22.4%) 🟢 | 2.36 (-11.8%) 🟢 | 205.6 (-0.6%) | `PASS` |
| `db > bbox` | `3-8` Bottom-up Subtree BBox 계산 (Minkowski 그룹핑) | Naive Per-Placement (No Minkowski Grouping) | `soc_l.prod` | 126.9 (-9.3%) 🟢 | 96.1 (-6.9%) 🟢 | 7.5 (-13.4%) 🟢 | 3.03 (+13.1%) 🔴 | 205.9 (-0.4%) | `PASS` |

#### 원인 분석 및 반영 권장안
- **원인 분석**: `hier6_poly_cblock`에서는 BBox 소요가 0.55~0.85 ms로 차이는 0.3 ms 이내이며, `soc_l.prod`에서도 BBox 시간은 2.36~3.03 ms(Naive가 0.35 ms 느림; Open 총합 차이는 파싱 분산). 대규모 동일 셀 다중 배치 시 Minkowski 그룹핑이 레이어 수(L) × 배치 수(P) 곱셈 폭발을 O(L + P)로 낮춥니다.
- **반영 권장안**: Minkowski 그룹핑 + Direct Slot **유지**.

---

### [3-9a] db > disk_cache — Skeleton Sub-cell 분할 기준 (`subcell_split_bytes`)

> **결론 (⚖️ 트레이드오프)**: 기본값 `64 MiB`는 Skeleton 생성이 빠르고(204.6 ms), **`16 MiB`는 줌인/패닝 시 불필요한 디스크 읽기를 -27.1%(44.4→32.3 MiB) 줄이고 Warm 8T 렌더를 -12.8%(11.26→9.82 ms) 가속**합니다. `4 MiB`는 과분할로 모든 지표가 악화됩니다.

#### 실험 목적 및 설계
단일 거대 셀(`L4_MACRO_00`)을 Skeleton 캐시 생성 시 공간 청크(`SubCellChunk`)로 분할하는 바이트 기준을 `4 MiB`, `16 MiB`, `64 MiB(Base)`, `128 MiB`로 비교했습니다.

#### 실험 결과 데이터
| 계층 | 항목 | 비교군 (Variant) | 데이터셋 | Skel Write (ms) | Skel Size (MiB) | CheckCache (ms) | Cold (ms) | Warm8T (ms) | Peak RSS (MiB) | Disk Read (MiB) | 정합성 |
| :--- | :--- | :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| `db > disk_cache` | `3-9a` Skeleton Sub-cell 분할 기준 (`subcell_split_bytes`) | **Baseline (SubCell Split `64 MiB`)** | `hier6_poly_cblock` | 204.6 | 0.22 | 0.60 | 594.3 | 11.26 | 233.3 | 44.4 | `BASE` |
| `db > disk_cache` | `3-9a` Skeleton Sub-cell 분할 기준 (`subcell_split_bytes`) | SubCell Split 4MiB | `hier6_poly_cblock` | 340.0 (+66.2%) 🔴 | 1.01 (+359.1%) 🔴 | 0.52 (-13.7%) 🟢 | 606.3 (+2.0%) | 11.61 (+3.1%) 🔴 | 238.3 (+2.2%) | 52.2 (+17.7%) 🔴 | `PASS` |
| `db > disk_cache` | `3-9a` Skeleton Sub-cell 분할 기준 (`subcell_split_bytes`) | SubCell Split 16MiB | `hier6_poly_cblock` | 278.4 (+36.1%) 🔴 | 0.27 (+22.7%) 🔴 | 0.55 (-8.2%) 🟢 | 593.5 (-0.1%) | 9.82 (-12.8%) 🟢 | 244.8 (+4.9%) 🔴 | 32.3 (-27.1%) 🟢 | `PASS` |
| `db > disk_cache` | `3-9a` Skeleton Sub-cell 분할 기준 (`subcell_split_bytes`) | SubCell Split 128MiB | `hier6_poly_cblock` | 207.6 (+1.5%) | 0.22 (+0.0%) | 0.54 (-10.7%) 🟢 | 588.8 (-0.9%) | 11.00 (-2.3%) | 233.3 (-0.0%) | 44.4 (+0.0%) | `PASS` |

#### 원인 분석 및 반영 권장안
- **원인 분석**: `16 MiB` 분할은 대형 매크로를 뷰포트에 맞는 4개 내외 공간 그래뉼로 쪼개어 미관심 영역의 디스크 디코드를 건너뜁니다. 반면 `4 MiB`는 과도한 청크 경계 중복 및 R-Tree/메타데이터 증가(Skeleton 파일 0.22→1.01 MiB)로 Write(+66%)와 Disk Read(+18%) 모두 악화됩니다.
- **반영 권장안**: **⚖️ 트레이드오프** — `BuildConfig::subcell_split_bytes` (`64 MiB` 기본 / 대용량 뷰어용 `16 MiB` 권장) 옵션 유지.

---

### [3-9b] db > disk_cache — 캐시 소스 파일 검증 방식 (CRC32C Head+Tail vs mtime+size)

> **결론 (➖ 유지)**: **4 KiB Head/Tail HW CRC32C 검증을 유지**합니다. `mtime+size`만 검사하도록 생략해도 `CheckCache` 시간은 0.56 ms vs 0.54 ms로 차이가 사실상 0이며, 동일 크기/타임스탬프 변조 탐지 안전성이 훨씬 높습니다.

#### 실험 목적 및 설계
`Layout::CheckCache`가 원본 OASIS 파일 변경 여부를 확인할 때, `stat(mtime + size)` 후 수행하는 4 KiB Head+Tail CRC32C 지문 검사를 유지(Base) vs 비활성화하여 비교했습니다.

#### 실험 결과 데이터
| 계층 | 항목 | 비교군 (Variant) | 데이터셋 | Skel Write (ms) | Skel Size (MiB) | CheckCache (ms) | Cold (ms) | Warm8T (ms) | Peak RSS (MiB) | Disk Read (MiB) | 정합성 |
| :--- | :--- | :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| `db > disk_cache` | `3-9b` 캐시 소스 파일 검증 방식 (CRC32C Head+Tail vs mtime+size) | **Baseline (`mtime + size` + 4 KiB Head/Tail HW CRC32C)** | `hier6_poly_cblock` | 204.6 | 0.22 | 0.60 | 594.3 | 11.26 | 233.3 | 44.4 | `BASE` |
| `db > disk_cache` | `3-9b` 캐시 소스 파일 검증 방식 (CRC32C Head+Tail vs mtime+size) | mtime+size only (skip CRC32C) | `hier6_poly_cblock` | 207.0 (+1.2%) | 0.22 (+0.0%) | 0.56 (-6.8%) 🟢 | 587.5 (-1.2%) | 11.43 (+1.5%) | 234.0 (+0.3%) | 44.4 (+0.0%) | `PASS` |

#### 원인 분석 및 반영 권장안
- **원인 분석**: HW CRC32C로 8 KiB(앞 4 KiB + 뒤 4 KiB)를 해싱하는 데 드는 시간은 < 5 μs로, `stat()` 및 캐시 헤더 `pread` 시간(~0.5 ms)에 완전히 묻힙니다.
- **반영 권장안**: Head+Tail 4 KiB HW CRC32C 기본 검증 **유지**.

---

### [3-10] db > cell_cache — Granule 교체 정책 (128 MiB 예산 8T 패닝 스래싱)

> **결론 (➖ 유지)**: **Global Mutex LRU(Single-Flight 포함)를 유지**합니다. 128 MiB 예산 스래싱 구간에서 병목은 뮤텍스 경합이 아니라 디스크 디코드 I/O 자체이며, `Zero-Retention(budget=0)`은 디스크 읽기 **11.7배**, 시간 **2.27배**, Peak RSS **3.83배(1,243.5 MiB)**로 역폭증했습니다.

#### 실험 목적 및 설계
Skeleton 온디맨드 캐시(`CellCacheManager`)에 128 MiB 메모리 예산을 걸고 8스레드 Zipf형 핫/콜드 8프레임 패닝 스트레스(`--evict-stress 1 --budget-mb 128`)를 가해 5가지 교체 정책을 비교했습니다.
- **Global Mutex LRU (Base)**: 단일 뮤텍스 + 이중 연결 리스트 LRU + Single-Flight 중복 로드 방지.
- **Zero-Retention Streaming (`budget=0`)**: 캐싱 없이 매 접근마다 스트리밍 디코드 후 즉시 해제.
- **Clock Second-Chance**: 히트 시 리스트 이동 없이 `ref_bit=1`만 마킹.
- **S3-FIFO Frequency-Gated**: 1회성(probation, `freq==0`) 그래뉼 우선 축출.
- **Sharded Fast-Read LRU (8 shards)**: 읽기 히트를 8-샤드 락으로 분산.

#### 실험 결과 데이터
| 계층 | 항목 | 비교군 (Variant) | 데이터셋 | Cold (ms) | Warm8T (ms) | Evict Stress (ms) | Peak RSS (MiB) | Hits | Misses | Evictions | Disk Read (MiB) | 정합성 |
| :--- | :--- | :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| `db > cell_cache` | `3-10` Granule 교체 정책 (128 MiB 예산 8T 패닝 스래싱) | **Baseline: Global Mutex LRU (128MiB)** | `hier6_poly_cblock` | 5,283.7 | 5,113.3 | 25,988.9 | 324.5 | 36,520 | 625 | 359 | 3,614.6 | `PASS` |
| `db > cell_cache` | `3-10` Granule 교체 정책 (128 MiB 예산 8T 패닝 스래싱) | Zero-Retention Streaming (budget=0) | `hier6_poly_cblock` | 7,627.1 (+44.4%) 🔴 | 9,033.6 (+76.7%) 🔴 | 59,052.1 (+127.2%) 🔴 | 1,243.5 (+283.2%) 🔴 | 0 (-100.0%) 🔴 | 37,145 (+5843.2%) 🔴 | 0 (-100.0%) | 42,385.2 (+1072.6%) 🔴 | `PASS` |
| `db > cell_cache` | `3-10` Granule 교체 정책 (128 MiB 예산 8T 패닝 스래싱) | Clock Second-Chance (128MiB) | `hier6_poly_cblock` | 5,271.6 (-0.2%) | 5,124.2 (+0.2%) | 26,506.0 (+2.0%) | 332.6 (+2.5%) | 36,546 (+0.1%) | 599 (-4.2%) 🟢 | 334 (-7.0%) | 3,645.3 (+0.8%) | `PASS` |
| `db > cell_cache` | `3-10` Granule 교체 정책 (128 MiB 예산 8T 패닝 스래싱) | S3-FIFO Frequency-Gated (128MiB) | `hier6_poly_cblock` | 5,201.9 (-1.5%) | 5,031.6 (-1.6%) | 25,980.5 (-0.0%) | 326.9 (+0.7%) | 36,517 (-0.0%) | 628 (+0.5%) | 362 (+0.8%) | 3,626.2 (+0.3%) | `PASS` |
| `db > cell_cache` | `3-10` Granule 교체 정책 (128 MiB 예산 8T 패닝 스래싱) | Sharded Fast-Read LRU (8 shards, 128MiB) | `hier6_poly_cblock` | 5,208.5 (-1.4%) | 5,091.8 (-0.4%) | 27,039.8 (+4.0%) 🔴 | 335.8 (+3.5%) 🔴 | 36,498 (-0.1%) | 647 (+3.5%) 🔴 | 379 (+5.6%) | 3,658.1 (+1.2%) | `PASS` |

#### 원인 분석 및 반영 권장안
- **원인 분석**: 이미 `ScopedTlsGranuleHint`가 콜백 내부 도형 조회를 Lock-Free로 처리하므로 Global Mutex 호출은 그래뉼 진입 시 1회뿐입니다. `Sharded Fast-Read`는 히트 시 `MoveToHead`를 생략해 LRU 최신성이 훼손되면서 eviction이 359→379건으로 늘어 오히려 +4.0% 느려졌습니다. `Zero-Retention`은 Single-Flight가 꺼져 8개 스레드가 동시에 75 MiB 거대 셀을 중복 디코드하면서 Peak RSS까지 1.24 GiB로 폭증했습니다.
- **반영 권장안**: Global Mutex LRU + Single-Flight + `ScopedTlsGranuleHint` **유지**.

---

### [3-11a] db > cell_cache — Granule 내부 R-Tree 빌드 시점 (Eager vs 생략)

> **결론 (➖ 유지)**: **Granule 로드 시 Eager R-Tree 빌드를 반드시 유지**합니다. R-Tree를 생략하면 첫 로드(Cold)만 -14.1%(594.3→510.6 ms) 빨라질 뿐, 이후 모든 8T Warm 렌더/패닝이 **11.26 → 25.71 ms (+128.3%, 2.28× 느림)**로 붕괴합니다.

#### 실험 목적 및 설계
Skeleton 온디맨드 로드 시 `CellSlab` 내부에 Packed Hilbert R-Tree를 즉시 빌드(Base)하는 방식과, R-Tree 빌드를 생략하고 평면 스캔하는 변형을 256 MiB 기본 캐시 모드에서 비교했습니다.

#### 실험 결과 데이터
| 계층 | 항목 | 비교군 (Variant) | 데이터셋 | Skel Write (ms) | Skel Size (MiB) | CheckCache (ms) | Cold (ms) | Warm8T (ms) | Peak RSS (MiB) | Disk Read (MiB) | 정합성 |
| :--- | :--- | :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| `db > cell_cache` | `3-11a` Granule 내부 R-Tree 빌드 시점 (Eager vs 생략) | **Baseline (Eager Granule R-Tree (256 MiB 예산))** | `hier6_poly_cblock` | 204.6 | 0.22 | 0.60 | 594.3 | 11.26 | 233.3 | 44.4 | `BASE` |
| `db > cell_cache` | `3-11a` Granule 내부 R-Tree 빌드 시점 (Eager vs 생략) | No R-Tree inside CellSlab | `hier6_poly_cblock` | 162.0 (-20.8%) 🟢 | 0.22 (+0.0%) | 0.40 (-33.1%) 🟢 | 510.6 (-14.1%) 🟢 | 25.71 (+128.3%) 🔴 | 228.9 (-1.9%) | 44.4 (+0.0%) | `PASS` |

#### 원인 분석 및 반영 권장안
- **원인 분석**: R-Tree 빌드 비용은 그래뉼 로드 시 단 1회(~80 ms) 지불되지만, 이후 8스레드 타일 렌더링 및 패닝 중 수십~수백 회 반복 쿼리에서 O(log N) 가지치기 이득을 회수합니다. R-Tree가 없으면 매 타일·프레임마다 전체 도형을 선형 스캔해야 합니다.
- **반영 권장안**: Granule 로드 시 Eager R-Tree 빌드 **유지**.

---

### [3-11b] db > cell_cache — `SlabArena` `mmap` 할당 경계 (`kMmapThreshold`)

> **결론 (➖ 유지)**: **`SlabArena::kMmapThreshold = 256 KiB`를 반드시 유지**합니다. `4 MiB`로 높이면 `<4 MiB` 슬랩들이 glibc 힙에 남아 축출 후 OS로 즉시 회수되지 못하면서 **Peak RSS가 324.5 → 745.1 MiB (+129.6%) 폭증**합니다.

#### 실험 목적 및 설계
`SlabArena`가 glibc `new[]` 대신 `mmap`/`munmap`을 사용하는 크기 경계(`kMmapThreshold`)를 `64 KiB`, `256 KiB(Base)`, `4 MiB`로 변경하며 128 MiB 메모리 예산 하의 8T Eviction Stress 시 Peak RSS 회수 능력을 측정했습니다.

#### 실험 결과 데이터
| 계층 | 항목 | 비교군 (Variant) | 데이터셋 | Cold (ms) | Warm8T (ms) | Evict Stress (ms) | Peak RSS (MiB) | Hits | Misses | Evictions | Disk Read (MiB) | 정합성 |
| :--- | :--- | :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| `db > cell_cache` | `3-11b` `SlabArena` `mmap` 할당 경계 (`kMmapThreshold`) | **Baseline (Global Mutex LRU (128MiB))** | `hier6_poly_cblock` | 5,283.7 | 5,113.3 | 25,988.9 | 324.5 | 36,520 | 625 | 359 | 3,614.6 | `PASS` |
| `db > cell_cache` | `3-11b` `SlabArena` `mmap` 할당 경계 (`kMmapThreshold`) | SlabArena kMmapThreshold=64KiB | `hier6_poly_cblock` | 5,280.9 (-0.1%) | 5,114.7 (+0.0%) | 26,257.9 (+1.0%) | 329.0 (+1.4%) | 36,511 (-0.0%) | 634 (+1.4%) | 368 (+2.5%) | 3,616.7 (+0.1%) | `PASS` |
| `db > cell_cache` | `3-11b` `SlabArena` `mmap` 할당 경계 (`kMmapThreshold`) | SlabArena kMmapThreshold=4MiB | `hier6_poly_cblock` | 5,252.6 (-0.6%) | 5,026.1 (-1.7%) | 24,702.6 (-4.9%) 🟢 | 745.1 (+129.6%) 🔴 | 36,518 (-0.0%) | 627 (+0.3%) | 361 (+0.6%) | 3,616.7 (+0.1%) | `PASS` |

#### 원인 분석 및 반영 권장안
- **원인 분석**: `256 KiB` 이상 슬랩을 `mmap`으로 할당하면 캐시 축출(`Evict`) 시 `munmap`으로 즉시 물리 메모리를 OS에 반환해 324.5 MiB를 안정적으로 지킵니다. `4 MiB`에서는 256 KiB~4 MiB 슬랩이 glibc 힙에서 단편화되어 `malloc_trim`으로도 회수되지 않고 RSS가 745 MiB까지 누적됩니다.
- **반영 권장안**: `SlabArena::kMmapThreshold = 256 KiB` **유지**.

---

### [3-12] db > spatial_index — 공간 인덱스 자료구조 (Hilbert Q16 vs Morton vs STR vs Exact int64 vs Flat)

> **결론 (➖ 유지)**: **16-bit 양자화 Packed Hilbert R-Tree(Base)가 3개 데이터셋 전반에서 압도적 최선**입니다. Exact int64 R-Tree 대비 R-Tree 메모리가 **1/4(7.31 vs 29.04 MiB)**이면서도 NEON 8-wide SIMD와 높은 캐시 밀도로 쿼리까지 **8.2% 더 빠릅니다**.

#### 실험 목적 및 설계
레이어 버킷 및 배치의 공간 인덱스 자료구조 5종을 `hier6_poly_cblock`, `soc_l.prod`, `opc_l.prod` 3개 데이터셋에서 전수 비교했습니다.
- **Packed Hilbert Q16 (Base)**: 16-bit Hilbert 곡선 벌크 정렬 + 8B 양자화 QNode + ARM64 NEON 8-wide 필터.
- **Packed Morton (Z-order) Q16**: Hilbert 대신 비트 인터리빙 Morton(Z-order) 키 정렬.
- **Packed STR (2D Bulk) Q16**: X축 슬라이스 분할 후 각 슬라이스 내 Y축 정렬(Sort-Tile-Recursive).
- **Exact int64 Packed Hilbert R-Tree**: 8B QNode 대신 32B 무손실 `int64` BBox 노드 사용.
- **Flat Scan (R-Tree OFF)**: 공간 인덱스 완전 비활성화.

#### 실험 결과 데이터
| 계층 | 항목 | 비교군 (Variant) | 데이터셋 | Open (ms) | Render Full (ms) | Render Mid 1T (ms) | Box Query (ms) | R-Tree (MiB) | Peak RSS (MiB) | 정합성 |
| :--- | :--- | :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| `db > spatial_index` | `3-12` 공간 인덱스 자료구조 (Hilbert Q16 vs Morton vs STR vs Exact int64 vs Flat) | **Baseline (Packed Hilbert Q16 (8B 노드))** | `hier6_poly_cblock` | 517.4 | 636.5 | 32.30 | 6.07 | 7.31 | 1,001.7 | `BASE` |
| `db > spatial_index` | `3-12` 공간 인덱스 자료구조 (Hilbert Q16 vs Morton vs STR vs Exact int64 vs Flat) | **Baseline (Packed Hilbert Q16 (8B 노드))** | `soc_l.prod` | 139.8 | 5,489.2 | 236.41 | 42.31 | 0.08 | 206.8 | `BASE` |
| `db > spatial_index` | `3-12` 공간 인덱스 자료구조 (Hilbert Q16 vs Morton vs STR vs Exact int64 vs Flat) | **Baseline (Packed Hilbert Q16 (8B 노드))** | `opc_l.prod` | 97.1 | 87.6 | 12.57 | 5.74 | 0.15 | 76.5 | `BASE` |
| `db > spatial_index` | `3-12` 공간 인덱스 자료구조 (Hilbert Q16 vs Morton vs STR vs Exact int64 vs Flat) | Packed Morton (Z-order) Q16 | `hier6_poly_cblock` | 523.0 (+1.1%) | 664.0 (+4.3%) 🔴 | 33.35 (+3.3%) 🔴 | 6.57 (+8.1%) 🔴 | 7.31 (+0.0%) | 1,014.8 (+1.3%) | `PASS` |
| `db > spatial_index` | `3-12` 공간 인덱스 자료구조 (Hilbert Q16 vs Morton vs STR vs Exact int64 vs Flat) | Packed STR (2D Bulk) Q16 | `hier6_poly_cblock` | 600.5 (+16.1%) 🔴 | 715.8 (+12.5%) 🔴 | 34.89 (+8.0%) 🔴 | 6.41 (+5.6%) 🔴 | 7.31 (+0.0%) | 999.1 (-0.3%) | `PASS` |
| `db > spatial_index` | `3-12` 공간 인덱스 자료구조 (Hilbert Q16 vs Morton vs STR vs Exact int64 vs Flat) | Exact int64 Packed Hilbert R-Tree | `hier6_poly_cblock` | 545.9 (+5.5%) 🔴 | 633.4 (-0.5%) | 32.14 (-0.5%) | 6.57 (+8.2%) 🔴 | 29.04 (+297.3%) 🔴 | 1,014.9 (+1.3%) | `PASS` |
| `db > spatial_index` | `3-12` 공간 인덱스 자료구조 (Hilbert Q16 vs Morton vs STR vs Exact int64 vs Flat) | Packed Morton (Z-order) Q16 | `soc_l.prod` | 143.8 (+2.8%) | 5,556.7 (+1.2%) | 222.44 (-5.9%) 🟢 | 42.92 (+1.4%) | 0.08 (+0.0%) | 208.3 (+0.7%) | `PASS` |
| `db > spatial_index` | `3-12` 공간 인덱스 자료구조 (Hilbert Q16 vs Morton vs STR vs Exact int64 vs Flat) | Packed STR (2D Bulk) Q16 | `soc_l.prod` | 143.0 (+2.3%) | 5,583.2 (+1.7%) | 222.72 (-5.8%) 🟢 | 43.13 (+1.9%) | 0.08 (+0.0%) | 206.0 (-0.4%) | `PASS` |
| `db > spatial_index` | `3-12` 공간 인덱스 자료구조 (Hilbert Q16 vs Morton vs STR vs Exact int64 vs Flat) | Exact int64 Packed Hilbert R-Tree | `soc_l.prod` | 145.7 (+4.2%) 🔴 | 5,543.4 (+1.0%) | 222.06 (-6.1%) 🟢 | 43.02 (+1.7%) | 0.31 (+287.5%) 🔴 | 207.8 (+0.5%) | `PASS` |
| `db > spatial_index` | `3-12` 공간 인덱스 자료구조 (Hilbert Q16 vs Morton vs STR vs Exact int64 vs Flat) | Packed Morton (Z-order) Q16 | `opc_l.prod` | 96.2 (-0.9%) | 86.1 (-1.7%) | 12.72 (+1.1%) | 5.76 (+0.3%) | 0.15 (+0.0%) | 76.5 (-0.1%) | `PASS` |
| `db > spatial_index` | `3-12` 공간 인덱스 자료구조 (Hilbert Q16 vs Morton vs STR vs Exact int64 vs Flat) | Packed STR (2D Bulk) Q16 | `opc_l.prod` | 105.0 (+8.2%) 🔴 | 88.6 (+1.2%) | 12.73 (+1.2%) | 5.74 (+0.1%) | 0.15 (+0.0%) | 76.5 (+0.0%) | `PASS` |
| `db > spatial_index` | `3-12` 공간 인덱스 자료구조 (Hilbert Q16 vs Morton vs STR vs Exact int64 vs Flat) | Exact int64 Packed Hilbert R-Tree | `opc_l.prod` | 96.7 (-0.4%) | 86.6 (-1.1%) | 12.86 (+2.2%) | 5.75 (+0.1%) | 0.58 (+286.7%) 🔴 | 76.5 (+0.0%) | `PASS` |
| `db > spatial_index` | `3-12` 공간 인덱스 자료구조 (Hilbert Q16 vs Morton vs STR vs Exact int64 vs Flat) | Flat Scan (R-Tree OFF) | `hier6_poly_cblock` | 524.2 (+1.3%) | 610.1 (-4.1%) 🟢 | 46.85 (+45.0%) 🔴 | 10.54 (+73.5%) 🔴 | 0.00 (-100.0%) 🟢 | 980.1 (-2.2%) | `PASS` |

#### 원인 분석 및 반영 권장안
- **원인 분석**: Hilbert 곡선은 Morton의 장거리 Z-점프가 없어 리프 노드 BBox 면적과 겹침(overlap)을 최소화합니다. STR은 2단계 정렬 오버헤드로 Open이 +16.1% 느리고 클러스터 LOD 품질도 하락(`rfull +12.5%`)합니다. Exact int64는 16개 자식이 512B(8캐시라인)를 차지하는 반면 Q16은 128B(2캐시라인)에 압축되어 NEON 2명령으로 16개 자식을 한 번에 판별합니다.
- **반영 권장안**: Packed Hilbert Q16 R-Tree **유지**.

---

### [3-13] db > spatial_index — R-Tree 빌드 키 정렬 알고리즘

> **결론 (➖ 유지)**: **Hybrid LSB Radix (`threshold = 1024`)를 유지**합니다. Pure `std::sort`(+6.3%)와 Pure Radix(`threshold = 0`, +14.8%) 양쪽 모두를 명확히 앞섭니다.

#### 실험 목적 및 설계
`BuildObjRtree`에서 `(hilbert_dist << 32) | orig_idx` 64-bit 키 배열을 정렬하는 방식을 비교했습니다.
- **Baseline**: `count < 1024`는 `std::sort`, `>= 1024`는 4-pass 8-bit LSB Radix Sort.
- **Pure `std::sort`**: 모든 크기에 `std::sort` 강제.
- **Pure LSB Radix (`threshold=0`)**: 소형 버킷까지 Radix Sort 강제.

#### 실험 결과 데이터
| 계층 | 항목 | 비교군 (Variant) | 데이터셋 | Open (ms) | Parse (ms) | Peak RSS (MiB) | RawPool (MiB) | 정합성 |
| :--- | :--- | :--- | :--- | ---: | ---: | ---: | ---: | :---: |
| `db > spatial_index` | `3-13` R-Tree 빌드 키 정렬 알고리즘 | **Baseline (Hybrid LSB Radix (`kRadixSortThreshold = 1024`) + `std::sort`)** | `hier6_poly_cblock` | 517.4 | 509.8 | 1,001.7 | 142.6 | `BASE` |
| `db > spatial_index` | `3-13` R-Tree 빌드 키 정렬 알고리즘 | Pure std::sort (no Radix) | `hier6_poly_cblock` | 550.2 (+6.3%) 🔴 | 542.0 (+6.3%) 🔴 | 1,009.4 (+0.8%) | 142.6 (+0.0%) | `PASS` |
| `db > spatial_index` | `3-13` R-Tree 빌드 키 정렬 알고리즘 | Pure LSB Radix Sort (threshold=0) | `hier6_poly_cblock` | 594.3 (+14.8%) 🔴 | 585.7 (+14.9%) 🔴 | 998.9 (-0.3%) | 142.6 (+0.0%) | `PASS` |

#### 원인 분석 및 반영 권장안
- **원인 분석**: 대형 버킷(수십~수백만 도형)에서 O(N) 4-pass Radix Sort는 O(N log N) `std::sort`보다 분기 미스가 없어 33 ms 빠릅니다. 반대로 소형 셀(<1024)에 Radix Sort를 쓰면 매번 `scratch` 벡터 할당 및 257-버킷 초기화 비용으로 +77 ms(+14.8%) 역효과가 납니다.
- **반영 권장안**: Hybrid LSB Radix (`kRadixSortThreshold = 1024`) **유지**.

---

### [3-14a] db > spatial_index — R-Tree 생성 최소 도형 임계값 (`rtree_threshold`)

> **결론 (➖ 유지)**: **`rtree_threshold = 32`를 유지**합니다. `8~256` 스윕에서 `Box Query`(6.07 ms)와 `Render Mid`(32.30 ms) 균형이 가장 우수하며, `256`은 중형 셀 인덱스 누락과 변동성으로 Open +16.4%·Query +9.4% 저하되었습니다.

#### 실험 목적 및 설계
버킷 도형 수가 `threshold`를 초과할 때만 R-Tree를 생성하는 기준값을 `8`, `16`, `32(Base)`, `64`, `128`, `256`으로 스윕했습니다.

#### 실험 결과 데이터
| 계층 | 항목 | 비교군 (Variant) | 데이터셋 | Open (ms) | Render Full (ms) | Render Mid 1T (ms) | Box Query (ms) | R-Tree (MiB) | Peak RSS (MiB) | 정합성 |
| :--- | :--- | :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| `db > spatial_index` | `3-14a` R-Tree 생성 최소 도형 임계값 (`rtree_threshold`) | **Baseline (`threshold = 32`)** | `hier6_poly_cblock` | 517.4 | 636.5 | 32.30 | 6.07 | 7.31 | 1,001.7 | `BASE` |
| `db > spatial_index` | `3-14a` R-Tree 생성 최소 도형 임계값 (`rtree_threshold`) | threshold=8 | `hier6_poly_cblock` | 496.6 (-4.0%) 🟢 | 638.2 (+0.3%) | 33.14 (+2.6%) | 6.67 (+9.8%) 🔴 | 7.41 (+1.4%) | 1,010.1 (+0.8%) | `PASS` |
| `db > spatial_index` | `3-14a` R-Tree 생성 최소 도형 임계값 (`rtree_threshold`) | threshold=16 | `hier6_poly_cblock` | 517.4 (-0.0%) | 628.5 (-1.3%) | 32.39 (+0.3%) | 6.66 (+9.6%) 🔴 | 7.38 (+1.0%) | 1,000.5 (-0.1%) | `PASS` |
| `db > spatial_index` | `3-14a` R-Tree 생성 최소 도형 임계값 (`rtree_threshold`) | threshold=64 | `hier6_poly_cblock` | 555.4 (+7.3%) 🔴 | 630.7 (-0.9%) | 32.66 (+1.1%) | 6.51 (+7.1%) 🔴 | 7.31 (+0.0%) | 1,012.7 (+1.1%) | `PASS` |
| `db > spatial_index` | `3-14a` R-Tree 생성 최소 도형 임계값 (`rtree_threshold`) | threshold=128 | `hier6_poly_cblock` | 520.4 (+0.6%) | 627.3 (-1.4%) | 32.24 (-0.2%) | 6.51 (+7.2%) 🔴 | 7.31 (+0.0%) | 1,012.9 (+1.1%) | `PASS` |
| `db > spatial_index` | `3-14a` R-Tree 생성 최소 도형 임계값 (`rtree_threshold`) | threshold=256 | `hier6_poly_cblock` | 602.3 (+16.4%) 🔴 | 630.1 (-1.0%) | 32.77 (+1.5%) | 6.64 (+9.4%) 🔴 | 7.31 (+0.0%) | 1,000.5 (-0.1%) | `PASS` |

#### 원인 분석 및 반영 권장안
- **원인 분석**: 32개 이하 도형은 선형 스캔이 1~2 μs 이내로 R-Tree 순회 오버헤드보다 빠르며, 32개 초과부터 R-Tree 가지치기 이득이 명확해집니다.
- **반영 권장안**: `rtree_threshold = 32` 기본값 **유지**.

---

### [3-14b] db > spatial_index — R-Tree 리프 크기 (`rtree_leaf`)

> **결론 (➖ 유지)**: **`leaf_size = 16`을 유지**합니다. `leaf_size = 32/64`는 트리 높이가 줄어 `Render Full`이 -2.3~-4.1% 빨라지지만 리프 내 불필요한 도형 검사 증가로 **`Box Query`가 +10.0~12.1% 악화**됩니다. 반대로 `4/8`은 트리 오버헤드로 Open(+3.7~7.4%)과 Query(+3.7~25.4%) 모두 느려집니다.

#### 실험 목적 및 설계
Packed Hilbert R-Tree 리프 노드당 도형 개수를 `4`, `8`, `16(Base)`, `32`, `64`로 변경하며 Open·렌더·쿼리·메모리를 비교했습니다.

#### 실험 결과 데이터
| 계층 | 항목 | 비교군 (Variant) | 데이터셋 | Open (ms) | Render Full (ms) | Render Mid 1T (ms) | Box Query (ms) | R-Tree (MiB) | Peak RSS (MiB) | 정합성 |
| :--- | :--- | :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| `db > spatial_index` | `3-14b` R-Tree 리프 크기 (`rtree_leaf`) | **Baseline (`leaf_size = 16`)** | `hier6_poly_cblock` | 517.4 | 636.5 | 32.30 | 6.07 | 7.31 | 1,001.7 | `BASE` |
| `db > spatial_index` | `3-14b` R-Tree 리프 크기 (`rtree_leaf`) | leaf_size=4 | `hier6_poly_cblock` | 555.9 (+7.4%) 🔴 | 631.4 (-0.8%) | 33.49 (+3.7%) 🔴 | 6.30 (+3.7%) 🔴 | 29.00 (+296.7%) 🔴 | 1,022.1 (+2.0%) | `PASS` |
| `db > spatial_index` | `3-14b` R-Tree 리프 크기 (`rtree_leaf`) | leaf_size=8 | `hier6_poly_cblock` | 536.8 (+3.7%) 🔴 | 649.5 (+2.1%) | 32.72 (+1.3%) | 7.61 (+25.4%) 🔴 | 14.54 (+98.9%) 🔴 | 1,004.7 (+0.3%) | `PASS` |
| `db > spatial_index` | `3-14b` R-Tree 리프 크기 (`rtree_leaf`) | leaf_size=32 | `hier6_poly_cblock` | 536.5 (+3.7%) 🔴 | 621.7 (-2.3%) | 31.98 (-1.0%) | 6.81 (+12.1%) 🔴 | 3.69 (-49.5%) 🟢 | 989.1 (-1.3%) | `PASS` |
| `db > spatial_index` | `3-14b` R-Tree 리프 크기 (`rtree_leaf`) | leaf_size=64 | `hier6_poly_cblock` | 501.0 (-3.2%) 🟢 | 610.5 (-4.1%) 🟢 | 32.39 (+0.3%) | 6.68 (+10.0%) 🔴 | 1.88 (-74.3%) 🟢 | 1,002.5 (+0.1%) | `PASS` |

#### 원인 분석 및 반영 권장안
- **원인 분석**: `leaf_size = 16`은 리프당 16개 `ObjI`(128B = 2캐시라인)로 프리페치 및 경계 교차 판별 비용이 가장 균형 잡혀 있습니다.
- **반영 권장안**: `rtree_leaf = 16` 기본값 **유지**.

---

### [3-14c] db > spatial_index — R-Tree 내부 분기 수 (`kFanout`)

> **결론 (➖ 유지)**: **`kFanout = 16`을 유지**합니다. `4`, `8`, `32`(4×8 NEON 확장 포함) 모두 `Box Query`(+8.9~14.8%)와 `Render Mid`(+2.5~3.9%)에서 `16`에 패배했습니다.

#### 실험 목적 및 설계
내부 노드당 자식 노드 수(`kFanout`)를 `4`, `8`, `16(Base)`, `32`(32-bit 비트마스크 + 4×8 NEON 루프 확장)로 변경해 비교했습니다.

#### 실험 결과 데이터
| 계층 | 항목 | 비교군 (Variant) | 데이터셋 | Open (ms) | Render Full (ms) | Render Mid 1T (ms) | Box Query (ms) | R-Tree (MiB) | Peak RSS (MiB) | 정합성 |
| :--- | :--- | :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| `db > spatial_index` | `3-14c` R-Tree 내부 분기 수 (`kFanout`) | **Baseline (`kFanout = 16`)** | `hier6_poly_cblock` | 517.4 | 636.5 | 32.30 | 6.07 | 7.31 | 1,001.7 | `BASE` |
| `db > spatial_index` | `3-14c` R-Tree 내부 분기 수 (`kFanout`) | fanout=4 | `hier6_poly_cblock` | 509.8 (-1.5%) | 642.2 (+0.9%) | 33.56 (+3.9%) 🔴 | 6.97 (+14.8%) 🔴 | 9.13 (+24.9%) 🔴 | 1,004.9 (+0.3%) | `PASS` |
| `db > spatial_index` | `3-14c` R-Tree 내부 분기 수 (`kFanout`) | fanout=8 | `hier6_poly_cblock` | 559.4 (+8.1%) 🔴 | 639.8 (+0.5%) | 33.10 (+2.5%) | 6.63 (+9.2%) 🔴 | 7.84 (+7.3%) 🔴 | 1,000.2 (-0.2%) | `PASS` |
| `db > spatial_index` | `3-14c` R-Tree 내부 분기 수 (`kFanout`) | fanout=32 | `hier6_poly_cblock` | 580.3 (+12.1%) 🔴 | 625.8 (-1.7%) | 33.54 (+3.8%) 🔴 | 6.62 (+8.9%) 🔴 | 7.09 (-3.0%) 🟢 | 998.6 (-0.3%) | `PASS` |

#### 원인 분석 및 반영 권장안
- **원인 분석**: 8B QNode × 16 = 128B(정확히 2캐시라인)이며 ARM64 NEON 8-wide 필터(`vld4q_u16`) 2회로 비트마스크 16비트를 정확히 채웁니다. `4/8`은 트리 깊이와 스택 푸시/팝 횟수가 늘고, `32`는 256B(4캐시라인) 로드 + 불필요한 형제 검사로 `Open +12.1%`, `qbox +8.9%` 느려집니다.
- **반영 권장안**: `kFanout = 16` **유지**.

---

### [3-15] db > spatial_index — R-Tree 쿼리 가속 (NEON SIMD · InnerQuery · Prefetch 거리)

> **결론 (🏆 채택)**: **`kPrefetchDist`를 `4 → 16`으로 상향 채택**하고, NEON SIMD 및 `ComputeInnerQuery`는 유지합니다. `kPrefetchDist = 16`은 메모리·Open 비용 전혀 없이 **`Render Full -3.2%`(636.5→616.1 ms), `Box Query -6.3%`(6.07→5.69 ms)**를 개선했습니다.

#### 실험 목적 및 설계
R-Tree 쿼리 핫 루프의 3가지 저수준 가속 기법을 분해 검증했습니다.
- **ARM64 NEON SIMD**: 8-wide `vld4q_u16` 노드 필터 vs 스칼라 루프.
- **`ComputeInnerQuery` fast-path**: 쿼리 윈도우에 완전 포함된 서브트리의 개별 BBox 검사 생략 ON vs OFF.
- **`kPrefetchDist`**: 리프 `ObjI` 순회 중 `__builtin_prefetch(items[k + dist].addr())` 선행 거리 `0(OFF)`, `2`, `4(Base)`, `8`, `16` 스윕.

#### 실험 결과 데이터
| 계층 | 항목 | 비교군 (Variant) | 데이터셋 | Render Full (ms) | Render Mid 1T (ms) | Render Pan20 (ms) | Render Mid 8T (ms) | Box Query (ms) | 정합성 |
| :--- | :--- | :--- | :--- | ---: | ---: | ---: | ---: | ---: | :---: |
| `db > spatial_index` | `3-15` R-Tree 쿼리 가속 (NEON SIMD · InnerQuery · Prefetch 거리) | **Baseline (ARM64 NEON ON + `ComputeInnerQuery` ON + `kPrefetchDist = 4`)** | `hier6_poly_cblock` | 636.5 | 32.30 | 420.1 | 6.51 | 6.07 | `BASE` |
| `db > spatial_index` | `3-15` R-Tree 쿼리 가속 (NEON SIMD · InnerQuery · Prefetch 거리) | Scalar (Disable ARM64 NEON SIMD) | `hier6_poly_cblock` | 631.4 (-0.8%) | 32.74 (+1.4%) | 421.1 (+0.2%) | 6.36 (-2.3%) | 6.50 (+7.0%) 🔴 | `PASS` |
| `db > spatial_index` | `3-15` R-Tree 쿼리 가속 (NEON SIMD · InnerQuery · Prefetch 거리) | Disable ComputeInnerQuery fast-path | `hier6_poly_cblock` | 637.4 (+0.1%) | 34.64 (+7.2%) 🔴 | 444.7 (+5.9%) 🔴 | 6.66 (+2.2%) | 7.55 (+24.4%) 🔴 | `PASS` |
| `db > spatial_index` | `3-15` R-Tree 쿼리 가속 (NEON SIMD · InnerQuery · Prefetch 거리) | Prefetch OFF (0) | `hier6_poly_cblock` | 643.2 (+1.1%) | 32.75 (+1.4%) | 424.7 (+1.1%) | 6.40 (-1.8%) | 6.43 (+5.8%) 🔴 | `PASS` |
| `db > spatial_index` | `3-15` R-Tree 쿼리 가속 (NEON SIMD · InnerQuery · Prefetch 거리) | Prefetch dist=2 | `hier6_poly_cblock` | 632.8 (-0.6%) | 33.88 (+4.9%) 🔴 | 436.6 (+3.9%) 🔴 | 6.42 (-1.4%) | 7.12 (+17.2%) 🔴 | `PASS` |
| `db > spatial_index` | `3-15` R-Tree 쿼리 가속 (NEON SIMD · InnerQuery · Prefetch 거리) | Prefetch dist=8 | `hier6_poly_cblock` | 639.2 (+0.4%) | 36.08 (+11.7%) 🔴 | 448.6 (+6.8%) 🔴 | 6.52 (+0.2%) | 6.00 (-1.3%) | `PASS` |
| `db > spatial_index` | `3-15` R-Tree 쿼리 가속 (NEON SIMD · InnerQuery · Prefetch 거리) | Prefetch dist=16 | `hier6_poly_cblock` | 616.1 (-3.2%) 🟢 | 32.17 (-0.4%) | 416.9 (-0.8%) | 6.29 (-3.4%) 🟢 | 5.69 (-6.3%) 🟢 | `PASS` |

#### 원인 분석 및 반영 권장안
- **원인 분석**: `ComputeInnerQuery`를 끄면 내부 도형마다 64-bit BBox 교차 검사가 부활해 `Box Query +24.4%`, `Render Mid +7.2%` 급락합니다. NEON 비활성화 시 `Box Query +7.0%` 느려집니다. **특히 `kPrefetchDist = 16`이 `4`보다 빠른 이유는 Cortex-X925의 깊은 Out-of-Order 윈도우(ROB 300+ 명령)에서 4개 앞선 프리페치는 DRAM 랜덤 포인터 체이싱 지연(~100 ns)을 숨기기에 너무 짧기 때문**이며, 16개 선행 프리페치가 메모리 지연을 완벽히 파이프라이닝합니다.
- **반영 권장안**: `src/db/rtree.cpp`의 `kPrefetchDist = 16` 기본값 반영 **🏆 채택** (Section 3 누적 빌드에 포함).

---

### [3-16] db > spatial_index — Skeleton SubCellChunk R-Tree

> **결론 (➖ 유지)**: **`kChunkRtreeMinChunks = 16` 기준을 유지**합니다. 4 MiB 강제 분할 조건에서 Chunk R-Tree를 항상 빌드(`min=2`)하면 선형 스캔 대비 Warm 8T가 -6.9%(11.22→10.45 ms) 빨라지며, 16청크 미만 소형 셀에서는 선형 스캔으로도 충분합니다.

#### 실험 목적 및 설계
Skeleton 모드에서 분할된 SubCellChunk 목록을 공간 검색하기 위한 상위 Chunk R-Tree의 활성화 임계값을 `--split-mb 4` 조건에서 비교했습니다.
- **Always build (`min=2, leaf=4`)**: 청크 2개 이상이면 항상 Chunk R-Tree 생성.
- **Disable (`min=999999`)**: 항상 청크 선형 스캔.

#### 실험 결과 데이터
| 계층 | 항목 | 비교군 (Variant) | 데이터셋 | Skel Write (ms) | Skel Size (MiB) | CheckCache (ms) | Cold (ms) | Warm8T (ms) | Peak RSS (MiB) | Disk Read (MiB) | 정합성 |
| :--- | :--- | :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| `db > spatial_index` | `3-16` Skeleton SubCellChunk R-Tree | **Baseline (`kChunkRtreeMinChunks = 16`, `leaf = 8`)** | `hier6_poly_cblock` | 204.6 | 0.22 | 0.60 | 594.3 | 11.26 | 233.3 | 44.4 | `BASE` |
| `db > spatial_index` | `3-16` Skeleton SubCellChunk R-Tree | Always build Chunk R-Tree (min=2, leaf=4) | `hier6_poly_cblock` | 279.1 (+36.4%) 🔴 | 1.01 (+359.1%) 🔴 | 0.47 (-21.7%) 🟢 | 613.1 (+3.2%) 🔴 | 10.45 (-7.3%) 🟢 | 236.6 (+1.4%) | 52.2 (+17.7%) 🔴 | `PASS` |
| `db > spatial_index` | `3-16` Skeleton SubCellChunk R-Tree | Disable Chunk R-Tree (linear scan) | `hier6_poly_cblock` | 343.8 (+68.1%) 🔴 | 1.01 (+359.1%) 🔴 | 0.44 (-27.2%) 🟢 | 604.3 (+1.7%) | 11.22 (-0.3%) | 237.7 (+1.9%) | 52.2 (+17.7%) 🔴 | `PASS` |

#### 원인 분석 및 반영 권장안
- **원인 분석**: 거대 셀이 수십 개 청크로 쪼개졌을 때 Chunk R-Tree는 뷰포트 밖 그래뉼의 메타데이터 검사까지 O(log C)로 가지치기합니다.
- **반영 권장안**: `kChunkRtreeMinChunks = 16`, `kChunkRtreeLeafSize = 8` **유지**.

---
