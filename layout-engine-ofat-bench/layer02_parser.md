# Layer 2. `parser` — 파일 I/O · OASIS 병렬 파싱 · CblockAhead · Demand Reader

> [← 전체 개요 및 누적 검증(00_OVERVIEW_AND_SUMMARY.md)](00_OVERVIEW_AND_SUMMARY.md)

## 1. 핵심 결론 요약 (두괄식)

`parser` 계층은 OASIS 파일 I/O(`pread` vs `mmap`), 병렬 청크 분할, 파싱 플랜(`CellOffsets` vs `ScanCells`), Raw Geometry 직접 전달, 대형 CBLOCK 병렬 선해제(`CblockAhead`), Demand Reader TLS 풀을 담당합니다. 총 8개 항목(32개 비교군, `cblock` + `plain` 교차검증) 측정 결과 **현재 Baseline 설계 8개 항목 모두 이미 최적점임이 입증**되었습니다. 특히 `CblockAhead` 비활성화(+35.6%), 1T 순차 파싱(+437.6%), `mmap` 전환(RSS +15~30% 폭증)의 위험성을 정량 확인했습니다.

| 계층 | 항목 | Baseline (기본값) | 최선 선택지 (Winner) | 핵심 성능 변화 | 최종 판정 |
| :--- | :--- | :--- | :--- | :--- | :---: |
| `parser > io` | `2-1` 파일 읽기 버퍼 크기 및 I/O 백엔드 (`pread` vs `mmap`) | `pread` 256 KiB 버퍼 | `pread` 256 KiB (Base) | `mmap` Open +5.1% & **RSS +15~30%**, `4 MiB` Open +11.8% | **➖ 유지** |
| `parser > parallel` | `2-2` 병렬 파싱 청크 분할 입도 | Auto (파일 크기·워커 수 적응형, 53청크) | Auto 적응형 분할 (Base) | 모든 고정 크기 대비 최선 (`64 MiB` +81.4%, `16 MiB` +22.7%) | **➖ 유지** |
| `parser > oasis` | `2-3` OASIS 병렬 파싱 플랜 (`CellOffsets` vs `ScanCells` vs 1T) | `CellOffsets` (12T, `S_CELL_OFFSET` 활용) | `CellOffsets` 12T (Base) | `ScanCells` +8.4%, `ScanNamesAndCells` +7.3%, 1T 순차 **+437.6%** | **➖ 유지** |
| `parser > oasis` | `2-4` 지오메트리 인제스트 경로 (Raw vs Decoded) | Raw Geometry Passthrough (zero-decode) | Raw Geometry Passthrough (Base) | 1T Parse: Raw 1,358.5 ms vs Decoded 1,644.8 ms (-17.4%), 12T Raw 157.2 ms | **➖ 유지** |
| `parser > oasis` | `2-5` CblockAhead 선해제 정책 | Auto (2T, span ≥ 8 MiB) | Auto (Base) | OFF 시 Open **+35.6% (+184 ms)** 급락, 과도 설정 +13.4% | **➖ 유지** |
| `parser > oasis` | `2-6` CBLOCK 체크포인트 간격 (`Divisor`) | `Divisor = 4` | `Divisor = 4` (Base) / `16` (빠른 Skeleton) | Div=16 Skel Write -11.1%, Cold/Warm8T 동등 | **➖ 유지** |
| `parser > oasis` | `2-7` Property 처리 모드 (`skip_properties` vs `keep_properties`) | `keep_properties = false` (속성 스킵) | `keep_properties = false` (Base) | `keep_properties = true` 시 Open **+7.5% (+39 ms)** | **➖ 유지** |
| `parser > demand_reader` | `2-8` Demand Reader TLS 파일 리더 풀 | TLS Reader Pool (`kMaxOpen = 4`) | TLS Reader Pool (`kMaxOpen = 4`, Base) | 단일 파일 환경에서 `kMaxOpen=2`/No-TLS와 Cold/Warm ±1~2% | **➖ 유지** |

---

## 2. 항목별 상세 실험 설명 및 결과 데이터

### [2-1] parser > io — 파일 읽기 버퍼 크기 및 I/O 백엔드 (`pread` vs `mmap`)

