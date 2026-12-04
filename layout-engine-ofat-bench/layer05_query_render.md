# Layer 5. `ops > query & render` — 변환 · 격자 필터 · 렌더 순회 · PixelMask · LOD · 병렬 분할 · Pick

> [← 전체 개요 및 누적 검증(00_OVERVIEW_AND_SUMMARY.md)](00_OVERVIEW_AND_SUMMARY.md)

## 1. 핵심 결론 요약 (두괄식)

`ops > query & render` 계층은 1순위 목표인 **렌더링 및 공간 쿼리 성능**을 직접 좌우하는 핵심 계층입니다. 총 8개 항목(36개 비교군)을 주 데이터셋 및 `soc_l.prod`/`opc_l.prod`에서 교차 검증한 결과:
- **🏆 채택 (`5-8`)**: `QueryPoint`의 0-radius 사전 패스(`[pt-1, pt+1]`)를 대구경(`tol > 2000`)으로만 제한 시 **Point Query -23.9% ~ -50.0% (최대 2배 고속!)**.
- **기존 핵심 최적화 위력 입증 (`➖ 유지`)**: `Single-Pass Multi-Layer`(비활성화 시 `soc_l` 8T **+43.9%**), `Repetition 격자 필터`(비활성화 시 `soc_l` Mid **+52.8%**), `Cluster LOD`(비활성화 시 `hier6` 8T **+153%**), `Dense Array`(비활성화 시 `soc_l` 8T **+62.5%**), `FastBoxXform`(비활성화 시 `qbox` **+8.0%**).
- **⚖️ 트레이드오프 (`5-5`, `5-7`)**: `PixelMask`는 CPU 비용을 들이는 대신 GPU 드로우 프리미티브를 **68~90% 제거**(3.1×~9.6× 감소), 멀티스레드 분할은 `Tile 4×2`(범용 최선) vs `Layer-Parallel`(균등 레이어 `hier6` -14.4%, 편중 `soc_l` +18.1%).

| 계층 | 항목 | Baseline (기본값) | 최선 선택지 (Winner) | 핵심 성능 변화 | 최종 판정 |
| :--- | :--- | :--- | :--- | :--- | :---: |
| `ops > query` | `5-1` `FastBoxXform` 직교 단위 변환 고속 경로 | `FastBoxXform` ON (정수 가감산/스왑) | `FastBoxXform` ON (Base) | OFF 시 `hier6` Box Query **+8.0%**, Mid +2.0% | **➖ 유지** |
| `ops > query` | `5-2` Repetition 격자 범위 필터링 | Window Lattice Filter (`RepForEachOffsetInStoppable`) | Window Lattice Filter (Base) | OFF 시 `soc_l` Render Mid **+52.8%**, qbox **+15.1%**, `hier6` qbox **+15.5%** | **➖ 유지** |
| `ops > query` | `5-3` `skip_cells` 탐색 자료구조 (`n = 32`) | Sorted Binary Search (>8 cutoff) | Sorted Binary Search (Base) ≈ Flat Bitset O(1) | Bitset 6.43 ≈ Binary 6.45 < Linear 6.67 < `unordered_set` 7.00 ms (+8.4%) | **➖ 유지** |
| `ops > render` | `5-4` 다중 레이어 렌더링 순회 (Single-Pass vs Layer-by-Layer) | Single-Pass Multi-Layer (`kMaxPrecollectNodes = 262,144`) | Single-Pass Multi-Layer `Cap = 262,144` (Base) | Layer-by-Layer 강제 시 `soc_l` **8T Render +43.9%** 급락 | **➖ 유지** |
| `ops > render` | `5-5` Overdraw PixelMask (Flat 1-bit vs Hierarchical 8×8 vs OFF) | Flat 1-bit PixelMask (`kPixelMaskSmallBoxMaxSpan = 3`) | Flat 1-bit ON (실제 뷰어) / OFF (CPU 카운트 전용) | OFF 시 CPU Full -42%이나 **드로우 프리미티브 3.1×~9.6× 폭증!** · 2-Level 8×8 +0.8~3.6% 느림 | **⚖️ 트레이드오프** |
| `ops > render` | `5-6` Cluster LOD & Dense Array 축약 | Cluster LOD ON + Dense Array ON (`kMinDenseArrayInstances = 4`) | Both ON, `minInstances = 4` (Base) | LOD OFF: `soc_l` Mid **+20.5%**, `hier6` 8T **+153%** · Array OFF: `soc_l` 8T **+62.5%** | **➖ 유지** |
| `ops > render` | `5-7` 멀티스레드 렌더링 분할 방식 (8T Tile vs Layer-Parallel) | 8T Tile-Parallel `4×2` (8 tiles) | Tile `4×2` (범용 최선) / `Layer-Parallel` (균등 레이어) | `hier6` Layer-Par **-14.4%** / `soc_l` Layer-Par **+18.1%** · `8×4` 양쪽 +34~60% 악화 | **⚖️ 트레이드오프** |
| `ops > pick` | `5-8` `QueryPoint` 피킹 가지치기 전략 | 0-radius 프리패스 + BBox 하한 + Max-Heap 동적 축소 | **BBox 하한 + Max-Heap (0-radius는 `tol > 2000` 한정)** | 0-rad 제거 시 **-23.9%** (Section 3: **`soc_l` -50.0%, `opc_l` -49.4%!**) | **🏆 채택** |

