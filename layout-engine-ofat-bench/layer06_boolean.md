# Layer 6. `ops > boolean` — 엔진 백엔드 · 클러스터링 · Noding · 자기교차 · 타일링 · BooleanHier

> [← 전체 개요 및 누적 검증(00_OVERVIEW_AND_SUMMARY.md)](00_OVERVIEW_AND_SUMMARY.md)

## 1. 핵심 결론 요약 (두괄식)

`ops > boolean` 계층은 2순위 목표인 기하 Boolean 연산(`BooleanFlat OR/AND` 및 `BooleanHier OR`)의 백엔드, 가속 자료구조, 타일링 병렬화를 다룹니다. 총 6개 항목(25개 비교군) 실측 결과:
- **🏆 채택 (`6-5`)**: **Grid2D 타일링 + `kTilesPerWorker = 8`**로 `BooleanFlat OR` **-42.8%(238.1→136.2 ms)**, `AND` **-29.8%(559.3→392.6 ms)** [100% PASS]!
- **🏆 채택 (`6-3`)**: Planar Noding `kTallSpan = 16 → 32`로 Planar Boolean **-3.2% ~ -4.0%** 개선.
- **자체 엔진 우월성 입증 (`6-1`)**: 자체 Auto(Manhattan + Planar) 엔진이 **`Boost.Polygon`(`int32` + hole 보정 PASS) 대비 OR 36.8% 고속**이며, `int64` 좌표 오버플로우 문제도 없음 (`Clipper2`는 미설치 `N/A`).

| 계층 | 항목 | Baseline (기본값) | 최선 선택지 (Winner) | 핵심 성능 변화 | 최종 판정 |
| :--- | :--- | :--- | :--- | :--- | :---: |
| `ops > boolean` | `6-1` 핵심 Boolean 엔진 백엔드 (Auto vs Planar vs Boost.Polygon) | Auto (Manhattan 1-pass + Planar Arrangement) | Auto Native Engine (Base) [Clipper2 = N/A] | Planar +2.8%, **Boost.Polygon(int32) +36.8% 느림** (`int64`는 오버플로우) | **➖ 유지** |
| `ops > boolean` | `6-2` 연결 성분(Connected Component) 클러스터링 | DSU + Y-Bucket (`kLinearClusterCutoff = 256`) | DSU + Y-Bucket `256` (Base) | No Clustering AND +5.8%, Linear-Only AND +2.4% | **➖ 유지** |
| `ops > boolean` | `6-3` Planar Noding 가속기 (Y-Bucket cutoff & `kTallSpan`) | Y-Bucket (`kLinearNodeCutoff = 96`, `kTallSpan = 16`) | **Y-Bucket (`cutoff = 96`, `kTallSpan = 32`)** | **`kTallSpan=32` Planar OR -3.2%, AND -4.0%** · No Y-Bucket **OR +172%!** | **🏆 채택** |
| `ops > boolean` | `6-4` 자기교차 검출 Sweep 임계값 (`kSelfIntersectSweepCutoff`) | `kSelfIntersectSweepCutoff = 48` | `cutoff = 48` (Base) | `16`/`128`/`inf` 모두 OR·AND ±2% 이내 (소형 정점 다각형 위주) | **➖ 유지** |
| `ops > boolean` | `6-5` Boolean 타일링 전략 (Auto vs Grid2D vs Strip vs `kTilesPerWorker`) | Auto-Tile (`16,384`, `tiled = false`, `kTilesPerWorker = 4`) | **Grid2D Tiled + `kTilesPerWorker = 8`** | **OR -42.8% (136.2 ms), AND -29.8% (392.6 ms)** · Auto OFF **OR +470%!** | **🏆 채택** |
| `ops > boolean` | `6-6` `BooleanHier` 외부 상호작용 박스 한도 (`kMaxExtBoxes`) | `kMaxExtBoxes = 64` | `kMaxExtBoxes = 64` (Base) | `16` +2.1%, `256` +5.5%, `1024` +3.5% 모두 악화 | **➖ 유지** |

---

## 2. 항목별 상세 실험 설명 및 결과 데이터

### [6-1] ops > boolean — 핵심 Boolean 엔진 백엔드 (Auto vs Planar vs Boost.Polygon)

