# Layer 8. `ops > writer & edit` — OASIS CBLOCK 압축 · 병렬 직렬화 · 편집 연산 병렬화

> [← 전체 개요 및 누적 검증(00_OVERVIEW_AND_SUMMARY.md)](00_OVERVIEW_AND_SUMMARY.md)

## 1. 핵심 결론 요약 (두괄식)

`ops > writer & edit` 계층은 OASIS 파일 내보내기(CBLOCK 압축 레벨 및 셀 병렬 직렬화)와 레이아웃 편집 연산(`ClipLayout`, `ChangeDBU`, `FlattenCell`)의 병렬화를 측정했습니다. 총 3개 항목(7개 비교군) 실측 결과:
- **🏆 채택 (`8-1`)**: OASIS CBLOCK 기본 압축 레벨을 **`zlib Level 6 → Level 3`**으로 조정 시 **쓰기 속도 -51.6%(1,108.2→536.0 ms, 2.07× 고속)**, 파일 크기 증가 **+4.8%** 불과 (`libdeflate`는 dev 헤더 미설치 `N/A`).
- **❌ 기각 (`8-2`)**: 셀 단위 12T 병렬 직렬화는 대형 단일 셀의 Amdahl 병목 때문에 `-1.2%` 개선에 그쳐 복잡도 대비 기각.
- **보너스 시너지 (Section 3)**: `3-5` Aggressive Dedup Bypass 적용 시 내부 레이아웃 재빌드 가속 덕분에 **`ClipLayout -26.0%`, `ChangeDBU -33.8%`** 자동 단축!

| 계층 | 항목 | Baseline (기본값) | 최선 선택지 (Winner) | 핵심 성능 변화 | 최종 판정 |
| :--- | :--- | :--- | :--- | :--- | :---: |
| `ops > writer` | `8-1` OASIS CBLOCK 압축 레벨 (`zlib` 0 / 1 / 3 / 6 / 9) | `zlib Level 6` (`Z_DEFAULT_COMPRESSION`, 17.03 MiB) | **`zlib Level 3`** (`libdeflate` = N/A) | **L3 Write -51.6% (+4.8% 크기)** · L1 -60.3%(+7.3%) · OFF -92.2%(+69.6%) · L9 +212% | **🏆 채택** |
| `ops > writer` | `8-2` 셀 단위 병렬 직렬화 + CBLOCK 압축 (12T) | Sequential Cell Write (1T) | Sequential Cell Write (Base) | 12T Cell-Parallel Write **-1.2%** (1,108.2→1,094.4 ms, 크기 17.03 MiB 동일) | **❌ 기각** |
| `ops > edit` | `8-3` `FlattenCell` · `ClipLayout` · `ChangeDBU` 병렬화 | 본체 1T + `layout.Update(12T)` | 현 구조 유지 (Base) | 1T 전체 +4~6% 느림 · `ChangeDBU` 스케일링만 12T 병렬화 시 +3.5% 역효과 | **➖ 유지** |

---

## 2. 항목별 상세 실험 설명 및 결과 데이터

### [8-1] ops > writer — OASIS CBLOCK 압축 레벨 (`zlib` 0 / 1 / 3 / 6 / 9)

> **결론 (🏆 채택)**: **OASIS Writer 기본 압축 레벨을 `zlib Level 3`으로 채택**합니다. 쓰기 시간을 **1,108.2 → 536.0 ms (-51.6%, 2.07배 고속)**로 절반 이상 줄이면서 파일 크기는 17.03 → 17.84 MiB(+4.8%)만 늘어납니다. (`libdeflate`는 시스템 dev 헤더 미설치로 `N/A`.)

#### 실험 목적 및 설계
`src/oasis/compressor.cc`의 `ZlibDeflater` 압축 레벨을 `OFF(cblock=false)`, `1`, `3`, `6(Base)`, `9`로 변경하며 15%×15% 클립 레이아웃의 OASIS 쓰기 시간과 출력 파일 크기를 비교했습니다.