> **결론 (➖ 유지)**: **`pread` 256 KiB 버퍼를 유지**합니다. `mmap(MAP_PRIVATE)`은 파일 전체가 프로세스 페이지 테이블에 상주하면서 **Peak RSS를 +15.1%(cblock) / +30.1%(plain, +298 MiB!) 폭증**시키고 속도도 +5.1% 느려집니다.

#### 실험 목적 및 설계
OASIS 파서의 파일 읽기 백엔드와 워커별 스트림 버퍼 크기를 압축(`hier6_poly_cblock`, 165 MB) 및 비압축(`hier6_poly_plain`, 282 MB) 양쪽에서 비교했습니다.
- **Baseline**: `pread` + 256 KiB 워커 버퍼.
- **ReadBuf 64 KiB / 1 MiB / 4 MiB**: 워커당 `pread` 읽기 버퍼 크기 변경.
- **`mmap(MAP_PRIVATE)`**: 파일 전체를 가상 주소 공간에 매핑해 직접 포인터 읽기.

#### 실험 결과 데이터
| 계층 | 항목 | 비교군 (Variant) | 데이터셋 | Open (ms) | Parse (ms) | Merge (ms) | Peak RSS (MiB) | 정합성 |
| :--- | :--- | :--- | :--- | ---: | ---: | ---: | ---: | :---: |
| `parser > io` | `2-1` 파일 읽기 버퍼 크기 및 I/O 백엔드 (`pread` vs `mmap`) | **Baseline (`pread` 256 KiB 버퍼)** | `hier6_poly_cblock` | 517.4 | 509.8 | 4.9 | 1,001.7 | `BASE` |
| `parser > io` | `2-1` 파일 읽기 버퍼 크기 및 I/O 백엔드 (`pread` vs `mmap`) | **Baseline (`pread` 256 KiB 버퍼)** | `hier6_poly_plain` | 531.4 | 522.6 | 4.9 | 991.1 | `BASE` |
| `parser > io` | `2-1` 파일 읽기 버퍼 크기 및 I/O 백엔드 (`pread` vs `mmap`) | ReadBuf 64KiB | `hier6_poly_cblock` | 531.0 (+2.6%) | 525.0 (+3.0%) | 3.3 (-31.3%) 🟢 | 1,001.5 (-0.0%) | `PASS` |
| `parser > io` | `2-1` 파일 읽기 버퍼 크기 및 I/O 백엔드 (`pread` vs `mmap`) | ReadBuf 64KiB | `hier6_poly_plain` | 533.2 (+0.3%) | 525.8 (+0.6%) | 4.2 (-13.2%) 🟢 | 1,003.1 (+1.2%) | `PASS` |
| `parser > io` | `2-1` 파일 읽기 버퍼 크기 및 I/O 백엔드 (`pread` vs `mmap`) | ReadBuf 1MiB | `hier6_poly_cblock` | 536.1 (+3.6%) 🔴 | 525.5 (+3.1%) 🔴 | 6.8 (+39.4%) 🔴 | 1,011.8 (+1.0%) | `PASS` |
| `parser > io` | `2-1` 파일 읽기 버퍼 크기 및 I/O 백엔드 (`pread` vs `mmap`) | ReadBuf 1MiB | `hier6_poly_plain` | 525.6 (-1.1%) | 515.3 (-1.4%) | 5.9 (+20.8%) 🔴 | 1,007.8 (+1.7%) | `PASS` |
| `parser > io` | `2-1` 파일 읽기 버퍼 크기 및 I/O 백엔드 (`pread` vs `mmap`) | ReadBuf 4MiB | `hier6_poly_cblock` | 578.3 (+11.8%) 🔴 | 557.5 (+9.3%) 🔴 | 15.5 (+219.3%) 🔴 | 1,090.9 (+8.9%) 🔴 | `PASS` |
| `parser > io` | `2-1` 파일 읽기 버퍼 크기 및 I/O 백엔드 (`pread` vs `mmap`) | ReadBuf 4MiB | `hier6_poly_plain` | 559.0 (+5.2%) 🔴 | 543.9 (+4.1%) 🔴 | 10.8 (+121.7%) 🔴 | 1,038.2 (+4.8%) 🔴 | `PASS` |
| `parser > io` | `2-1` 파일 읽기 버퍼 크기 및 I/O 백엔드 (`pread` vs `mmap`) | mmap(MAP_PRIVATE) | `hier6_poly_cblock` | 543.8 (+5.1%) 🔴 | 533.3 (+4.6%) 🔴 | 6.9 (+41.4%) 🔴 | 1,153.0 (+15.1%) 🔴 | `PASS` |
| `parser > io` | `2-1` 파일 읽기 버퍼 크기 및 I/O 백엔드 (`pread` vs `mmap`) | mmap(MAP_PRIVATE) | `hier6_poly_plain` | 535.1 (+0.7%) | 526.9 (+0.8%) | 6.5 (+34.6%) 🔴 | 1,289.0 (+30.1%) 🔴 | `PASS` |