---

## 2. 항목별 상세 실험 설명 및 결과 데이터

### [5-1] ops > query — `FastBoxXform` 직교 단위 변환 고속 경로

> **결론 (➖ 유지)**: **`FastBoxXform`을 유지**합니다. 비활성화하여 매 도형마다 일반 부동소수점 아핀 `TransformBox`를 호출하면 `Box Query +8.0%`(6.07→6.56 ms), `Render Mid +2.0%` 느려집니다.

#### 실험 목적 및 설계
셀/버킷 진입 시 변환 행렬이 직교 90° 회전/반사 + 정수 평행이동임을 1회 사전 디코드하여 도형별 BBox 변환을 정수 덧셈·부호 반전만으로 처리하는 `FastBoxXform`의 ON(Base) vs OFF 효과를 `hier6_poly_cblock` 및 `soc_l.prod`에서 비교했습니다.

#### 실험 결과 데이터
| 계층 | 항목 | 비교군 (Variant) | 데이터셋 | Render Full (ms) | Render Mid 1T (ms) | Render Pan20 (ms) | Render Mid 8T (ms) | Box Query (ms) | 정합성 |
| :--- | :--- | :--- | :--- | ---: | ---: | ---: | ---: | ---: | :---: |
| `ops > query` | `5-1` `FastBoxXform` 직교 단위 변환 고속 경로 | **Baseline (`FastBoxXform` ON (정수 가감산/스왑))** | `hier6_poly_cblock` | 636.5 | 32.30 | 420.1 | 6.51 | 6.07 | `BASE` |
| `ops > query` | `5-1` `FastBoxXform` 직교 단위 변환 고속 경로 | **Baseline (`FastBoxXform` ON (정수 가감산/스왑))** | `soc_l.prod` | 5,489.2 | 236.41 | 5,550.9 | 37.42 | 42.31 | `BASE` |
| `ops > query` | `5-1` `FastBoxXform` 직교 단위 변환 고속 경로 | FastBoxXform OFF (Generic TransformBox) | `hier6_poly_cblock` | 640.5 (+0.6%) | 32.94 (+2.0%) | 426.7 (+1.6%) | 6.36 (-2.4%) | 6.56 (+8.0%) 🔴 | `PASS` |
| `ops > query` | `5-1` `FastBoxXform` 직교 단위 변환 고속 경로 | FastBoxXform OFF (Generic TransformBox) | `soc_l.prod` | 5,558.6 (+1.3%) | 221.08 (-6.5%) 🟢 | 5,210.0 (-6.1%) 🟢 | 37.44 (+0.1%) | 43.04 (+1.7%) | `PASS` |

#### 원인 분석 및 반영 권장안
- **원인 분석**: 일반 `TransformBox`는 4개 코너의 `double` 행렬 곱셈·`floor`·`min/max`를 수행하는 반면 `FastBoxXform`은 4개 `int64` 덧셈만으로 끝나 루프당 수십 사이클을 절약합니다.
- **반영 권장안**: `FastBoxXform` **유지**.

---

### [5-2] ops > query — Repetition 격자 범위 필터링

> **결론 (➖ 유지)**: **Repetition 격자 범위 필터링을 반드시 유지**합니다. 해제 시 배열이 밀집한 `soc_l.prod`에서 **`Render Mid`가 236.4 → 361.2 ms (+52.8%)**, `hier6` `Box Query`가 **+15.5%** 급락합니다.

#### 실험 목적 및 설계
배열 반복(Repetition)을 쿼리/렌더링할 때 쿼리 윈도우와 교차하는 `(i, j)` 격자 인덱스 범위만 O(1) 역산해 순회하는 `RepForEachOffsetInStoppable`(Base)과, 모든 오프셋을 전수 순회하는 Brute-Force 방식을 비교했습니다 (`hier6_poly_cblock` + `soc_l.prod`).

#### 실험 결과 데이터
| 계층 | 항목 | 비교군 (Variant) | 데이터셋 | Render Full (ms) | Render Mid 1T (ms) | Render Pan20 (ms) | Render Mid 8T (ms) | Box Query (ms) | 정합성 |
| :--- | :--- | :--- | :--- | ---: | ---: | ---: | ---: | ---: | :---: |
| `ops > query` | `5-2` Repetition 격자 범위 필터링 | **Baseline (Window Lattice Filter (`RepForEachOffsetInStoppable`))** | `hier6_poly_cblock` | 636.5 | 32.30 | 420.1 | 6.51 | 6.07 | `BASE` |
| `ops > query` | `5-2` Repetition 격자 범위 필터링 | **Baseline (Window Lattice Filter (`RepForEachOffsetInStoppable`))** | `soc_l.prod` | 5,489.2 | 236.41 | 5,550.9 | 37.42 | 42.31 | `BASE` |
| `ops > query` | `5-2` Repetition 격자 범위 필터링 | Brute-Force All Offsets (No Lattice Window) | `hier6_poly_cblock` | 629.3 (-1.1%) | 32.11 (-0.6%) | 418.9 (-0.3%) | 6.29 (-3.5%) 🟢 | 7.01 (+15.5%) 🔴 | `PASS` |
| `ops > query` | `5-2` Repetition 격자 범위 필터링 | Brute-Force All Offsets (No Lattice Window) | `soc_l.prod` | 5,655.8 (+3.0%) 🔴 | 361.25 (+52.8%) 🔴 | 10,874.3 (+95.9%) 🔴 | 74.83 (+100.0%) 🔴 | 48.73 (+15.2%) 🔴 | `PASS` |