#### 실험 결과 데이터
| 계층 | 항목 | 비교군 (Variant) | 데이터셋 | Writer OASIS (ms) | File Size (MiB) | ClipLayout (ms) | ChangeDBU (ms) | FlattenCell (ms) | 정합성 |
| :--- | :--- | :--- | :--- | ---: | ---: | ---: | ---: | ---: | :---: |
| `ops > writer` | `8-1` OASIS CBLOCK 압축 레벨 (`zlib` 0 / 1 / 3 / 6 / 9) | **Baseline (`zlib Level 6` (`Z_DEFAULT_COMPRESSION`, 17.03 MiB))** | `hier6_poly_cblock` | 1,108.2 | 17.03 | 401.1 | 361.5 | 175.9 | `BASE` |
| `ops > writer` | `8-1` OASIS CBLOCK 압축 레벨 (`zlib` 0 / 1 / 3 / 6 / 9) | CBLOCK OFF (Uncompressed) | `hier6_poly_cblock` | 86.7 (-92.2%) 🟢 | 28.88 (+69.6%) 🔴 | 430.9 (+7.4%) 🔴 | 398.8 (+10.3%) 🔴 | 185.5 (+5.4%) 🔴 | `PASS` |
| `ops > writer` | `8-1` OASIS CBLOCK 압축 레벨 (`zlib` 0 / 1 / 3 / 6 / 9) | zlib Level 1 (Fast) | `hier6_poly_cblock` | 439.6 (-60.3%) 🟢 | 18.28 (+7.3%) 🔴 | 427.6 (+6.6%) 🔴 | 362.1 (+0.2%) | 184.0 (+4.6%) 🔴 | `PASS` |
| `ops > writer` | `8-1` OASIS CBLOCK 압축 레벨 (`zlib` 0 / 1 / 3 / 6 / 9) | zlib Level 3 | `hier6_poly_cblock` | 536.0 (-51.6%) 🟢 | 17.84 (+4.8%) 🔴 | 401.5 (+0.1%) | 362.2 (+0.2%) | 181.8 (+3.3%) 🔴 | `PASS` |
| `ops > writer` | `8-1` OASIS CBLOCK 압축 레벨 (`zlib` 0 / 1 / 3 / 6 / 9) | zlib Level 9 (Max) | `hier6_poly_cblock` | 3,460.8 (+212.3%) 🔴 | 16.63 (-2.3%) | 428.8 (+6.9%) 🔴 | 386.9 (+7.0%) 🔴 | 184.4 (+4.8%) 🔴 | `PASS` |

#### 원인 분석 및 반영 권장안
- **원인 분석**: `zlib Level 6` 이상은 lazy-match 탐색 깊이가 급격히 늘어나 CPU 비용이 2~6배 뛰는 반면 OASIS 바이너리 스트림의 추가 압축률은 2~4%에 불과합니다. `Level 3`이 속도·용량 파레토 최적점이며, 초고속 임시 저장용 `Level 1`(-60.3%)과 `OFF`(-92.2%)는 옵션으로 제공 가능합니다.
- **반영 권장안**: **🏆 채택** — 기본값 `zlib Level 3` 반영 (Section 3 누적 빌드에 포함) + `WriteOptions::cblock_level` Config 옵션 노출 권장.

---

### [8-2] ops > writer — 셀 단위 병렬 직렬화 + CBLOCK 압축 (12T)

> **결론 (❌ 기각)**: **단순 셀 경계 기준 병렬 직렬화는 기각**합니다. 출력 바이트는 17.03 MiB로 정확히 일치했으나 속도 개선은 **-1.2%(-13.8 ms)**에 불과했습니다.

#### 실험 목적 및 설계
`WriteOasis`의 셀 직렬화 루프를 `WorkerPool(12)`로 병렬화하여 각 워커가 임시 `OasisWriter`로 셀 레코드 인코딩 및 `zlib` CBLOCK 압축을 병렬 수행한 뒤 마스터 파일에 순차 스티칭하는 변형을 측정했습니다.

#### 실험 결과 데이터
| 계층 | 항목 | 비교군 (Variant) | 데이터셋 | Writer OASIS (ms) | File Size (MiB) | ClipLayout (ms) | ChangeDBU (ms) | FlattenCell (ms) | 정합성 |
| :--- | :--- | :--- | :--- | ---: | ---: | ---: | ---: | ---: | :---: |
| `ops > writer` | `8-2` 셀 단위 병렬 직렬화 + CBLOCK 압축 (12T) | **Baseline (Sequential Cell Write (1T))** | `hier6_poly_cblock` | 1,108.2 | 17.03 | 401.1 | 361.5 | 175.9 | `BASE` |
| `ops > writer` | `8-2` 셀 단위 병렬 직렬화 + CBLOCK 압축 (12T) | Parallel Cell Serialization + CBLOCK (12T) | `hier6_poly_cblock` | 1,094.4 (-1.2%) | 17.03 (+0.0%) | 397.2 (-1.0%) | 360.6 (-0.2%) | 178.1 (+1.2%) | `PASS` |

