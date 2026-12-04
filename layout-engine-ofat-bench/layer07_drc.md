# Layer 7. `ops > drc` — 에지 페어 가속기 · 위상 선택 필터링 · 타일링/Merge 범위

> [← 전체 개요 및 누적 검증(00_OVERVIEW_AND_SUMMARY.md)](00_OVERVIEW_AND_SUMMARY.md)

## 1. 핵심 결론 요약 (두괄식)

`ops > drc` 계층은 거리 규칙 검사(`CheckWidth`, `CheckSpace`)와 위상 선택(`CheckInteract`)의 공간 가속 및 타일링 전략을 검증했습니다. 총 3개 항목(5개 비교군) 실측 결과:
- **🏆 채택 (`7-3`)**: **Global Pre-Merge + Tiled Edge Check (`--tiled 1`)**이 **`CheckWidth -66.5%`, `CheckSpace -72.2%`, `CheckInteract -56.6%` [100% PASS]**의 폭발적 가속을 달성!
- **❌ 기각 (`7-3` 정합성 FAIL 실증)**: **Local Per-Tile Merge with Halo**는 15~20배 빠르지만(17.5 / 19.3 ms) 타일+Halo 경계 분할 차이로 `CheckWidth` 마커가 `1,540 != 1,539`(+1건) 불일치 → 정합성 게이트 **FAIL**로 기각!

| 계층 | 항목 | Baseline (기본값) | 최선 선택지 (Winner) | 핵심 성능 변화 | 최종 판정 |
| :--- | :--- | :--- | :--- | :--- | :---: |
| `ops > drc` | `7-1` 에지 페어 탐색 가속기 (`CheckWidth`/`CheckSpace`) | X-Sorted Linear Active Sweep | 2D Grid / Y-Bucket (소폭 -1.4~-2.1%) → 현 구조 유지 | 2D Grid Width -2.1% / Space -1.6%, Y-Bucket -1.3~-1.4% | **➖ 유지** |
| `ops > drc` | `7-2` 위상 선택(`CheckInteract`) 공간 프리필터 | X-Sorted B-Polygon 스캔 (`k=0`부터 `xmin > ab.xmax` 조기 종료) | X-Sorted Scan (Base) ≈ 2D Spatial Grid | 2D Grid `CheckInteract` +0.8% (216.4 vs 214.7 ms) | **➖ 유지** |
| `ops > drc` | `7-3` DRC 타일링 및 Merge 범위 (Global vs Local Per-Tile) | Global Pre-Merge + 1-Tile (`tiled = false`) | **Global Pre-Merge + Tiled Edge Check (`--tiled 1`)** | **Width -66.5%, Space -72.2%, Interact -56.6% [PASS]** · Local Merge **FAIL** | **🏆 채택** |

---

## 2. 항목별 상세 실험 설명 및 결과 데이터

### [7-1] ops > drc — 에지 페어 탐색 가속기 (`CheckWidth`/`CheckSpace`)

> **결론 (➖ 유지)**: 단일 타일 기준 Y-Bucket(-1.4%)과 2D Grid(-1.6~-2.1%)의 개선 폭이 작으므로 코드 복잡도 대비 실익이 큰 **`7-3` 멀티스레드 타일링(-66~-72%)에 집중하고 에지 스윕은 현 구조를 유지**합니다.

#### 실험 목적 및 설계
`RunEdgeCheck`에서 거리 `max_d` 이내의 후보 에지 쌍을 찾는 3가지 가속기를 비교했습니다.
- **Baseline**: X 정렬 후 `active` 리스트 선형 스윕.
- **Y-Bucketed Active Sweep**: X 스윕 + 활성 에지를 Y 구간 버킷으로 분할.
- **2D Spatial Grid Edge Index**: 균일 2D 공간 그리드(`gdim × gdim`) 구축 후 이웃 셀 조회.

#### 실험 결과 데이터
| 계층 | 항목 | 비교군 (Variant) | 데이터셋 | CheckWidth (ms) | CheckSpace (ms) | CheckInteract (ms) | 정합성 |
| :--- | :--- | :--- | :--- | ---: | ---: | ---: | :---: |
| `ops > drc` | `7-1` 에지 페어 탐색 가속기 (`CheckWidth`/`CheckSpace`) | **Baseline (X-Sorted Linear Active Sweep)** | `hier6_poly_cblock` | 271.5 | 401.3 | 214.7 | `BASE` |
| `ops > drc` | `7-1` 에지 페어 탐색 가속기 (`CheckWidth`/`CheckSpace`) | Y-Bucketed Active Sweep | `hier6_poly_cblock` | 267.9 (-1.3%) | 395.7 (-1.4%) | 216.2 (+0.7%) | `PASS` |
| `ops > drc` | `7-1` 에지 페어 탐색 가속기 (`CheckWidth`/`CheckSpace`) | 2D Spatial Grid Edge Index | `hier6_poly_cblock` | 265.7 (-2.1%) | 395.0 (-1.6%) | 227.7 (+6.1%) 🔴 | `PASS` |

#### 원인 분석 및 반영 권장안
- **원인 분석**: DRC 실행 시간의 대다수가 사전 전역 머지(`BooleanPolygonsToGroups`)와 단일 스레드 스윕·위반 마커 최종 머지에 분포되어 있으며, X-스윕의 `pad` 폭(250~300 DBU)이 작아 활성 에지 수 자체가 적기 때문에 Y-Bucket/Grid 전환 이득이 1~2%에 그칩니다.
- **반영 권장안**: 에지 페어 탐색은 현 X-Sorted Active Sweep **유지** (실제 병목은 `7-3` 타일링으로 해결).