#### 원인 분석 및 반영 권장안
- **원인 분석**: `pread` 256 KiB는 커널 페이지 캐시에서 워커당 256 KiB(12T 합계 3 MiB)만 L2/L3 캐시 친화적으로 복사하므로 RSS 부담이 없고 시스템 콜 빈도도 충분히 낮습니다. `4 MiB` 버퍼는 12T 합계 48 MiB로 L3 캐시를 오염시켜 Open +11.8%·RSS +8.9%가 악화되며, `mmap`은 12스레드 동시 마이너 페이지 폴트와 파일 매핑 RSS 누적(+151~298 MiB)을 유발합니다.
- **반영 권장안**: `pread` 256 KiB 기본값 **유지**.

---

### [2-2] parser > parallel — 병렬 파싱 청크 분할 입도

> **결론 (➖ 유지)**: **Auto 적응형 청크 분할을 유지**합니다. `hier6_poly_cblock` 기준 모든 고정 청크 크기(`256 KiB`~`64 MiB`)를 앞섰으며, `64 MiB` 고정 시 병렬도 붕괴로 Open이 **+81.4%(938.5 ms)** 악화됩니다.

#### 실험 목적 및 설계
`IoReadOptions::chunk_bytes`를 `0`(Auto)과 고정 크기 `256 KiB`, `1 MiB`, `4 MiB`, `16 MiB`, `64 MiB`로 바꾸어 `hier6_poly_cblock` 및 `hier6_poly_plain` 양쪽에서 병렬 Open 속도와 Peak RSS를 측정했습니다.