#### 원인 분석 및 반영 권장안
- **원인 분석**: 100×100 배열에서 10% 줌인 윈도우는 전체의 1% 인스턴스만 교차합니다. 격자 역산 필터가 없으면 99%의 화면 밖 인스턴스를 매번 순회·변환·기각해야 합니다.
- **반영 권장안**: `RepForEachOffsetInStoppable` 격자 범위 필터 **유지**.

---

### [5-3] ops > query — `skip_cells` 탐색 자료구조 (`n = 32`)

> **결론 (➖ 유지)**: **Sorted Binary Search (>8 cutoff)를 유지**합니다. 32개 제외 셀 테스트에서 `Flat Bitset O(1)`(6.43 ms)과 사실상 동등(6.45 ms)하면서 셀 수 비례 메모리 할당이 없고, `Linear`(+3.4%)와 `std::unordered_set`(+8.4%)을 앞섭니다.

#### 실험 목적 및 설계
`QueryConfig::skip_cells`에 32개 셀 ID를 지정(`--skip-cells-n 32`)한 `QueryRegion`에서 제외 셀 lookup 구조를 비교했습니다.
- **Baseline**: `size <= 8` Linear / 초과 시 정렬 + `std::binary_search`.
- **Always Linear Scan**: 임계값 없이 항상 선형 탐색.
- **Flat Bitset O(1)**: `std::vector<uint8_t>(cell_count)` 직접 인덱싱.
- **`std::unordered_set`**: 해시 셋 조회.

#### 실험 결과 데이터
| 계층 | 항목 | 비교군 (Variant) | 데이터셋 | Render Full (ms) | Render Mid 1T (ms) | Render Pan20 (ms) | Render Mid 8T (ms) | Box Query (ms) | 정합성 |
| :--- | :--- | :--- | :--- | ---: | ---: | ---: | ---: | ---: | :---: |
| `ops > query` | `5-3` `skip_cells` 탐색 자료구조 (`n = 32`) | **Baseline: Binary Search (n=32)** | `hier6_poly_cblock` | 629.0 | 32.64 | 423.1 | 6.39 | 6.45 | `PASS` |
| `ops > query` | `5-3` `skip_cells` 탐색 자료구조 (`n = 32`) | Always Linear Scan (n=32) | `hier6_poly_cblock` | 625.2 (-0.6%) | 33.24 (+1.8%) | 422.9 (-0.1%) | 6.41 (+0.2%) | 6.67 (+3.4%) 🔴 | `PASS` |
| `ops > query` | `5-3` `skip_cells` 탐색 자료구조 (`n = 32`) | Flat Bitset O(1) (n=32) | `hier6_poly_cblock` | 636.5 (+1.2%) | 32.08 (-1.7%) | 416.9 (-1.5%) | 6.52 (+2.0%) | 6.43 (-0.4%) | `PASS` |
| `ops > query` | `5-3` `skip_cells` 탐색 자료구조 (`n = 32`) | std::unordered_set (n=32) | `hier6_poly_cblock` | 627.4 (-0.3%) | 32.62 (-0.1%) | 421.3 (-0.4%) | 6.50 (+1.6%) | 7.00 (+8.4%) 🔴 | `PASS` |

#### 원인 분석 및 반영 권장안
- **원인 분석**: 32개 `uint32_t`는 128B(2캐시라인)에 완전히 들어가므로 5회 이진 비교가 L1 캐시 내에서 즉시 끝납니다. `std::unordered_set`은 버킷 포인터 추적 및 모듈러 해시 비용으로 가장 느립니다.
- **반영 권장안**: Sorted Binary Search (>8 cutoff) **유지**.

---

### [5-4] ops > render — 다중 레이어 렌더링 순회 (Single-Pass vs Layer-by-Layer)

> **결론 (➖ 유지)**: **Single-Pass Multi-Layer (`Cap = 262,144`)를 유지**합니다. Layer-by-Layer로 되돌리면 다중 레이어·깊은 계층의 `soc_l.prod`에서 **8T Render가 37.4 → 53.8 ms (+43.9%)** 크게 느려집니다.

#### 실험 목적 및 설계
모든 가시 레이어를 Z-order로 렌더링할 때, 계층 배치 R-Tree와 역변환을 **1회만 순회**해 가시 노드 리스트와 64-bit 레이어 비트마스크를 사전 수집한 뒤 레이어별로 재생하는 `TryRenderMultiLayerSinglePass`(Base)와, 레이어마다 계층을 반복 순회하는 `Force Layer-by-Layer`, 그리고 사전 수집 상한(`65536` / `262144` / `1048576`)을 3개 데이터셋에서 비교했습니다.