> **결론 (➖ 유지)**: **자체 Auto(Manhattan + Planar Arrangement) 백엔드를 유지**합니다. `Boost.Polygon`은 hole winding 보정 및 `int32` 축소 후 정합성 PASS 시에도 자체 엔진보다 **OR 기준 +36.8%(325.6 vs 238.1 ms) 느리며**, `int64` 좌표에서 GMP 없이 128-bit 판별식 오버플로우 결함이 확인되었습니다 (`Clipper2`는 미설치 `N/A`).

#### 실험 목적 및 설계
동일한 컴포넌트 분할·스레드풀 프레임워크(`BooleanComponentToGroups`) 아래 핵심 Boolean 커널만 교체하여 비교했습니다.
- **Baseline (Auto)**: 컴포넌트가 직교 폴리곤이면 1-pass Manhattan Scanline, 비직교 포함 시 Exact `__int128` Planar Arrangement 자동 선택.
- **Force Planar Arrangement (`--manhattan 0`)**: Manhattan 고속 경로 비활성화.
- **Boost.Polygon (`polygon_set_data<int32>`)**: 시스템 `/usr/include/boost/polygon/polygon.hpp` 연동(초기 `int64` 및 hole 미구분 테스트에서 오버플로우/hole 반전 검출 후 `int32` + `SignedArea2 < 0` hole 전달로 공정 PASS 측정).
- **Clipper2**: 시스템 미설치 → `N/A (외부 의존성)`.

#### 실험 결과 데이터
| 계층 | 항목 | 비교군 (Variant) | 데이터셋 | Boolean Flat OR (ms) | Boolean Flat AND (ms) | 정합성 |
| :--- | :--- | :--- | :--- | ---: | ---: | :---: |
| `ops > boolean` | `6-1` 핵심 Boolean 엔진 백엔드 (Auto vs Planar vs Boost.Polygon) | **Baseline (Auto (Manhattan 1-pass + Planar Arrangement))** | `hier6_poly_cblock` | 238.1 | 559.3 | `BASE` |
| `ops > boolean` | `6-1` 핵심 Boolean 엔진 백엔드 (Auto vs Planar vs Boost.Polygon) | Force Planar Arrangement (--manhattan 0) | `hier6_poly_cblock` | 244.7 (+2.8%) | 569.8 (+1.9%) | `PASS` |
| `ops > boolean` | `6-1` 핵심 Boolean 엔진 백엔드 (Auto vs Planar vs Boost.Polygon) | Boost.Polygon (polygon_set_data<int32>) | `hier6_poly_cblock` | 325.6 (+36.8%) 🔴 | 1,012.2 (+81.0%) 🔴 | `PASS` |

#### 원인 분석 및 반영 권장안
- **원인 분석**: 자체 엔진은 `__int128` 정확 산술로 64-bit 전체 좌표 영역을 오버플로우 없이 직접 처리하고 Manhattan 컴포넌트는 1-pass 스캔라인으로 가속합니다. `Boost.Polygon`은 외부 자료구조 변환 비용(복사 + `polygon_with_holes` 추출)과 일반 스냅라운딩 오버헤드로 OR이 36.8% 느립니다.
- **반영 권장안**: 자체 Auto(Manhattan + Planar) 백엔드 **유지**.

---

### [6-2] ops > boolean — 연결 성분(Connected Component) 클러스터링

> **결론 (➖ 유지)**: **DSU + Y-Bucket (`cutoff = 256`) 클러스터링을 유지**합니다. 클러스터링을 끄면(단일 컴포넌트 강제) 컴포넌트 간 멀티스레드 병렬성을 잃어 `AND +5.8%`, `OR +4.4%` 느려집니다.

#### 실험 목적 및 설계
Boolean 입력 폴리곤들의 BBox 교차 그래프를 연결 성분(Component)으로 분리하는 `ClusterBoxes` 전략을 비교했습니다.
- **Baseline**: `N <= 256` 선형 스윕 / 초과 시 Y-Bucket DSU 클러스터링.
- **No Clustering**: 모든 도형을 1개 단일 컴포넌트로 강제.
- **`kLinearClusterCutoff = 64 / 1024 / inf(Linear-Only)`**: Y-Bucket 전환 임계값 스윕.