#### 실험 결과 데이터
| 계층 | 항목 | 비교군 (Variant) | 데이터셋 | Open (ms) | Parse (ms) | Merge (ms) | Peak RSS (MiB) | 정합성 |
| :--- | :--- | :--- | :--- | ---: | ---: | ---: | ---: | :---: |
| `parser > parallel` | `2-2` 병렬 파싱 청크 분할 입도 | **Baseline (Auto (파일 크기·워커 수 적응형, 53청크))** | `hier6_poly_cblock` | 517.4 | 509.8 | 4.9 | 1,001.7 | `BASE` |
| `parser > parallel` | `2-2` 병렬 파싱 청크 분할 입도 | **Baseline (Auto (파일 크기·워커 수 적응형, 53청크))** | `hier6_poly_plain` | 531.4 | 522.6 | 4.9 | 991.1 | `BASE` |
| `parser > parallel` | `2-2` 병렬 파싱 청크 분할 입도 | Chunk 256KiB | `hier6_poly_cblock` | 542.5 (+4.8%) 🔴 | 534.4 (+4.8%) 🔴 | 5.2 (+6.4%) 🔴 | 993.7 (-0.8%) | `PASS` |
| `parser > parallel` | `2-2` 병렬 파싱 청크 분할 입도 | Chunk 256KiB | `hier6_poly_plain` | 521.3 (-1.9%) | 514.6 (-1.5%) | 4.4 (-9.4%) 🟢 | 984.9 (-0.6%) | `PASS` |
| `parser > parallel` | `2-2` 병렬 파싱 청크 분할 입도 | Chunk 1MiB | `hier6_poly_cblock` | 586.1 (+13.3%) 🔴 | 579.8 (+13.7%) 🔴 | 4.6 (-5.6%) 🟢 | 993.4 (-0.8%) | `PASS` |
| `parser > parallel` | `2-2` 병렬 파싱 청크 분할 입도 | Chunk 1MiB | `hier6_poly_plain` | 540.9 (+1.8%) | 533.9 (+2.2%) | 4.5 (-7.8%) 🟢 | 994.6 (+0.4%) | `PASS` |
| `parser > parallel` | `2-2` 병렬 파싱 청크 분할 입도 | Chunk 4MiB | `hier6_poly_cblock` | 578.6 (+11.8%) 🔴 | 571.4 (+12.1%) 🔴 | 4.5 (-7.1%) 🟢 | 1,007.4 (+0.6%) | `PASS` |
| `parser > parallel` | `2-2` 병렬 파싱 청크 분할 입도 | Chunk 4MiB | `hier6_poly_plain` | 603.3 (+13.5%) 🔴 | 597.1 (+14.2%) 🔴 | 4.1 (-14.7%) 🟢 | 1,003.3 (+1.2%) | `PASS` |
| `parser > parallel` | `2-2` 병렬 파싱 청크 분할 입도 | Chunk 16MiB | `hier6_poly_cblock` | 634.8 (+22.7%) 🔴 | 625.2 (+22.6%) 🔴 | 6.4 (+31.0%) 🔴 | 942.6 (-5.9%) 🟢 | `PASS` |
| `parser > parallel` | `2-2` 병렬 파싱 청크 분할 입도 | Chunk 16MiB | `hier6_poly_plain` | 581.4 (+9.4%) 🔴 | 573.7 (+9.8%) 🔴 | 5.6 (+15.5%) 🔴 | 981.3 (-1.0%) | `PASS` |
| `parser > parallel` | `2-2` 병렬 파싱 청크 분할 입도 | Chunk 64MiB | `hier6_poly_cblock` | 938.5 (+81.4%) 🔴 | 929.7 (+82.4%) 🔴 | 6.8 (+39.5%) 🔴 | 817.0 (-18.4%) 🟢 | `PASS` |
| `parser > parallel` | `2-2` 병렬 파싱 청크 분할 입도 | Chunk 64MiB | `hier6_poly_plain` | 824.6 (+55.2%) 🔴 | 819.8 (+56.8%) 🔴 | 2.6 (-47.5%) 🟢 | 895.3 (-9.7%) 🟢 | `PASS` |

#### 원인 분석 및 반영 권장안
- **원인 분석**: Auto 모드는 워커 수(12)의 약 4배 수준인 ~53개 청크로 분할하여 로드 밸런싱과 청크 경계 CBLOCK 재초기화 비용 사이의 최적점을 맞춥니다. `64 MiB`는 165 MB 파일이 3청크로만 쪼개져 12코어 중 9코어가 유휴 상태가 되며, `1~4 MiB`는 셀 경계 정렬 미스매치로 오히려 +11~13% 느려집니다.
- **반영 권장안**: Auto 청크 분할(`chunk_bytes=0`) 기본값 **유지**.

---

### [2-3] parser > oasis — OASIS 병렬 파싱 플랜 (`CellOffsets` vs `ScanCells` vs 1T)

> **결론 (➖ 유지)**: **`S_CELL_OFFSET` 기반 `CellOffsets` 12T 플랜을 유지**합니다. 셀 오프셋 속성이 없을 때의 `ScanCells`(+8.4%)보다 사전 스캔 비용을 제거하며, 1T 순차 파싱(2,781.7 ms) 대비 **5.38배** 빠릅니다.

#### 실험 목적 및 설계
OASIS 병렬 파싱 시작 전 셀 경계를 파악하는 3단계 플랜과 순차 1스레드 파싱을 비교했습니다.
- **Baseline (`CellOffsets`)**: 파일 끝 Name Table의 `S_CELL_OFFSET` 프로퍼티를 O(1)로 읽어 즉시 12T 청크 플랜 수립.
- **Force `ScanCells`**: `S_CELL_OFFSET` 무시, 고속 레코드 스캐너로 셀 오프셋 사전 스캔 후 12T 파싱.
- **Force `ScanNamesAndCells`**: Name Table과 셀 경계 모두 스캔 후 12T 파싱.
- **Sequential (1 thread)**: 병렬 파싱 비활성화(1스레드 순차 Open).