#### 실험 결과 데이터
| 계층 | 항목 | 비교군 (Variant) | 데이터셋 | Render Full (ms) | Render Mid 1T (ms) | Render Pan20 (ms) | Render Mid 8T (ms) | Box Query (ms) | 정합성 |
| :--- | :--- | :--- | :--- | ---: | ---: | ---: | ---: | ---: | :---: |
| `ops > render` | `5-4` 다중 레이어 렌더링 순회 (Single-Pass vs Layer-by-Layer) | **Baseline (Single-Pass Multi-Layer (`kMaxPrecollectNodes = 262,144`))** | `hier6_poly_cblock` | 636.5 | 32.30 | 420.1 | 6.51 | 6.07 | `BASE` |
| `ops > render` | `5-4` 다중 레이어 렌더링 순회 (Single-Pass vs Layer-by-Layer) | **Baseline (Single-Pass Multi-Layer (`kMaxPrecollectNodes = 262,144`))** | `soc_l.prod` | 5,489.2 | 236.41 | 5,550.9 | 37.42 | 42.31 | `BASE` |
| `ops > render` | `5-4` 다중 레이어 렌더링 순회 (Single-Pass vs Layer-by-Layer) | **Baseline (Single-Pass Multi-Layer (`kMaxPrecollectNodes = 262,144`))** | `opc_l.prod` | 87.6 | 12.57 | 251.5 | 8.43 | 5.74 | `BASE` |
| `ops > render` | `5-4` 다중 레이어 렌더링 순회 (Single-Pass vs Layer-by-Layer) | Force Layer-by-Layer (Disable Single-Pass) | `hier6_poly_cblock` | 637.6 (+0.2%) | 32.51 (+0.6%) | 419.7 (-0.1%) | 6.41 (-1.7%) | 6.50 (+7.0%) 🔴 | `PASS` |
| `ops > render` | `5-4` 다중 레이어 렌더링 순회 (Single-Pass vs Layer-by-Layer) | Force Layer-by-Layer (Disable Single-Pass) | `soc_l.prod` | 5,502.1 (+0.2%) | 209.18 (-11.5%) 🟢 | 4,932.6 (-11.1%) 🟢 | 53.83 (+43.9%) 🔴 | 44.23 (+4.6%) 🔴 | `PASS` |
| `ops > render` | `5-4` 다중 레이어 렌더링 순회 (Single-Pass vs Layer-by-Layer) | Force Layer-by-Layer (Disable Single-Pass) | `opc_l.prod` | 84.9 (-3.1%) 🟢 | 12.47 (-0.8%) | 250.2 (-0.5%) | 8.49 (+0.6%) | 5.83 (+1.6%) | `PASS` |
| `ops > render` | `5-4` 다중 레이어 렌더링 순회 (Single-Pass vs Layer-by-Layer) | Single-Pass Cap=65536 | `soc_l.prod` | 5,558.6 (+1.3%) | 213.65 (-9.6%) 🟢 | 5,044.1 (-9.1%) 🟢 | 37.52 (+0.3%) | 43.02 (+1.7%) | `PASS` |
| `ops > render` | `5-4` 다중 레이어 렌더링 순회 (Single-Pass vs Layer-by-Layer) | Single-Pass Cap=1048576 | `soc_l.prod` | 5,912.6 (+7.7%) 🔴 | 204.57 (-13.5%) 🟢 | 4,595.5 (-17.2%) 🟢 | 37.18 (-0.6%) | 42.96 (+1.5%) | `PASS` |

#### 원인 분석 및 반영 권장안
- **원인 분석**: 레이어가 L개일 때 Layer-by-Layer는 매 레이어마다 배치 R-Tree 조회, 행렬 곱셈, `to_root.Inverse()`를 L번 중복 수행합니다. Single-Pass는 계층 순회를 1회로 압축하고 64-bit 비트마스크로 해당 레이어가 없는 서브트리를 `next_sibling` 점프로 O(1) 건너뜁니다. Cap을 `1,048,576`으로 과도하게 키우면 Full 렌더 시 거대한 `VisNode` 벡터 할당 비용으로 `soc_l` Full이 +7.7% 느려져 현 `262,144`가 최적입니다.
- **반영 권장안**: Single-Pass Multi-Layer (`kMaxPrecollectNodes = 262,144`) **유지**.

---

### [5-5] ops > render — Overdraw PixelMask (Flat 1-bit vs Hierarchical 8×8 vs OFF)

> **결론 (⚖️ 트레이드오프)**: **실제 뷰어/GPU 렌더링에서는 Flat 1-bit PixelMask ON(`span=3`)이 필수**입니다. OFF 시 CPU 순회 시간은 줄지만 발행 도형이 **`hier6` 3.11배(6.77M→21.05M), `soc_l` 9.63배(12.1M→116.5M!)로 폭증**합니다. 2-Level 8×8 Tile Block Mask는 일반 폴리곤에서 이득 없이 +0.8~3.6% 오버헤드만 추가되어 기각합니다.

