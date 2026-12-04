# Layer 4. `geom` — Path BBox · Box Clipping · Curve/Circle 테셀레이션

> [← 전체 개요 및 누적 검증(00_OVERVIEW_AND_SUMMARY.md)](00_OVERVIEW_AND_SUMMARY.md)

## 1. 핵심 결론 요약 (두괄식)

`geom` 계층은 기하 기본 연산(Path 윤곽 BBox 계산, 폴리곤 사각 클리핑, 원·Bezier Multigon 테셀레이션)을 담당합니다. 총 3개 항목(10개 비교군)을 측정한 결과:
- **`4-1` Path BBox**: Path 비중 77%인 `soc_l.prod`에서 보수적 팽창 BBox가 **Open -9.2%(139.8→126.9 ms)** 개선(45° 사선 오차 트레이드오프 → **⚖️ 트레이드오프**).
- **`4-2` Box Clipping**: **Sutherland-Hodgman**이 Exact Boolean Clip 대비 `opc_l.prod`에서 **10.65배 고속**(37.7 vs 401.9 ms), 면적 99.9997% 일치 (**➖ 유지**).
- **`4-3` Curve/Circle**: Polygon 99% 주 데이터셋에서는 영향 < 0.1%, 보조 세트(`mini_curves_paths.oas`)에서 Coarse 설정 시 43× 고속 (**⚖️ 트레이드오프**).

| 계층 | 항목 | Baseline (기본값) | 최선 선택지 (Winner) | 핵심 성능 변화 | 최종 판정 |
| :--- | :--- | :--- | :--- | :--- | :---: |
| `geom > path` | `4-1` Path BBox 계산 (정밀 스트리밍 윤곽 vs 보수적 팽창) | 정밀 스트리밍 마이터 윤곽 (`RawPathOutlineBox`) | 정밀 윤곽 (기본) / 보수적 팽창 (Path 위주 고속 Open) | `soc_l`(Path 77%) **Open -9.2%, Mid -6.1%** · `hier6`(Poly 99%) +5.3% | **⚖️ 트레이드오프** |
| `geom > clip` | `4-2` Box Clipping 알고리즘 (Sutherland-Hodgman vs Exact Boolean) | Sutherland-Hodgman (`ClipPointArrayToBox`) | Sutherland-Hodgman (Base) | `hier6` **1.20×**, `opc_l` **10.65× 고속** (면적 99.9997% 일치) | **➖ 유지** |
| `geom > curve/circle` | `4-3` 원·Bezier 곡선 테셀레이션 정밀도 (보조 미니 세트) | Fixed `circle=32`, 기본 `curve_tolerance` | 렌더링 Coarse/Adaptive · 정밀 연산 Default | 보조 세트 Coarse **43× 고속**(정점 -98.4%), Polygon 주 세트 영향 <0.1% | **⚖️ 트레이드오프** |

---

## 2. 항목별 상세 실험 설명 및 결과 데이터

### [4-1] geom > path — Path BBox 계산 (정밀 스트리밍 윤곽 vs 보수적 팽창)

> **결론 (⚖️ 트레이드오프)**: 정확한 `TotalBox` 보장을 위해 기본값은 **정밀 스트리밍 윤곽(`RawPathOutlineBox`)을 유지**하되, Path가 대다수인 라우팅 SoC 레이아웃 고속 Open용으로 **`conservative_path_bbox` 옵션(`soc_l.prod` Open -9.2%) 노출을 권장**합니다.

#### 실험 목적 및 설계
`Layout::AddPath`에서 Path의 BBox를 구하는 두 방식을 `hier6_poly_cblock`(Path < 1%)과 `soc_l.prod`(Path 77%)에서 비교했습니다.
- **Baseline (`RawPathOutlineBox`)**: 모든 정점·세그먼트의 법선/마이터 조인트를 스트리밍 계산해 정확한 외곽 BBox 도출.
- **Conservative Inflated Centerline BBox**: 파싱 시 이미 계산된 중심선 `pl_box`를 `(width+1)/2 + max(start_ext, end_ext)`만큼 O(1) 팽창.