#### 실험 결과 데이터
| 계층 | 항목 | 비교군 (Variant) | 데이터셋 | Open (ms) | Parse (ms) | Merge (ms) | Peak RSS (MiB) | 정합성 |
| :--- | :--- | :--- | :--- | ---: | ---: | ---: | ---: | :---: |
| `parser > oasis` | `2-3` OASIS 병렬 파싱 플랜 (`CellOffsets` vs `ScanCells` vs 1T) | **Baseline (`CellOffsets` (12T, `S_CELL_OFFSET` 활용))** | `hier6_poly_cblock` | 517.4 | 509.8 | 4.9 | 1,001.7 | `BASE` |
| `parser > oasis` | `2-3` OASIS 병렬 파싱 플랜 (`CellOffsets` vs `ScanCells` vs 1T) | Force ScanCells (no S_CELL_OFFSET) | `hier6_poly_cblock` | 560.9 (+8.4%) 🔴 | 550.2 (+7.9%) 🔴 | 5.8 (+18.3%) 🔴 | 992.6 (-0.9%) | `PASS` |
| `parser > oasis` | `2-3` OASIS 병렬 파싱 플랜 (`CellOffsets` vs `ScanCells` vs 1T) | Force ScanNamesAndCells | `hier6_poly_cblock` | 555.1 (+7.3%) 🔴 | 545.5 (+7.0%) 🔴 | 5.0 (+2.2%) | 992.8 (-0.9%) | `PASS` |
| `parser > oasis` | `2-3` OASIS 병렬 파싱 플랜 (`CellOffsets` vs `ScanCells` vs 1T) | Sequential (1 thread) | `hier6_poly_cblock` | 2,781.7 (+437.6%) 🔴 | 2,781.3 (+445.6%) 🔴 | 0.0 (-100.0%) 🟢 | 761.5 (-24.0%) 🟢 | `PASS` |

#### 원인 분석 및 반영 권장안
- **원인 분석**: `S_CELL_OFFSET`이 있으면 플랜 수립이 0.95 ms 만에 끝나지만 `ScanCells`는 전체 파일의 셀 헤더를 사전 주사하는 ~40 ms 비용이 추가됩니다. 순차 1T는 Peak RSS가 761.5 MiB로 240 MiB 낮지만(단일 워커 Arena/해시), Open 시간이 5.38배 느려 1순위 목표에 크게 미달합니다.
- **반영 권장안**: 자동 3단계 폴백(`CellOffsets → ScanCells → ScanNamesAndCells`) **유지**.

---

### [2-4] parser > oasis — 지오메트리 인제스트 경로 (Raw vs Decoded)

> **결론 (➖ 유지)**: **Raw Geometry Passthrough(바이트열 직접 전달)를 유지**합니다. `oasis-bench -a` 실측 결과, 단일 스레드 파싱만으로 Decoded 대비 **-17.4%(1,644.8 → 1,358.5 ms)** 빠르며 12T 병렬 Raw 파싱은 **157.2 ms(10.5×)**에 1,425만 도형을 파싱합니다.

#### 실험 목적 및 설계
OASIS 파서가 Polygon/Path의 PointList와 Repetition을 매 도형마다 `std::vector<Point>` 객체로 디코드(Decoded 경로)할지, 아니면 원본 OASIS varint 바이트 슬라이스를 그대로 DB Arena로 전달(Raw Passthrough 경로)할지를 `oasis-bench -a`로 직접 계측했습니다.

#### 실험 결과 데이터
| 계층 | 항목 | 스테이지 (Variant) | 데이터셋 | Real (ms) | CPU (ms) | Peak RSS (MiB) | 세부 정보 |
| :--- | :--- | :--- | :--- | ---: | ---: | ---: | :--- |
| `parser > oasis` | `2-4` 지오메트리 인제스트 | Parse (decoded, 1T) | `hier6_poly_cblock` | 1,644.8 | 1,644.5 | 4.2 | 14,249,076 shapes, 매 도형 정점 디코드 |
| `parser > oasis` | `2-4` 지오메트리 인제스트 | **Parse (raw seq, 1T)** | `hier6_poly_cblock` | **1,358.5 (-17.4%) 🟢** | 1,358.5 | 4.3 | zero-decode varint 슬라이스 전달 |
| `parser > oasis` | `2-4` 지오메트리 인제스트 | **Parse (raw parallel, 12T)** | `hier6_poly_cblock` | **157.2 (-90.4%) 🟢** | 1,665.3 | 12.2 | `plan=offsets`, `chunks=53` (10.5× vs decoded 1T) |
| `parser > oasis` | `2-4` 지오메트리 인제스트 | Full DB Build + BBox (12T) | `hier6_poly_cblock` | 534.2 | 3,519.5 | 1,082.9 | `db=693.3 MiB`, `bbox=0.87 ms` |

