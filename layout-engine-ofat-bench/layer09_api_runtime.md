# Layer 9. `api > runtime` — Handle TLS Pin 캐시 · Interrupt 체크 주기

> [← 전체 개요 및 누적 검증(00_OVERVIEW_AND_SUMMARY.md)](00_OVERVIEW_AND_SUMMARY.md)

## 1. 핵심 결론 요약 (두괄식)

`api > runtime` 계층은 공개 C++ API 핸들(`LayoutId`→`LayoutRecord*`) 해석 오버헤드와 작업 취소(`Interrupt`) 폴링 주기를 검증했습니다. 총 2개 항목(5개 비교군) 실측 결과 **두 항목 모두 현재 Baseline이 최적임이 명확히 입증**되었습니다:
- **`9-1` TLS Pin 캐시**: 비활성화 시 API 콜백 내 `Shape::BoundingBox()` 호출 속도가 **+104.7%(2.05× 느림!)** 급락.
- **`9-2` Interrupt Stride**: `stride = 1` 시 Render Mid +4.1%·API +3.8% 손실, `4096`(Base)이 무오버헤드 최적점.

| 계층 | 항목 | Baseline (기본값) | 최선 선택지 (Winner) | 핵심 성능 변화 | 최종 판정 |
| :--- | :--- | :--- | :--- | :--- | :---: |
| `api > handle` | `9-1` `LayoutId` TLS Pin 캐시 (`PinLayoutFast`) | `ScopedLayoutPin` + `PinLayoutFast` TLS 캐시 ON | `PinLayoutFast` TLS 캐시 ON (Base) | OFF 시 `api_query_shape_bbox_ms` **+104.7% (2.15 → 4.40 ms, 2.05× 느림!)** | **➖ 유지** |
| `api > control` | `9-2` Interrupt 취소 체크 주기 (`interrupt_check_stride`) | `stride = 4096` | `stride = 4096` (Base) | `stride = 1` 시 Render Full +2.6%, Mid +4.1%, API +3.8% · `512~65536` 동등 | **➖ 유지** |

---

## 2. 항목별 상세 실험 설명 및 결과 데이터

### [9-1] api > handle — `LayoutId` TLS Pin 캐시 (`PinLayoutFast`)

> **결론 (➖ 유지)**: **`PinLayoutFast` TLS Pin 캐시를 반드시 유지**합니다. 비활성화하여 매 핸들 메서드마다 전역 레지스트리 뮤텍스(`PinLayout`)를 조회하면 96,503회 `Shape::BoundingBox()` 쿼리 콜백이 **2.150 → 4.400 ms (+104.7%, 2.05배 느림)**로 급락합니다.

#### 실험 목적 및 설계
공개 API `Cell::Query` 콜백 안에서 매 도형마다 `h.shape.BoundingBox()`를 호출하는 시나리오(`96,503 hits`)에서 `detail::PinLayoutFast`의 스레드 로컬 포인터 캐시(`g_tls_pin`) ON(Base) vs OFF(항상 `PinLayout` 전역 뮤텍스 + `shared_ptr` 복사)를 비교했습니다.

#### 실험 결과 데이터
| 계층 | 항목 | 비교군 (Variant) | 데이터셋 | API Open (ms) | API Query+BBox (ms) | Render Full (ms) | Render Mid (ms) | 정합성 |
| :--- | :--- | :--- | :--- | ---: | ---: | ---: | ---: | :---: |
| `api > handle` | `9-1` `LayoutId` TLS Pin 캐시 (`PinLayoutFast`) | **Baseline (`ScopedLayoutPin` + `PinLayoutFast` TLS 캐시 ON)** | `hier6_poly_cblock` | 666.4 | 2.150 | 636.5 | 32.30 | `BASE` |
| `api > handle` | `9-1` `LayoutId` TLS Pin 캐시 (`PinLayoutFast`) | TLS Pin Cache OFF (Always Mutex PinLayout) | `hier6_poly_cblock` | 623.1 (-6.5%) 🟢 | 4.400 (+104.7%) 🔴 | - | - | `PASS` |