#### 원인 분석 및 반영 권장안
- **원인 분석**: 반도체 계층 레이아웃에서는 상위 몇 개 대형 셀(`L4_MACRO_00` 또는 클립 루트 셀)이 전체 도형의 90%+를 차지합니다. 셀 경계 단위 병렬화는 가장 큰 1개 셀의 직렬 `zlib` 압축 시간에 Amdahl 법칙으로 묶여 12코어가 활용되지 못합니다. 진정한 병렬 OASIS 쓰기는 **단일 거대 셀 내부를 여러 CBLOCK으로 분할 압축**하는 구조가 필요합니다.
- **반영 권장안**: 단순 셀 단위 병렬화 **❌ 기각** (향후 필요 시 셀 내부 다중 CBLOCK 분할 압축으로 별도 설계).

---

### [8-3] ops > edit — `FlattenCell` · `ClipLayout` · `ChangeDBU` 병렬화

> **결론 (➖ 유지)**: **현 구조를 유지**합니다. `ChangeDBU`의 폴리곤 스케일링만 12T 병렬화해도 `CellEditSession` 직렬 커밋과 중간 `PointArray` 벡터 복사 비용 때문에 오히려 **+3.5%(361.5→374.1 ms) 느려졌습니다**.

#### 실험 목적 및 설계
`ClipLayout`, `ChangeDBU`, `FlattenCell`의 스레드 수를 `1` vs `12(Base)`로 비교하고, `ChangeDBU`에서 4,096개 이상 폴리곤 버킷의 좌표 스케일링을 12스레드 병렬화한 변형을 측정했습니다.

#### 실험 결과 데이터
| 계층 | 항목 | 비교군 (Variant) | 데이터셋 | Writer OASIS (ms) | File Size (MiB) | ClipLayout (ms) | ChangeDBU (ms) | FlattenCell (ms) | 정합성 |
| :--- | :--- | :--- | :--- | ---: | ---: | ---: | ---: | ---: | :---: |
| `ops > edit` | `8-3` `FlattenCell` · `ClipLayout` · `ChangeDBU` 병렬화 | **Baseline (본체 1T + `layout.Update(12T)`)** | `hier6_poly_cblock` | 1,108.2 | 17.03 | 401.1 | 361.5 | 175.9 | `BASE` |
| `ops > edit` | `8-3` `FlattenCell` · `ClipLayout` · `ChangeDBU` 병렬화 | Single-Threaded Edit (threads=1) | `hier6_poly_cblock` | 1,151.7 (+3.9%) 🔴 | 17.03 (+0.0%) | 416.0 (+3.7%) 🔴 | 382.2 (+5.7%) 🔴 | 179.7 (+2.1%) | `PASS` |
| `ops > edit` | `8-3` `FlattenCell` · `ClipLayout` · `ChangeDBU` 병렬화 | Parallel Polygon Scaling in ChangeDBU (12T) | `hier6_poly_cblock` | 1,110.4 (+0.2%) | 17.03 (+0.0%) | 447.3 (+11.5%) 🔴 | 374.1 (+3.5%) 🔴 | 187.3 (+6.4%) 🔴 | `PASS` |

#### 원인 분석 및 반영 권장안
- **원인 분석**: `CellEditSession::AddPolygon`은 단일 셀 Arena 및 `RawBytePool`에 직렬 삽입하므로 앞단 좌표 곱셈만 병렬화하면 중간 `std::vector<PointArray>` 힙 할당·복사가 병렬 이득을 초과합니다. 오히려 Section 3에서 `3-5` Aggressive Dedup Bypass를 적용했을 때 직렬 삽입 자체의 해싱 병목이 사라져 **`ClipLayout -26.0%`, `ChangeDBU -33.8%`**의 큰 개선을 얻었습니다.
- **반영 권장안**: 현 구조 **유지** (`3-5` Dedup Bypass의 간접 가속 활용).

---