#### 실험 목적 및 설계
동일 스크린 픽셀에 겹쳐 그려지는 서브-픽셀 오버드로우를 제거하는 1-bit 픽셀 마스크의 4가지 변형을 `hier6_poly_cblock` 및 `soc_l.prod`에서 비교했습니다.
- **Baseline**: 평면 1-bit 비트맵(`kPixelMaskSmallBoxMaxSpan = 3`, ≤4×4 px 박스 검사).
- **PixelMask OFF (`--skip-covered 0`)**: 픽셀 중복 제거 비활성화.
- **2-Level Hierarchical 8×8 Tile Mask**: 8×8 픽셀 블록 단위 상위 요약 비트맵 추가.
- **`kPixelMaskSmallBoxMaxSpan = 1 / 7`**: 소형 박스 판정 픽셀 폭 조정.

#### 실험 결과 데이터
| 계층 | 항목 | 비교군 (Variant) | 데이터셋 | Render Full (ms) | Full Emitted | Render Mid 1T (ms) | Mid Emitted | Render Mid 8T (ms) | 정합성 |
| :--- | :--- | :--- | :--- | ---: | ---: | ---: | ---: | ---: | :---: |
| `ops > render` | `5-5` Overdraw PixelMask (Flat 1-bit vs Hierarchical 8×8 vs OFF) | **Baseline (Flat 1-bit PixelMask (`kPixelMaskSmallBoxMaxSpan = 3`))** | `hier6_poly_cblock` | 636.5 | 6,765,727 | 32.30 | 648,626 | 6.51 | `BASE` |
| `ops > render` | `5-5` Overdraw PixelMask (Flat 1-bit vs Hierarchical 8×8 vs OFF) | **Baseline (Flat 1-bit PixelMask (`kPixelMaskSmallBoxMaxSpan = 3`))** | `soc_l.prod` | 5,489.2 | 12,100,790 | 236.41 | 3,376,031 | 37.42 | `BASE` |
| `ops > render` | `5-5` Overdraw PixelMask (Flat 1-bit vs Hierarchical 8×8 vs OFF) | PixelMask OFF (--skip-covered 0) | `hier6_poly_cblock` | 367.8 (-42.2%) 🟢 | 21,045,269 (+211.1%) | 31.31 (-3.1%) 🟢 | 648,626 (+0.0%) | 6.00 (-7.8%) 🟢 | `PASS` |
| `ops > render` | `5-5` Overdraw PixelMask (Flat 1-bit vs Hierarchical 8×8 vs OFF) | 2-Level Hierarchical 8x8 Tile Mask | `hier6_poly_cblock` | 641.6 (+0.8%) | 6,765,727 (+0.0%) | 33.46 (+3.6%) 🔴 | 648,626 (+0.0%) | 6.47 (-0.7%) | `PASS` |
| `ops > render` | `5-5` Overdraw PixelMask (Flat 1-bit vs Hierarchical 8×8 vs OFF) | PixelMask OFF (--skip-covered 0) | `soc_l.prod` | 5,284.5 (-3.7%) 🟢 | 116,479,955 (+862.6%) | 188.00 (-20.5%) 🟢 | 3,882,236 (+15.0%) | 31.42 (-16.0%) 🟢 | `PASS` |
| `ops > render` | `5-5` Overdraw PixelMask (Flat 1-bit vs Hierarchical 8×8 vs OFF) | 2-Level Hierarchical 8x8 Tile Mask | `soc_l.prod` | 5,561.2 (+1.3%) | 12,100,790 (+0.0%) | 224.39 (-5.1%) 🟢 | 3,376,031 (+0.0%) | 37.25 (-0.4%) | `PASS` |
| `ops > render` | `5-5` Overdraw PixelMask (Flat 1-bit vs Hierarchical 8×8 vs OFF) | kPixelMaskSmallBoxMaxSpan=1 | `hier6_poly_cblock` | 608.7 (-4.4%) 🟢 | 11,518,489 (+70.2%) | 32.14 (-0.5%) | 648,626 (+0.0%) | 6.45 (-0.9%) | `PASS` |
| `ops > render` | `5-5` Overdraw PixelMask (Flat 1-bit vs Hierarchical 8×8 vs OFF) | kPixelMaskSmallBoxMaxSpan=7 | `hier6_poly_cblock` | 640.6 (+0.7%) | 6,747,623 (-0.3%) | 35.60 (+10.2%) 🔴 | 648,626 (+0.0%) | 9.61 (+47.6%) 🔴 | `PASS` |

#### 원인 분석 및 반영 권장안
- **원인 분석**: Full-chip 뷰에서는 수천만 개 미세 폴리곤이 동일 픽셀에 수십 번 중복 투영됩니다. Flat 1-bit 마스크는 `soc_l`에서 1.16억 개 도형을 1,210만 개로 90% 제거해 GPU 버텍스/래스터라이저 파이프라인을 보호합니다. 2-Level 8×8 블록 마스크는 대면적 솔리드 박스가 드문 일반 폴리곤 레이아웃에서 블록 풀 비트가 거의 켜지지 않아 매 도형마다 L2 체크 비용만 늘었습니다. `span=1`은 발행량이 1.7배 증가(6.77M→11.5M), `span=7`은 비트 루프 증가로 Mid +10.2% 악화되어 `span=3`이 최적입니다.
- **반영 권장안**: **⚖️ 트레이드오프** — 뷰어 기본값 Flat 1-bit ON(`span=3`) 유지, 헤드리스 CPU 카운팅용 `RenderConfig::skip_covered_pixels = false` 옵션 유지.