#### 실험 결과 데이터
| 계층 | 항목 | 비교군 (Variant) | 데이터셋 | Boolean Flat OR (ms) | Boolean Flat AND (ms) | 정합성 |
| :--- | :--- | :--- | :--- | ---: | ---: | :---: |
| `ops > boolean` | `6-2` 연결 성분(Connected Component) 클러스터링 | **Baseline (DSU + Y-Bucket (`kLinearClusterCutoff = 256`))** | `hier6_poly_cblock` | 238.1 | 559.3 | `BASE` |
| `ops > boolean` | `6-2` 연결 성분(Connected Component) 클러스터링 | No Clustering (Single Component) | `hier6_poly_cblock` | 248.5 (+4.4%) 🔴 | 592.0 (+5.8%) 🔴 | `PASS` |
| `ops > boolean` | `6-2` 연결 성분(Connected Component) 클러스터링 | kLinearClusterCutoff=64 | `hier6_poly_cblock` | 237.4 (-0.3%) | 564.8 (+1.0%) | `PASS` |
| `ops > boolean` | `6-2` 연결 성분(Connected Component) 클러스터링 | kLinearClusterCutoff=1024 | `hier6_poly_cblock` | 249.8 (+4.9%) 🔴 | 567.0 (+1.4%) | `PASS` |
| `ops > boolean` | `6-2` 연결 성분(Connected Component) 클러스터링 | Linear-Only Cluster (No Y-Bucket) | `hier6_poly_cblock` | 244.6 (+2.7%) | 573.0 (+2.4%) | `PASS` |

#### 원인 분석 및 반영 권장안
- **원인 분석**: 서로 떨어져 있는 독립 도형 클러스터를 DSU로 분리하면 각 컴포넌트를 12개 워커에 Lock-Free로 병렬 배정할 수 있습니다. `256` 임계값이 소형·대형 모두에서 균형 잡혀 있습니다.
- **반영 권장안**: DSU + Y-Bucket (`kLinearClusterCutoff = 256`) **유지**.

---

### [6-3] ops > boolean — Planar Noding 가속기 (Y-Bucket cutoff & `kTallSpan`)

> **결론 (🏆 채택)**: **Planar Noding `kTallSpan`을 `16 → 32`로 상향 채택**합니다(`--manhattan 0` Planar 기준 OR -3.2%, AND -4.0%). 또한 Y-Bucket 자체를 끄면(Linear-Only) **OR +172.2%(244.7→666.1 ms), AND +77.6%(569.8→1,011.6 ms) 폭증**해 Y-Bucket 가속기의 결정적 효과가 입증되었습니다.

#### 실험 목적 및 설계
비직교/일반 폴리곤의 세그먼트 교차점 분할(Noding) 단계(`--manhattan 0`으로 Planar 경로 강제)에서 Y-Bucket 전환 임계값(`32`, `96[Base]`, `256`, `inf`)과 수직 장세그먼트를 별도 `tall` 리스트로 빼는 기준(`kTallSpan = 8, 16[Base], 32`)을 비교했습니다.

#### 실험 결과 데이터
| 계층 | 항목 | 비교군 (Variant) | 데이터셋 | Boolean Flat OR (ms) | Boolean Flat AND (ms) | 정합성 |
| :--- | :--- | :--- | :--- | ---: | ---: | :---: |
| `ops > boolean` | `6-3` Planar Noding 가속기 (Y-Bucket cutoff & `kTallSpan`) | **Baseline (Force Planar Arrangement (--manhattan 0))** | `hier6_poly_cblock` | 244.7 | 569.8 | `PASS` |
| `ops > boolean` | `6-3` Planar Noding 가속기 (Y-Bucket cutoff & `kTallSpan`) | Planar Noding cutoff=32 | `hier6_poly_cblock` | 239.2 (-2.3%) | 565.1 (-0.8%) | `PASS` |
| `ops > boolean` | `6-3` Planar Noding 가속기 (Y-Bucket cutoff & `kTallSpan`) | Planar Noding cutoff=256 | `hier6_poly_cblock` | 242.6 (-0.9%) | 592.1 (+3.9%) 🔴 | `PASS` |
| `ops > boolean` | `6-3` Planar Noding 가속기 (Y-Bucket cutoff & `kTallSpan`) | Planar Noding Linear-Only (No Y-Bucket) | `hier6_poly_cblock` | 666.1 (+172.2%) 🔴 | 1,011.6 (+77.5%) 🔴 | `PASS` |
| `ops > boolean` | `6-3` Planar Noding 가속기 (Y-Bucket cutoff & `kTallSpan`) | Planar Noding kTallSpan=8 | `hier6_poly_cblock` | 242.7 (-0.8%) | 562.8 (-1.2%) | `PASS` |
| `ops > boolean` | `6-3` Planar Noding 가속기 (Y-Bucket cutoff & `kTallSpan`) | Planar Noding kTallSpan=32 | `hier6_poly_cblock` | 237.0 (-3.2%) 🟢 | 547.1 (-4.0%) 🟢 | `PASS` |