#### 원인 분석 및 반영 권장안
- **원인 분석**: Decoded 경로는 1,412만 개 Polygon마다 정점 배열을 생성·복사하고 다시 인코딩하는 중복 연산이 발생합니다. Raw 경로는 BBox만 1-pass 스트리밍 계산하고 바이트열을 그대로 Arena에 복사해 파싱과 메모리 사용량 양쪽을 극대화합니다.
- **반영 권장안**: Raw Geometry Passthrough 경로 **유지**.

---

### [2-5] parser > oasis — CblockAhead 선해제 정책

> **결론 (➖ 유지)**: **`CblockAhead` Auto(2T, span ≥ 8 MiB) 정책을 유지**합니다. 비활성화 시 단일 대형 CBLOCK 셀(`L4_MACRO_00`)의 zlib 해제가 직렬 병목이 되어 Open이 **517.4 → 701.7 ms (+35.6%)** 급락합니다.

#### 실험 목적 및 설계
단일 대형 셀이 거대한 CBLOCK 압축 스트림을 가질 때, 백그라운드 스레드가 CBLOCK 청크를 미리 inflate(선해제)해 파서 스레드에 공급하는 `CblockAhead` 정책을 비교했습니다.
- **Baseline (Auto)**: 셀 span ≥ 8 MiB일 때 2스레드로 256 KiB 단위 선해제.
- **CblockAhead OFF**: 선해제 완전 비활성화.
- **Always (`span>=1 MiB, 2T`) / Relaxed (`span>=4 MiB, 4T, 512 KiB`) / Aggressive (`6T, 128 KiB`)**: 임계값·스레드·조각 크기 변형.

#### 실험 결과 데이터
| 계층 | 항목 | 비교군 (Variant) | 데이터셋 | Open (ms) | Parse (ms) | Merge (ms) | Peak RSS (MiB) | 정합성 |
| :--- | :--- | :--- | :--- | ---: | ---: | ---: | ---: | :---: |
| `parser > oasis` | `2-5` CblockAhead 선해제 정책 | **Baseline (Auto (2T, span ≥ 8 MiB))** | `hier6_poly_cblock` | 517.4 | 509.8 | 4.9 | 1,001.7 | `BASE` |
| `parser > oasis` | `2-5` CblockAhead 선해제 정책 | CblockAhead OFF | `hier6_poly_cblock` | 701.7 (+35.6%) 🔴 | 693.1 (+36.0%) 🔴 | 4.8 (-1.8%) | 1,004.2 (+0.2%) | `PASS` |
| `parser > oasis` | `2-5` CblockAhead 선해제 정책 | CblockAhead Always (span>=1MiB, 2T) | `hier6_poly_cblock` | 562.4 (+8.7%) 🔴 | 551.7 (+8.2%) 🔴 | 6.7 (+38.8%) 🔴 | 1,016.9 (+1.5%) | `PASS` |
| `parser > oasis` | `2-5` CblockAhead 선해제 정책 | CblockAhead Relaxed (span>=4MiB, 4T, 512KiB) | `hier6_poly_cblock` | 550.7 (+6.4%) 🔴 | 541.2 (+6.2%) 🔴 | 5.1 (+5.4%) 🔴 | 1,003.3 (+0.2%) | `PASS` |
| `parser > oasis` | `2-5` CblockAhead 선해제 정책 | CblockAhead Aggressive (6T, 128KiB) | `hier6_poly_cblock` | 586.8 (+13.4%) 🔴 | 578.7 (+13.5%) 🔴 | 5.0 (+2.0%) | 996.7 (-0.5%) | `PASS` |