---

### [5-6] ops > render — Cluster LOD & Dense Array 축약

> **결론 (➖ 유지)**: **Cluster LOD 및 Dense Array 축약(`kMinDenseArrayInstances = 4`)을 모두 유지**합니다. 비활성화 시 `hier6` 8T Render가 **+153.3%**, `soc_l` Mid가 **+20.5%**, Dense Array 해제 시 `soc_l` 8T가 **+62.5%** 급락합니다.

#### 실험 목적 및 설계
R-Tree QNode 크기가 픽셀 임계 미만일 때 하위 순회를 생략하고 박스 1개로 치환하는 Cluster LOD와, 피치가 픽셀 미만인 규칙 배열을 단일 박스로 축약하는 Dense Array의 ON/OFF 및 최소 인스턴스 임계값(`2`, `4[Base]`, `16`)을 비교했습니다.

#### 실험 결과 데이터
| 계층 | 항목 | 비교군 (Variant) | 데이터셋 | Render Full (ms) | Full Emitted | Render Mid 1T (ms) | Mid Emitted | Render Mid 8T (ms) | 정합성 |
| :--- | :--- | :--- | :--- | ---: | ---: | ---: | ---: | ---: | :---: |
| `ops > render` | `5-6` Cluster LOD & Dense Array 축약 | **Baseline (Cluster LOD ON + Dense Array ON (`kMinDenseArrayInstances = 4`))** | `hier6_poly_cblock` | 636.5 | 6,765,727 | 32.30 | 648,626 | 6.51 | `BASE` |
| `ops > render` | `5-6` Cluster LOD & Dense Array 축약 | **Baseline (Cluster LOD ON + Dense Array ON (`kMinDenseArrayInstances = 4`))** | `soc_l.prod` | 5,489.2 | 12,100,790 | 236.41 | 3,376,031 | 37.42 | `BASE` |
| `ops > render` | `5-6` Cluster LOD & Dense Array 축약 | Cluster LOD OFF | `hier6_poly_cblock` | 610.2 (-4.1%) 🟢 | 6,765,727 (+0.0%) | 33.16 (+2.7%) | 648,626 (+0.0%) | 16.50 (+153.3%) 🔴 | `PASS` |
| `ops > render` | `5-6` Cluster LOD & Dense Array 축약 | Dense Array Collapse OFF | `hier6_poly_cblock` | 646.8 (+1.6%) | 6,765,727 (+0.0%) | 33.84 (+4.8%) 🔴 | 648,626 (+0.0%) | 16.67 (+156.0%) 🔴 | `PASS` |
| `ops > render` | `5-6` Cluster LOD & Dense Array 축약 | Cluster LOD OFF | `soc_l.prod` | 5,529.8 (+0.7%) | 12,100,790 (+0.0%) | 284.76 (+20.5%) 🔴 | 3,376,031 (+0.0%) | 37.60 (+0.5%) | `PASS` |
| `ops > render` | `5-6` Cluster LOD & Dense Array 축약 | Dense Array Collapse OFF | `soc_l.prod` | 5,633.9 (+2.6%) | 12,387,873 (+2.4%) | 221.60 (-6.3%) 🟢 | 3,376,031 (+0.0%) | 60.79 (+62.5%) 🔴 | `PASS` |
| `ops > render` | `5-6` Cluster LOD & Dense Array 축약 | kMinDenseArrayInstances=2 | `soc_l.prod` | 5,559.5 (+1.3%) | 12,100,790 (+0.0%) | 221.42 (-6.3%) 🟢 | 3,376,031 (+0.0%) | 75.81 (+102.6%) 🔴 | `PASS` |
| `ops > render` | `5-6` Cluster LOD & Dense Array 축약 | kMinDenseArrayInstances=16 | `soc_l.prod` | 5,557.1 (+1.2%) | 12,100,790 (+0.0%) | 222.57 (-5.9%) 🟢 | 3,376,031 (+0.0%) | 37.07 (-0.9%) | `PASS` |

#### 원인 분석 및 반영 권장안
- **원인 분석**: 중·광역 줌에서 수백만 개 미세 도형/배열을 일일이 디코드하는 대신 R-Tree 상위 노드 단위로 O(1) 조기 종료하여 프레임 시간을 2~3배 단축합니다. `kMinDenseArrayInstances = 2`는 소형 2~3배열까지 섣불리 검사해 `soc_l` 8T 오버헤드가 발생했고 `4`가 안정적입니다.
- **반영 권장안**: Cluster LOD + Dense Array (`kMinDenseArrayInstances = 4`) **유지**.

---

### [5-7] ops > render — 멀티스레드 렌더링 분할 방식 (8T Tile vs Layer-Parallel)