#### 원인 분석 및 반영 권장안
- **원인 분석**: Linear-Only 스윕은 활성 세그먼트 수 A에 대해 O(N·A) 비교를 수행해 2.7배 느려집니다. Y-Bucket에서 `kTallSpan = 16`은 약간 긴 수직 에지들이 `tall` 전역 리스트로 과도하게 몰려 모든 세그먼트와 중복 비교되는데, `32`로 완화하면 해당 에지들이 국소 Y-bin 안에 머물러 불필요한 전역 비교가 줄어듭니다.
- **반영 권장안**: `src/ops/boolean.cpp`의 `kTallSpan = 32` 반영 **🏆 채택** (Section 3 누적 빌드에 포함).

---

### [6-4] ops > boolean — 자기교차 검출 Sweep 임계값 (`kSelfIntersectSweepCutoff`)

> **결론 (➖ 유지)**: **`kSelfIntersectSweepCutoff = 48`을 유지**합니다. 일반 IC 폴리곤은 정점 수가 4~24개 수준이라 16~inf 구간 성능 차이는 ±2% 이내이며, 거대 정점(수백~수천 정점) 폴리곤의 O(n²) 폭발을 안전하게 방어하는 `48`이 이상적입니다.

#### 실험 목적 및 설계
`PolygonHasSelfIntersection`이 단순 O(n²) 쌍별 검사에서 O(n log n) 스윕으로 전환하는 정점 수 임계값(`16`, `48[Base]`, `128`, `inf`)을 비교했습니다.

#### 실험 결과 데이터
| 계층 | 항목 | 비교군 (Variant) | 데이터셋 | Boolean Flat OR (ms) | Boolean Flat AND (ms) | 정합성 |
| :--- | :--- | :--- | :--- | ---: | ---: | :---: |
| `ops > boolean` | `6-4` 자기교차 검출 Sweep 임계값 (`kSelfIntersectSweepCutoff`) | **Baseline (`kSelfIntersectSweepCutoff = 48`)** | `hier6_poly_cblock` | 238.1 | 559.3 | `BASE` |
| `ops > boolean` | `6-4` 자기교차 검출 Sweep 임계값 (`kSelfIntersectSweepCutoff`) | kSelfIntersectSweepCutoff=16 | `hier6_poly_cblock` | 240.2 (+0.9%) | 549.8 (-1.7%) | `PASS` |
| `ops > boolean` | `6-4` 자기교차 검출 Sweep 임계값 (`kSelfIntersectSweepCutoff`) | kSelfIntersectSweepCutoff=128 | `hier6_poly_cblock` | 242.0 (+1.6%) | 561.3 (+0.4%) | `PASS` |
| `ops > boolean` | `6-4` 자기교차 검출 Sweep 임계값 (`kSelfIntersectSweepCutoff`) | kSelfIntersectSweepCutoff=inf (Always O(n^2)) | `hier6_poly_cblock` | 244.8 (+2.8%) | 547.0 (-2.2%) | `PASS` |

#### 원인 분석 및 반영 권장안
- **원인 분석**: 정점이 48개 이하인 다각형은 O(n²) 루프가 레지스터 상에서 순식간에 끝나고, 48개 초과 다각형(예: 대형 메쉬/OPC 링)에서는 정렬 기반 스윕이 최악 복잡도를 방어합니다.
- **반영 권장안**: `kSelfIntersectSweepCutoff = 48` **유지**.