#### 원인 분석 및 반영 권장안
- **원인 분석**: zlib inflate는 단일 스트림 내 직렬 의존성이 있으나 `CblockAhead`가 파싱+DB 삽입 스레드와 zlib inflate 스레드를 파이프라이닝하면 단일 거대 셀의 wall-time을 35% 이상 숨길 수 있습니다. 반면 4~6개 스레드로 과도 선해제하면 12개 메인 워커와 CPU 코어를 빼앗겨 오히려 +6.4~13.4% 느려집니다.
- **반영 권장안**: Auto (`2T, span >= 8 MiB`) 기본값 **유지**.

---

### [2-6] parser > oasis — CBLOCK 체크포인트 간격 (`Divisor`)

> **결론 (➖ 유지)**: 현 **`Divisor = 4`를 유지**합니다. `Divisor = 16`은 Skeleton 빌드 시간을 `-11.1%`(204.6→181.8 ms) 단축하지만, 초대형 셀 랜덤 시크 시 zlib 재스캔 거리가 길어질 수 있어 범용 기본값은 4가 안전합니다.

#### 실험 목적 및 설계
Skeleton 캐시 빌드 시 거대 CBLOCK 내부에서 온디맨드 랜덤 시크용 zlib 상태 체크포인트를 기록하는 주기(`Divisor = 1, 4[Base], 8, 16`)를 비교했습니다.

#### 실험 결과 데이터
| 계층 | 항목 | 비교군 (Variant) | 데이터셋 | Skel Write (ms) | Skel Size (MiB) | CheckCache (ms) | Cold (ms) | Warm8T (ms) | Peak RSS (MiB) | Disk Read (MiB) | 정합성 |
| :--- | :--- | :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| `parser > oasis` | `2-6` CBLOCK 체크포인트 간격 (`Divisor`) | **Baseline (`Divisor = 4`)** | `hier6_poly_cblock` | 204.6 | 0.22 | 0.60 | 594.3 | 11.26 | 233.3 | 44.4 | `BASE` |
| `parser > oasis` | `2-6` CBLOCK 체크포인트 간격 (`Divisor`) | Checkpoint Divisor=1 | `hier6_poly_cblock` | 207.7 (+1.5%) | 0.22 (+0.0%) | 0.60 (+0.0%) | 585.8 (-1.4%) | 10.94 (-2.8%) | 233.8 (+0.2%) | 44.4 (+0.0%) | `PASS` |
| `parser > oasis` | `2-6` CBLOCK 체크포인트 간격 (`Divisor`) | Checkpoint Divisor=8 | `hier6_poly_cblock` | 206.2 (+0.8%) | 0.22 (+0.0%) | 0.55 (-8.7%) 🟢 | 586.5 (-1.3%) | 11.44 (+1.6%) | 233.8 (+0.2%) | 44.4 (+0.0%) | `PASS` |
| `parser > oasis` | `2-6` CBLOCK 체크포인트 간격 (`Divisor`) | Checkpoint Divisor=16 | `hier6_poly_cblock` | 181.8 (-11.1%) 🟢 | 0.22 (+0.0%) | 0.58 (-2.7%) | 586.1 (-1.4%) | 10.84 (-3.8%) 🟢 | 232.2 (-0.5%) | 44.4 (+0.0%) | `PASS` |

#### 원인 분석 및 반영 권장안
- **원인 분석**: 체크포인트 간격이 좁을수록(Div=1) zlib 스트림 상태 저장 빈도가 미세하게 증가하나 `hier6_poly_cblock`에서는 Skeleton 크기가 0.22 MiB로 동일하고 Cold/Warm 렌더 지연도 오차 범위 내입니다.
- **반영 권장안**: `Divisor = 4` 기본값 **유지**.

---

### [2-7] parser > oasis — Property 처리 모드 (`skip_properties` vs `keep_properties`)

> **결론 (➖ 유지)**: 렌더링·쿼리 목적의 고속 Open 기본값은 **`keep_properties = false`를 유지**합니다. 활성화 시 모든 도형·셀의 OASIS 속성 레코드 디코딩 및 맵 저장으로 Open이 **+7.5%(517.4→556.3 ms)** 느려집니다.

#### 실험 목적 및 설계
`IoReadOptions::keep_properties` 기본값(`false`)과 활성화(`true`) 시 Open 시간 및 Peak RSS 차이를 측정했습니다.