#### 실험 결과 데이터
| 계층 | 항목 | 비교군 (Variant) | 데이터셋 | Open (ms) | Render Full (ms) | Render Mid (ms) | Box Query (ms) | Peak RSS (MiB) | 정합성 |
| :--- | :--- | :--- | :--- | ---: | ---: | ---: | ---: | ---: | :---: |
| `geom > path` | `4-1` Path BBox 계산 (정밀 스트리밍 윤곽 vs 보수적 팽창) | **Baseline (정밀 스트리밍 마이터 윤곽 (`RawPathOutlineBox`))** | `hier6_poly_cblock` | 517.4 | 636.5 | 32.30 | 6.07 | 1,001.7 | `BASE` |
| `geom > path` | `4-1` Path BBox 계산 (정밀 스트리밍 윤곽 vs 보수적 팽창) | **Baseline (정밀 스트리밍 마이터 윤곽 (`RawPathOutlineBox`))** | `soc_l.prod` | 139.8 | 5,489.2 | 236.41 | 42.31 | 206.8 | `BASE` |
| `geom > path` | `4-1` Path BBox 계산 (정밀 스트리밍 윤곽 vs 보수적 팽창) | Conservative Inflated Centerline BBox | `hier6_poly_cblock` | 544.9 (+5.3%) 🔴 | 635.7 (-0.1%) | 33.83 (+4.7%) 🔴 | 6.65 (+9.5%) 🔴 | 1,018.4 (+1.7%) | `PASS` |
| `geom > path` | `4-1` Path BBox 계산 (정밀 스트리밍 윤곽 vs 보수적 팽창) | Conservative Inflated Centerline BBox | `soc_l.prod` | 126.9 (-9.2%) 🟢 | 5,517.6 (+0.5%) | 222.06 (-6.1%) 🟢 | 42.37 (+0.2%) | 208.3 (+0.7%) | `PASS` |

#### 원인 분석 및 반영 권장안
- **원인 분석**: `RawPathOutlineBox`는 세그먼트마다 `hypot`/삼각법 조인트 연산을 수행하므로 Path가 77%인 `soc_l.prod`에서 Open의 ~9%를 차지합니다. 직교 Path에서는 보수적 팽창이 정밀 BBox와 100% 동일하지만, 45°/예각 마이터 Path에서는 BBox가 실제보다 약간 넓어져 `TotalBox` 정밀도가 미세하게 달라질 수 있습니다.
- **반영 권장안**: **⚖️ 트레이드오프** — 기본값 정밀 유지, `OpenOptions::conservative_path_bbox` 옵션으로 선택 제공 권장.

---

### [4-2] geom > clip — Box Clipping 알고리즘 (Sutherland-Hodgman vs Exact Boolean)

> **결론 (➖ 유지)**: 쿼리·렌더링 클리핑은 **Sutherland-Hodgman을 유지**합니다. `hier6_poly_cblock`에서 1.20배(76.6 vs 92.2 ms, 면적 100.0000% 일치), 복잡 OPC 폴리곤 `opc_l.prod`에서 **10.65배(37.7 vs 401.9 ms)** 빠릅니다.

#### 실험 목적 및 설계
쿼리 영역 경계에 걸친 폴리곤을 직사각형 뷰포트/영역에 클리핑하는 두 알고리즘을 `geom_micro` 모드로 측정했습니다 (`hier6_poly_cblock`, `opc_l.prod`).
- **Baseline**: 4개 직교 반평면 순차 절단 `geom::ClipPointArrayToBox` (Sutherland-Hodgman).
- **Exact Boolean Clip**: 위상 완전 분리 `ops::ClipPolygonsToBoxExact`.

#### 실험 결과 데이터
| 계층 | 항목 | 비교군 (Variant) | 데이터셋 | Geom Micro (ms) | Polys | Verts | Total Area | 정합성 |
| :--- | :--- | :--- | :--- | ---: | ---: | ---: | ---: | :---: |
| `geom > clip` | `4-2` Box Clipping 알고리즘 (Sutherland-Hodgman vs Exact Boolean) | **Baseline: Sutherland-Hodgman Clip** | `hier6_poly_cblock` | 76.595 | 731,418 | 6,873,399 | 99,653,974,180.0 | `PASS` |
| `geom > clip` | `4-2` Box Clipping 알고리즘 (Sutherland-Hodgman vs Exact Boolean) | Exact Boolean Clip (ClipPolygonsToBoxExact) | `hier6_poly_cblock` | 92.158 (+20.3%) 🔴 | 732,132 (+0.1%) | 6,873,347 (-0.0%) | 99,653,974,180.0 (+0.0%) | `PASS` |
| `geom > clip` | `4-2` Box Clipping 알고리즘 (Sutherland-Hodgman vs Exact Boolean) | **Baseline: Sutherland-Hodgman Clip** | `opc_l.prod` | 37.748 | 99,225 | 2,297,591 | 1,287,698,544.5 | `PASS` |
| `geom > clip` | `4-2` Box Clipping 알고리즘 (Sutherland-Hodgman vs Exact Boolean) | Exact Boolean Clip (ClipPolygonsToBoxExact) | `opc_l.prod` | 401.888 (+964.7%) 🔴 | 99,344 (+0.1%) | 2,293,763 (-0.2%) | 1,287,695,246.0 (-0.0%) | `PASS` |