---

### [6-5] ops > boolean — Boolean 타일링 전략 (Auto vs Grid2D vs Strip vs `kTilesPerWorker`)

> **결론 (🏆 채택)**: **멀티스레드 대규모 `BooleanFlat`에서 Grid2D 타일링 + `kTilesPerWorker = 8`을 채택**합니다. Baseline 대비 **`OR -42.8%`(238.1→136.2 ms), `AND -29.8%`(559.3→392.6 ms) [100% PASS]**를 달성했습니다. 반대로 Auto-Tile을 끄면 **`OR +470%`(1,356.7 ms)**로 붕괴합니다.

#### 실험 목적 및 설계
대규모 컴포넌트/영역을 멀티스레드로 분할 처리하는 타일링 전략 8종을 비교했습니다.
- **Baseline**: `tiled = false`, 거대 단일 컴포넌트(≥16,384 도형)만 1D 분위수 스트립 Auto-Tiling.
- **Auto-Tile OFF (`--auto-tile 0`)**: 모든 타일링 비활성화.
- **Explicit Grid2D (`--tiled 1`) / Strip Horizontal / Strip Vertical**: 2D 격자 vs 수평/수직 1D 스트립 분할.
- **Grid2D `kTilesPerWorker = 2 / 8`**: 워커당 목표 타일 수 조정.
- **`auto_tile_threshold = 4096 / 65536`**: 자동 타일링 발동 임계값 변경.

#### 실험 결과 데이터
| 계층 | 항목 | 비교군 (Variant) | 데이터셋 | Boolean Flat OR (ms) | Boolean Flat AND (ms) | 정합성 |
| :--- | :--- | :--- | :--- | ---: | ---: | :---: |
| `ops > boolean` | `6-5` Boolean 타일링 전략 (Auto vs Grid2D vs Strip vs `kTilesPerWorker`) | **Baseline (Auto-Tile (`16,384`, `tiled = false`, `kTilesPerWorker = 4`))** | `hier6_poly_cblock` | 238.1 | 559.3 | `BASE` |
| `ops > boolean` | `6-5` Boolean 타일링 전략 (Auto vs Grid2D vs Strip vs `kTilesPerWorker`) | Auto-Tile OFF (--auto-tile 0) | `hier6_poly_cblock` | 1,356.7 (+469.8%) 🔴 | 1,629.7 (+191.4%) 🔴 | `PASS` |
| `ops > boolean` | `6-5` Boolean 타일링 전략 (Auto vs Grid2D vs Strip vs `kTilesPerWorker`) | Explicit Grid2D Tiled (--tiled 1) | `hier6_poly_cblock` | 140.6 (-40.9%) 🟢 | 391.4 (-30.0%) 🟢 | `PASS` |
| `ops > boolean` | `6-5` Boolean 타일링 전략 (Auto vs Grid2D vs Strip vs `kTilesPerWorker`) | Strip Horizontal Tiled (--tiled 1) | `hier6_poly_cblock` | 153.0 (-35.7%) 🟢 | 403.5 (-27.9%) 🟢 | `PASS` |
| `ops > boolean` | `6-5` Boolean 타일링 전략 (Auto vs Grid2D vs Strip vs `kTilesPerWorker`) | Strip Vertical Tiled (--tiled 1) | `hier6_poly_cblock` | 187.3 (-21.3%) 🟢 | 421.0 (-24.7%) 🟢 | `PASS` |
| `ops > boolean` | `6-5` Boolean 타일링 전략 (Auto vs Grid2D vs Strip vs `kTilesPerWorker`) | Grid2D kTilesPerWorker=2 | `hier6_poly_cblock` | 158.3 (-33.5%) 🟢 | 408.1 (-27.0%) 🟢 | `PASS` |
| `ops > boolean` | `6-5` Boolean 타일링 전략 (Auto vs Grid2D vs Strip vs `kTilesPerWorker`) | Grid2D kTilesPerWorker=8 | `hier6_poly_cblock` | 136.2 (-42.8%) 🟢 | 392.6 (-29.8%) 🟢 | `PASS` |
| `ops > boolean` | `6-5` Boolean 타일링 전략 (Auto vs Grid2D vs Strip vs `kTilesPerWorker`) | auto_tile_threshold=4096 | `hier6_poly_cblock` | 250.7 (+5.3%) 🔴 | 569.0 (+1.7%) | `PASS` |
| `ops > boolean` | `6-5` Boolean 타일링 전략 (Auto vs Grid2D vs Strip vs `kTilesPerWorker`) | auto_tile_threshold=65536 | `hier6_poly_cblock` | 1,331.2 (+459.1%) 🔴 | 1,606.9 (+187.3%) 🔴 | `PASS` |