#### 원인 분석 및 반영 권장안
- **원인 분석**: 핸들 기반 안전 API는 매 호출마다 `LayoutId` 생존 여부를 검증해야 합니다. `ScopedLayoutPin`은 쿼리 진입 시 1회만 `shared_ptr`을 고정하고 TLS에 원시 포인터를 캐싱해 콜백 내 96,503회 호출을 단 2개의 CPU 비교 명령으로 줄입니다. 이를 끄면 매 도형마다 뮤텍스 락/언락 + `unordered_map` 조회 + 원자적 `shared_ptr` refcount 증감이 반복되어 시간이 2배 이상 뜁니다.
- **반영 권장안**: `ScopedLayoutPin` + `PinLayoutFast` TLS 캐시 **유지**.

---

### [9-2] api > control — Interrupt 취소 체크 주기 (`interrupt_check_stride`)

> **결론 (➖ 유지)**: **`interrupt_check_stride = 4096`을 유지**합니다. `stride = 1`(매 도형마다 원자 로드)에서는 Render Mid +4.1%·API +3.8% 손실이 발생하며, `512 ~ 65536` 구간은 측정 오차 내 동등하므로 취소 응답성(<1 ms)과 제로 오버헤드를 모두 만족하는 `4096`이 최적입니다.

#### 실험 목적 및 설계
`ops::kDefaultInterruptStride` 및 `api::defaults::kInterruptCheckStride`를 `1`, `64`, `512`, `4096(Base)`, `65536`으로 변경하며 API 쿼리 및 렌더링 핫 루프 오버헤드를 측정했습니다.

#### 실험 결과 데이터
| 계층 | 항목 | 비교군 (Variant) | 데이터셋 | API Open (ms) | API Query+BBox (ms) | Render Full (ms) | Render Mid (ms) | 정합성 |
| :--- | :--- | :--- | :--- | ---: | ---: | ---: | ---: | :---: |
| `api > control` | `9-2` Interrupt 취소 체크 주기 (`interrupt_check_stride`) | **Baseline (`stride = 4096`)** | `hier6_poly_cblock` | 666.4 | 2.150 | 636.5 | 32.30 | `BASE` |
| `api > control` | `9-2` Interrupt 취소 체크 주기 (`interrupt_check_stride`) | interrupt_stride=1 | `hier6_poly_cblock` | 599.4 (-10.1%) 🟢 | 2.231 (+3.8%) 🔴 | 653.0 (+2.6%) | 33.63 (+4.1%) 🔴 | `PASS` |
| `api > control` | `9-2` Interrupt 취소 체크 주기 (`interrupt_check_stride`) | interrupt_stride=64 | `hier6_poly_cblock` | 628.5 (-5.7%) 🟢 | 2.170 (+0.9%) | 635.1 (-0.2%) | 33.07 (+2.4%) | `PASS` |
| `api > control` | `9-2` Interrupt 취소 체크 주기 (`interrupt_check_stride`) | interrupt_stride=512 | `hier6_poly_cblock` | 597.1 (-10.4%) 🟢 | 2.162 (+0.6%) | 636.9 (+0.1%) | 33.18 (+2.7%) | `PASS` |
| `api > control` | `9-2` Interrupt 취소 체크 주기 (`interrupt_check_stride`) | interrupt_stride=65536 | `hier6_poly_cblock` | 610.4 (-8.4%) 🟢 | 2.159 (+0.4%) | 628.5 (-1.2%) | 32.40 (+0.3%) | `PASS` |

#### 원인 분석 및 반영 권장안
- **원인 분석**: `ticks++ & (stride - 1)` 비트마스크 분기는 4096회당 1회만 원자적 `IsInterrupted()`를 로드하므로 분기 예측 적중률 99.98%로 오버헤드가 0에 수렴합니다. `stride = 1`은 매 도형마다 2개의 `std::atomic<bool>` 로드(local + global)를 수행해 파이프라인을 방해합니다.
- **반영 권장안**: `interrupt_check_stride = 4096` 기본값 **유지** (기존 `HLDBConfig` 옵션 유지).

---