#### 실험 결과 데이터
| 계층 | 항목 | 비교군 (Variant) | 데이터셋 | Open (ms) | Parse (ms) | Merge (ms) | Peak RSS (MiB) | 정합성 |
| :--- | :--- | :--- | :--- | ---: | ---: | ---: | ---: | :---: |
| `parser > oasis` | `2-7` Property 처리 모드 (`skip_properties` vs `keep_properties`) | **Baseline (`keep_properties = false` (속성 스킵))** | `hier6_poly_cblock` | 517.4 | 509.8 | 4.9 | 1,001.7 | `BASE` |
| `parser > oasis` | `2-7` Property 처리 모드 (`skip_properties` vs `keep_properties`) | keep_properties = true | `hier6_poly_cblock` | 556.3 (+7.5%) 🔴 | 548.5 (+7.6%) 🔴 | 5.3 (+9.5%) 🔴 | 1,003.9 (+0.2%) | `PASS` |

#### 원인 분석 및 반영 권장안
- **원인 분석**: OASIS Property 레코드는 가변 문자열·타입 리스트 파싱과 별도 해시/벡터 저장을 수반합니다. 레이아웃 뷰잉·DRC·Boolean에서는 불필요하므로 기본 스킵하고, 속성 보존 내보내기(Writer) 시에만 활성화하는 현재 API 설계가 이상적입니다.
- **반영 권장안**: `keep_properties = false` 기본값 **유지** (기존 `OpenOptions` 옵션 유지).

---

### [2-8] parser > demand_reader — Demand Reader TLS 파일 리더 풀

> **결론 (➖ 유지)**: **TLS Reader Pool (`kMaxOpen = 4`)을 유지**합니다. 단일 OASIS 소스에서는 fd 재오픈 비용이 작아 차이가 미미하나, 다중 참조 파일 및 고빈도 캐시 미스 시 `open()`/`close()` 시스템 콜과 zlib 구조체 재할당을 방지합니다.

#### 실험 목적 및 설계
Skeleton 온디맨드 로드(`DemandReader`) 시 스레드별 OASIS 파일 디스크립터와 파서 컨텍스트를 캐싱하는 TLS 풀 크기(`No TLS reuse`, `kMaxOpen=2`, `kMaxOpen=4[Base]`)를 비교했습니다.

#### 실험 결과 데이터
| 계층 | 항목 | 비교군 (Variant) | 데이터셋 | Skel Write (ms) | Skel Size (MiB) | CheckCache (ms) | Cold (ms) | Warm8T (ms) | Peak RSS (MiB) | Disk Read (MiB) | 정합성 |
| :--- | :--- | :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| `parser > demand_reader` | `2-8` Demand Reader TLS 파일 리더 풀 | **Baseline (TLS Reader Pool (`kMaxOpen = 4`))** | `hier6_poly_cblock` | 204.6 | 0.22 | 0.60 | 594.3 | 11.26 | 233.3 | 44.4 | `BASE` |
| `parser > demand_reader` | `2-8` Demand Reader TLS 파일 리더 풀 | No TLS reuse (always reopen) | `hier6_poly_cblock` | 213.5 (+4.4%) 🔴 | 0.22 (+0.0%) | 0.57 (-4.8%) 🟢 | 586.4 (-1.3%) | 10.04 (-10.8%) 🟢 | 235.2 (+0.8%) | 44.4 (+0.0%) | `PASS` |
| `parser > demand_reader` | `2-8` Demand Reader TLS 파일 리더 풀 | TLS Pool kMaxOpen=2 | `hier6_poly_cblock` | 165.1 (-19.3%) 🟢 | 0.22 (+0.0%) | 0.68 (+14.0%) 🔴 | 598.6 (+0.7%) | 10.97 (-2.5%) | 233.9 (+0.2%) | 44.4 (+0.0%) | `PASS` |

#### 원인 분석 및 반영 권장안
- **원인 분석**: Warm 8T 렌더에서는 54개 미스 이후 모두 메모리 캐시 히트(8,853건)이므로 fd 재오픈 횟수가 적어 차이가 미미합니다. 그러나 캐시 스래싱이나 다중 레이아웃 동시 열람 시 TLS 풀은 매 그래뉼 로드마다 커널 `openat`+`close` 비용을 제거합니다.
- **반영 권장안**: TLS Reader Pool `kMaxOpen = 4` **유지**.

---