#### 원인 분석 및 반영 권장안
- **원인 분석**: Grid2D 타일링은 도형 수집(QueryRegion) 단계부터 타일별로 병렬화하고 각 타일의 Noding/Scanline 작업 크기를 1/(8×W)로 줄여 L2/L3 캐시 히트율과 로드 밸런싱을 극대화합니다. 1D Strip(H/V)은 한쪽 축으로 긴 레일이 모든 스트립을 관통해 Grid2D보다 느립니다. `auto_tile_threshold = 65536`은 타일링이 미발동되어 Auto OFF와 동일하게 1.33초로 급락합니다.
- **반영 권장안**: **🏆 채택** — `kTilesPerWorker = 8` 및 대규모 `BooleanFlat` 멀티스레드 시 Grid2D 타일링 자동 활성화 (단, Section 3에서 확인된 대로 `BooleanHier` 내부 소규모 셀 호출은 제외 게이트 필수).

---

### [6-6] ops > boolean — `BooleanHier` 외부 상호작용 박스 한도 (`kMaxExtBoxes`)

> **결론 (➖ 유지)**: **`kMaxExtBoxes = 64`를 유지**합니다. 16(+2.1%), 256(+5.5%), 1024(+3.5%) 모두 Baseline(12,096.5 ms)보다 느려 현 기본값이 최적점입니다.

#### 실험 목적 및 설계
계층 Boolean(`BooleanHier`)에서 상위/이웃 셀과 겹치는 외부 간섭 영역(`ext_boxes`)이 셀당 몇 개를 넘을 때 단일 Union 박스로 병합할지 결정하는 `kMaxExtBoxes`를 `16`, `64(Base)`, `256`, `1024`로 비교했습니다.

#### 실험 결과 데이터
| 계층 | 항목 | 비교군 (Variant) | 데이터셋 | Boolean Hier OR (ms) | 정합성 |
| :--- | :--- | :--- | :--- | ---: | :---: |
| `ops > boolean` | `6-6` `BooleanHier` 외부 상호작용 박스 한도 (`kMaxExtBoxes`) | **Baseline (`kMaxExtBoxes = 64`)** | `hier6_poly_cblock` | 12,096.5 | `BASE` |
| `ops > boolean` | `6-6` `BooleanHier` 외부 상호작용 박스 한도 (`kMaxExtBoxes`) | kMaxExtBoxes=16 | `hier6_poly_cblock` | 12,346.4 (+2.1%) | `PASS` |
| `ops > boolean` | `6-6` `BooleanHier` 외부 상호작용 박스 한도 (`kMaxExtBoxes`) | kMaxExtBoxes=256 | `hier6_poly_cblock` | 12,761.4 (+5.5%) 🔴 | `PASS` |
| `ops > boolean` | `6-6` `BooleanHier` 외부 상호작용 박스 한도 (`kMaxExtBoxes`) | kMaxExtBoxes=1024 | `hier6_poly_cblock` | 12,518.7 (+3.5%) 🔴 | `PASS` |

#### 원인 분석 및 반영 권장안
- **원인 분석**: `16`은 너무 이르게 박스를 합쳐 불필요하게 많은 내부 도형을 상위로 끌어올리고(promote), `256`/`1024`는 각 도형마다 수백 개 외부 박스와 교차 검사하는 비용이 증가합니다. `64`가 정밀도와 검사 비용의 정확히 최적 균형점입니다.
- **반영 권장안**: `kMaxExtBoxes = 64` **유지**.

---