> **결론 (⚖️ 트레이드오프)**: **범용 기본값은 스레드 수와 1:1 매칭되는 `Tile 4×2`를 유지**합니다. `Layer-Parallel`은 레이어가 균등한 `hier6`에서 **-14.4%(6.51→5.57 ms)**로 최고지만, 소수 라우팅 레이어가 지배하는 `soc_l`에서는 Straggler 병목으로 **+18.1%(37.4→44.2 ms)** 느려집니다. 과도 타일 분할(`4×4`, `8×4`)은 양쪽 모두 크게 느려져 기각합니다.

#### 실험 목적 및 설계
8스레드 병렬 Mid-zoom 렌더링(`render_mid_8t_ms`)에서 작업 분할 전략 5종을 `hier6_poly_cblock`(14개 균등 레이어)과 `soc_l.prod`(편중 레이어)에서 비교했습니다.
- **Baseline**: `4×2` 스크린 타일(8타일 = 8스레드 1:1).
- **8T Layer-Parallel**: 전체 뷰포트 고정, 레이어 단위로 8스레드 분배.
- **Tile `4×4` (16 tiles) / Tile `8×4` (32 tiles)**: 세밀 타일 분할.
- **Tile `4×4` Center-Out**: 중앙 타일 우선 실행 순서.

#### 실험 결과 데이터
| 계층 | 항목 | 비교군 (Variant) | 데이터셋 | Render Full (ms) | Render Mid 1T (ms) | Render Pan20 (ms) | Render Mid 8T (ms) | Box Query (ms) | 정합성 |
| :--- | :--- | :--- | :--- | ---: | ---: | ---: | ---: | ---: | :---: |
| `ops > render` | `5-7` 멀티스레드 렌더링 분할 방식 (8T Tile vs Layer-Parallel) | **Baseline (8T Tile-Parallel `4×2` (8 tiles))** | `hier6_poly_cblock` | 636.5 | 32.30 | 420.1 | 6.51 | 6.07 | `BASE` |
| `ops > render` | `5-7` 멀티스레드 렌더링 분할 방식 (8T Tile vs Layer-Parallel) | **Baseline (8T Tile-Parallel `4×2` (8 tiles))** | `soc_l.prod` | 5,489.2 | 236.41 | 5,550.9 | 37.42 | 42.31 | `BASE` |
| `ops > render` | `5-7` 멀티스레드 렌더링 분할 방식 (8T Tile vs Layer-Parallel) | 8T Layer-Parallel | `hier6_poly_cblock` | 637.6 (+0.2%) | 33.39 (+3.4%) 🔴 | 428.4 (+2.0%) | 5.57 (-14.5%) 🟢 | 7.28 (+19.9%) 🔴 | `PASS` |
| `ops > render` | `5-7` 멀티스레드 렌더링 분할 방식 (8T Tile vs Layer-Parallel) | 8T Tile-Parallel 4x4 (16 tiles) | `hier6_poly_cblock` | 632.1 (-0.7%) | 32.16 (-0.4%) | 419.9 (-0.1%) | 6.79 (+4.2%) 🔴 | 6.64 (+9.4%) 🔴 | `PASS` |
| `ops > render` | `5-7` 멀티스레드 렌더링 분할 방식 (8T Tile vs Layer-Parallel) | 8T Tile-Parallel 8x4 (32 tiles) | `hier6_poly_cblock` | 628.6 (-1.2%) | 32.38 (+0.3%) | 420.6 (+0.1%) | 8.73 (+34.0%) 🔴 | 6.58 (+8.4%) 🔴 | `PASS` |
| `ops > render` | `5-7` 멀티스레드 렌더링 분할 방식 (8T Tile vs Layer-Parallel) | 8T Tile 4x4 Center-Out | `hier6_poly_cblock` | 634.8 (-0.3%) | 33.28 (+3.0%) 🔴 | 425.5 (+1.3%) | 7.03 (+7.9%) 🔴 | 6.76 (+11.3%) 🔴 | `PASS` |
| `ops > render` | `5-7` 멀티스레드 렌더링 분할 방식 (8T Tile vs Layer-Parallel) | 8T Layer-Parallel | `soc_l.prod` | 5,547.3 (+1.1%) | 221.69 (-6.2%) 🟢 | 5,227.2 (-5.8%) 🟢 | 44.18 (+18.1%) 🔴 | 42.97 (+1.6%) | `PASS` |
| `ops > render` | `5-7` 멀티스레드 렌더링 분할 방식 (8T Tile vs Layer-Parallel) | 8T Tile-Parallel 4x4 (16 tiles) | `soc_l.prod` | 5,593.0 (+1.9%) | 222.28 (-6.0%) 🟢 | 5,244.5 (-5.5%) 🟢 | 45.96 (+22.8%) 🔴 | 42.80 (+1.2%) | `PASS` |
| `ops > render` | `5-7` 멀티스레드 렌더링 분할 방식 (8T Tile vs Layer-Parallel) | 8T Tile-Parallel 8x4 (32 tiles) | `soc_l.prod` | 5,554.1 (+1.2%) | 222.17 (-6.0%) 🟢 | 5,237.5 (-5.6%) 🟢 | 59.75 (+59.7%) 🔴 | 45.01 (+6.4%) 🔴 | `PASS` |
| `ops > render` | `5-7` 멀티스레드 렌더링 분할 방식 (8T Tile vs Layer-Parallel) | 8T Tile 4x4 Center-Out | `soc_l.prod` | 5,519.4 (+0.5%) | 222.02 (-6.1%) 🟢 | 5,237.2 (-5.7%) 🟢 | 45.67 (+22.0%) 🔴 | 42.34 (+0.1%) | `PASS` |