#### 원인 분석 및 반영 권장안
- **원인 분석**: Sutherland-Hodgman은 정점 수 N에 대해 O(N) 선형 패스 4회로 끝나지만, Exact Boolean Clip은 Planar Arrangement 세그먼트 구축·노딩·면 추적까지 수행하므로 복잡 정점 OPC 폴리곤에서 10배 이상 느립니다. 단, Boolean/DRC 내부처럼 다중 조각 위상 분리가 반드시 필요한 곳만 Exact를 유지합니다.
- **반영 권장안**: 렌더/쿼리 클리핑 Sutherland-Hodgman, Boolean/DRC 영역 클립 Exact 이원화 **유지**.

---

### [4-3] geom > curve/circle — 원·Bezier 곡선 테셀레이션 정밀도 (보조 미니 세트)

> **결론 (⚖️ 트레이드오프)**: Polygon 99% 주 데이터셋에서는 영향이 미미(<0.1%)하며, 곡선/원 보조 세트(`mini_curves_paths.oas`)에서 Coarse 설정은 정점 수를 340K→5.3K로 줄여 **43배(6.43→0.15 ms)** 가속합니다. 기존 `DecodeConfig` 옵션 노출을 유지합니다.

#### 실험 목적 및 설계
4,000 Circle + 4,000 Path + 4,000 Bezier Multigon으로 구성된 `mini_curves_paths.oas`에서 원 분할 수와 Bezier 평탄화 허용 오차(`curve_tolerance`, `curve_max_depth`), 그리고 반지름 기반 Chord-Error Adaptive 원 분할을 비교했습니다.

#### 실험 결과 데이터
| 계층 | 항목 | 비교군 (Variant) | 데이터셋 | Geom Micro (ms) | Polys | Verts | Total Area | 정합성 |
| :--- | :--- | :--- | :--- | ---: | ---: | ---: | ---: | :---: |
| `geom > curve/circle` | `4-3` 원·Bezier 곡선 테셀레이션 정밀도 (보조 미니 세트) | **Baseline: Fixed circle=32, default curve tol** | `mini_curves_paths` | 6.433 | 496 | 340,510 | 135,510,755.0 | `BASE` |
| `geom > curve/circle` | `4-3` 원·Bezier 곡선 테셀레이션 정밀도 (보조 미니 세트) | Coarse (circle=16, curve_tol=50, depth=4) | `mini_curves_paths` | 0.149 (-97.7%) 🟢 | 496 (+0.0%) | 5,284 (-98.4%) | 129,025,905.0 (-4.8%) | `BASE` |
| `geom > curve/circle` | `4-3` 원·Bezier 곡선 테셀레이션 정밀도 (보조 미니 세트) | Fine (circle=64, curve_tol=1, depth=12) | `mini_curves_paths` | 0.427 (-93.4%) 🟢 | 496 (+0.0%) | 22,784 (-93.3%) | 135,698,094.0 (+0.1%) | `BASE` |
| `geom > curve/circle` | `4-3` 원·Bezier 곡선 테셀레이션 정밀도 (보조 미니 세트) | Chord-Error Adaptive Circle (tol=5 DBU) | `mini_curves_paths` | 6.265 (-2.6%) | 496 (+0.0%) | 338,372 (-0.6%) | 134,810,049.0 (-0.5%) | `BASE` |

#### 원인 분석 및 반영 권장안
- **원인 분석**: 고정 미세 `curve_tolerance`는 화면 픽셀보다 훨씬 작은 서브-픽셀 구간까지 Bezier 분할을 반복해 정점 수가 64배 폭증합니다. 화면 줌 레벨(`dbu_per_pixel`)에 연동한 적응형 `curve_tolerance_px` 및 Chord-Error 원 분할이 렌더링 부하를 극적으로 줄입니다.
- **반영 권장안**: **⚖️ 트레이드오프** — `DecodeConfig::circle_segments`, `curve_tolerance`, `RenderConfig::curve_tolerance_px` 옵션 유지.

---