---

### [7-2] ops > drc — 위상 선택(`CheckInteract`) 공간 프리필터

> **결론 (➖ 유지)**: 현 테스트 영역 규모에서는 **2D Spatial Grid 구축 비용과 조회 절감분이 상쇄(+0.8%)**되므로 기존 구조를 유지합니다(단, `7-3` Tiled 적용 시 `CheckInteract`도 **-56.6%** 가속됨).

#### 실험 목적 및 설계
`RunTopologicalSelect(CheckInteract)`에서 레이어 A 각 폴리곤과 겹치는 레이어 B 후보를 찾는 방식을 X-Sorted 스캔(Base) vs 2D Uniform Spatial Grid로 비교했습니다.

#### 실험 결과 데이터
| 계층 | 항목 | 비교군 (Variant) | 데이터셋 | CheckWidth (ms) | CheckSpace (ms) | CheckInteract (ms) | 정합성 |
| :--- | :--- | :--- | :--- | ---: | ---: | ---: | :---: |
| `ops > drc` | `7-2` 위상 선택(`CheckInteract`) 공간 프리필터 | **Baseline (X-Sorted B-Polygon 스캔 (`k=0`부터 `xmin > ab.xmax` 조기 종료))** | `hier6_poly_cblock` | 271.5 | 401.3 | 214.7 | `BASE` |
| `ops > drc` | `7-2` 위상 선택(`CheckInteract`) 공간 프리필터 | 2D Spatial Grid Index (CheckInteract) | `hier6_poly_cblock` | 270.7 (-0.3%) | 400.6 (-0.2%) | 216.4 (+0.8%) | `PASS` |

#### 원인 분석 및 반영 권장안
- **원인 분석**: `CheckInteract` 시간의 대부분이 양 레이어의 `CollectMergedWholePolygons` 및 후보 교차 Boolean 판별에 소요되어, BBox 필터링 교체만으로는 전체 시간 변동이 ±1% 이내입니다.
- **반영 권장안**: 현 구조 **유지** (`7-3` Tiled와 결합 시 2.3배 가속).

---

### [7-3] ops > drc — DRC 타일링 및 Merge 범위 (Global vs Local Per-Tile)

> **결론 (🏆 채택)**: **Global Pre-Merge + Tiled Edge Check (`--tiled 1`)를 채택**합니다(**Width 3.0×, Space 3.6×, Interact 2.3× 가속, 100% PASS**). 반면 **Local Per-Tile Merge with Halo**는 15~20배 빠르나 타일 경계 폴리곤 분할 불일치로 **정합성 `FAIL`(1,540 != 1,539)**이 발생해 **❌ 기각**합니다.

#### 실험 목적 및 설계
DRC 실행 시 폴리곤 병합(Merge) 범위와 에지 검사 타일 병렬화를 3가지로 비교했습니다.
- **Baseline**: 전역 Merge 1회 후 단일 타일에서 에지 스윕.
- **Global Pre-Merge + Tiled Edge Check (`--tiled 1`)**: 전역 Merge 1회로 `poly_id`/`ring_id` 위상을 전역 불변으로 확정한 뒤, 타일별로 에지 검사를 12스레드 병렬 실행.
- **Local Per-Tile Merge with Halo (`--tiled 1`)**: 전역 Merge를 없애고 각 타일이 Halo 영역을 독립 수집·병합·검사.

#### 실험 결과 데이터
| 계층 | 항목 | 비교군 (Variant) | 데이터셋 | CheckWidth (ms) | CheckSpace (ms) | CheckInteract (ms) | 정합성 |
| :--- | :--- | :--- | :--- | ---: | ---: | ---: | :---: |
| `ops > drc` | `7-3` DRC 타일링 및 Merge 범위 (Global vs Local Per-Tile) | **Baseline (Global Pre-Merge + 1-Tile (`tiled = false`))** | `hier6_poly_cblock` | 271.5 | 401.3 | 214.7 | `BASE` |
| `ops > drc` | `7-3` DRC 타일링 및 Merge 범위 (Global vs Local Per-Tile) | Global Pre-Merge + Tiled Edge Check (--tiled 1) | `hier6_poly_cblock` | 91.1 (-66.5%) 🟢 | 111.7 (-72.2%) 🟢 | 93.2 (-56.6%) 🟢 | `PASS` |
| `ops > drc` | `7-3` DRC 타일링 및 Merge 범위 (Global vs Local Per-Tile) | Local Per-Tile Merge with Halo (--tiled 1) | `hier6_poly_cblock` | 17.5 (-93.6%) 🟢 | 19.3 (-95.2%) 🟢 | 96.3 (-55.1%) 🟢 | `FAIL(digest_drc_width_cnt:1540!=1539)` |

#### 원인 분석 및 반영 권장안
- **원인 분석**: Global Pre-Merge + Tiled는 병합된 전역 에지를 12개 워커가 타일 단위로 병렬 검사해 3~3.6배 빨라지면서도 마커 개수가 단 1건의 오차 없이 100% 일치합니다. 반면 Local Per-Tile Merge는 Halo 경계에 걸친 긴 폴리곤이 인접 타일에서 상이하게 잘리면서 `poly_id` 동일/이종 판정 및 경계 코너 마커가 1건 달라져(`1540 != 1539`) DRC 정밀도 요구사항을 위반했습니다.
- **반영 권장안**: **🏆 채택** — 멀티스레드 DRC 시 Global Pre-Merge + Tiled Edge Check 자동 활성화 (Section 3 누적 빌드에 포함). Local Per-Tile Merge는 정합성 사유로 **❌ 기각**.

---