#### 원인 분석 및 반영 권장안
- **원인 분석**: 타일을 스레드 수보다 많이 쪼개면(`4×4`, `8×4`) 타일마다 계층 R-Tree와 경계 걸침 도형을 중복 순회하여 `8×4`에서 `hier6 +34.0%`, `soc_l +59.7%` 오버헤드가 누적됩니다. `Layer-Parallel`은 경계 중복이 0이지만 레이어별 도형 편차가 큰 실전 SoC에서는 최대 레이어 1개가 전체 프레임 시간을 지배합니다.
- **반영 권장안**: **⚖️ 트레이드오프** — 기본 `Tile (N_tiles ≈ N_threads)` 유지, 레이어 균등 칩셋/선택적 레이어 캐싱 뷰어를 위해 `Layer-Parallel` 모드 옵션 제공 권장.

---

### [5-8] ops > pick — `QueryPoint` 피킹 가지치기 전략

> **결론 (🏆 채택)**: **`QueryPoint`의 0-radius 사전 패스(`[pt-1, pt+1]`)를 대구경(`tol > 2000`)에만 한정 게이트하는 방안을 채택**합니다. BBox 하한(+35.2% 방어)과 Max-Heap 동적 축소(+49.0% 방어)는 핵심 승자이나, 소구경 탐색에서 0-radius 프리패스는 불필요한 2중 R-Tree 순회를 유발해 제거 시 **-23.9% ~ -50.0%(2배 고속!)** 가속됩니다.

#### 실험 목적 및 설계
인터랙티브 마우스 피킹(`QueryPoint`, 50지점 × `tol=500 DBU`, `max_hits=16`)의 3가지 최적화 단계를 하나씩 끄며 기여도를 측정했습니다.
- **Disable 0-radius fast-path**: `[pt-1, pt+1]` 선행 프로브 생략.
- **Disable BBox lower-bound pruning**: 도형 BBox 제곱거리 > `tol_sq` 조기 기각 생략.
- **Collect-All Then Sort**: Max-Heap 기반 동적 `tol` 축소 생략.

#### 실험 결과 데이터
| 계층 | 항목 | 비교군 (Variant) | 데이터셋 | Point Query 50× (ms) | Box Query (ms) | Render Mid 1T (ms) | 정합성 |
| :--- | :--- | :--- | :--- | ---: | ---: | ---: | :---: |
| `ops > pick` | `5-8` `QueryPoint` 피킹 가지치기 전략 | **Baseline (0-radius 프리패스 + BBox 하한 + Max-Heap 동적 축소)** | `hier6_poly_cblock` | 1.462 | 6.07 | 32.30 | `BASE` |
| `ops > pick` | `5-8` `QueryPoint` 피킹 가지치기 전략 | Disable 0-radius fast-path | `hier6_poly_cblock` | 1.112 (-23.9%) 🟢 | 6.56 (+8.1%) 🔴 | 32.90 (+1.9%) | `PASS` |
| `ops > pick` | `5-8` `QueryPoint` 피킹 가지치기 전략 | Disable BBox lower-bound pruning | `hier6_poly_cblock` | 1.977 (+35.2%) 🔴 | 6.79 (+11.8%) 🔴 | 32.38 (+0.3%) | `PASS` |
| `ops > pick` | `5-8` `QueryPoint` 피킹 가지치기 전략 | Collect-All Then Sort (No Max-Heap Shrink) | `hier6_poly_cblock` | 2.179 (+49.0%) 🔴 | 6.29 (+3.6%) 🔴 | 33.34 (+3.2%) 🔴 | `PASS` |

#### 원인 분석 및 반영 권장안
- **원인 분석**: BBox 하한 가지치기를 끄면 모든 후보 도형을 정점 디코드해 +35.2% 느려지고, Max-Heap 동적 `tol` 축소를 끄면 먼 도형까지 계속 수집해 +49.0% 느려집니다. **그러나 0-radius 프리패스는 클릭 지점을 정확히 덮는 도형이 `max_hits`(16개) 미만이면 1차 순회 결과를 버리고 `[pt-tol, pt+tol]`을 처음부터 다시 순회(정확히 2배 작업!)하는 역효과**가 발생합니다. Section 3에서 `tol > 2000` 게이트 적용 결과 `hier6 -30.6%`, `soc_l -50.0%`, `opc_l -49.4%`로 모든 데이터셋에서 1.4~2.0배 가속이 검증되었습니다.
- **반영 권장안**: `src/ops/query.cpp`의 0-radius 프리패스 조건을 `if (tol > 2000 && max_hits > 0)`으로 수정 **🏆 채택** (Section 3 누적 빌드에 포함).

---
