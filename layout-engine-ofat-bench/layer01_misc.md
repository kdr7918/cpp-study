# Layer 1. `misc` — 메모리 할당 · 해시 · 압축 · 체크섬 · 동시성

> [← 전체 개요 및 누적 검증(00_OVERVIEW_AND_SUMMARY.md)](00_OVERVIEW_AND_SUMMARY.md)

## 1. 핵심 결론 요약 (두괄식)

`misc` 계층은 엔진 전 계층이 공유하는 기반 인프라(Arena 메모리 할당기, `RawBytePool`용 해시 테이블/함수, 디스크 캐시용 블록 압축 코덱 및 체크섬, 멀티스레드 `WorkerPool` 및 `ChunkPipeline`)를 담당합니다. 총 11개 항목(32개 비교군)을 OFAT 측정한 결과, **기존 엔진의 커스텀 Segmented `mmap` Double-Ended Arena, `wyhash`+Linear Probing, ARM64 HW `CRC32C`, LPT `ChunkPipeline` 설계가 압도적 최선임이 입증**되었으며, **`1-6` Load Factor 80%(-5.2% Peak RSS)**와 **`1-8` LZ4 Fast 프로파일(Snapshot 저장 -37.4%, 열기 -6.6%)** 2건을 기본값 반영(🏆 채택) 대상으로 도출했습니다.

| 계층 | 항목 | Baseline (기본값) | 최선 선택지 (Winner) | 핵심 성능 변화 | 최종 판정 |
| :--- | :--- | :--- | :--- | :--- | :---: |
| `misc > arena` | `1-1` 할당 백엔드 (Arena mmap vs glibc vs jemalloc) | Segmented `mmap` Arena | Segmented `mmap` Arena (Base) | Open 최선 (glibc +7.8%, jemalloc +4.4~13.5%), 단 jemalloc RSS -5.5~7.5% | **➖ 유지** |
| `misc > arena` | `1-2` HugePage(THP) 정책 | `MADV_HUGEPAGE` (≥2 MiB 청크) | `MADV_HUGEPAGE` ≥2 MiB (Base) | THP Never 대비 Open -10.7% (Never +11.9% 악화) | **➖ 유지** |
| `misc > arena` | `1-3` 청크 크기 및 Double-Ended 배치 | 2 MiB 청크, Double-ended (`Alloc↑ / AllocRaw↓`) | 2 MiB, Double-ended (Base) | 256KiB Open +19.3%, Single-ended Render Mid **+11.6%** | **➖ 유지** |
| `misc > hash` | `1-4` 해시 테이블 구현 (`RawBytePool`) | Open-Addressing Linear Probing | Open-Addressing Linear Probing (Base) | Robin Hood +3.3%, Quadratic +5.6%, `std::unordered_multimap` **+152.9%** | **➖ 유지** |
| `misc > hash` | `1-5` 해시 함수 (`RawBytePool`) | `wyhash` 64-bit | `wyhash` 64-bit (Base) | xxHash64 +4.7%, ARM64 HW CRC32C +9.8%, FNV-1a +11.9% | **➖ 유지** |
| `misc > hash` | `1-6` 해시 테이블 Load Factor | 70% (`7/10`) | **80% (`8/10`)** | Open 동등(+0.5%), **Peak RSS -5.2% (-51.7 MiB)** | **🏆 채택** |
| `misc > compression` | `1-7` 디스크 캐시 블록 압축 코덱 | 내장 LZ4 | LZ4 (속도 균형) / Zstd-1 (용량 절감) / Raw (초고속) | Raw Save -81%/Open -62%(용량 +57%) · Zstd-1 용량 -31%(Open +37%) | **⚖️ 트레이드오프** |
| `misc > compression` | `1-8` LZ4 내부 압축 프로파일 | `HashLog=14` (64 KiB), `SkipTriggerShift=6` | **LZ4 Fast (`HashLog=12`, `SkipTriggerShift=4`)** | **Snap Save -37.4%, Snap Open -6.6%** (파일 크기 +3.8%) | **🏆 채택** |
| `misc > checksum` | `1-9` CRC32C 백엔드 (ARM64 HW vs SW Slice-8) | ARM64 HW `CRC32C` (`HWCAP_CRC32`) | ARM64 HW `CRC32C` (Base) | Full Verify 22.7 ms vs SW 73.0 ms (**3.22× 고속**) | **➖ 유지** |
| `misc > concurrency` | `1-10` WorkerPool 스케줄링 및 Lease 풀 캐시 | Dynamic Grain + `WorkerPoolLease` 풀 캐시 | Dynamic Grain + Lease 풀 (Base) | Static 분할 Open +5.8%, No Lease Mid +2.7% | **➖ 유지** |
| `misc > concurrency` | `1-11` ChunkPipeline 작업 큐 정책 (LPT vs FIFO) | LPT (Largest-Processing-Time-First, 큰 청크 우선) | LPT Largest-First (Base) | FIFO 대비 Open -21.9% (FIFO **+28.0%** 악화) | **➖ 유지** |

---

## 2. 항목별 상세 실험 설명 및 결과 데이터

### [1-1] misc > arena — 할당 백엔드 (Arena mmap vs glibc vs jemalloc)

> **결론 (➖ 유지)**: 기본 **Segmented `mmap` Arena를 유지**합니다. 12스레드 병렬 Open에서 glibc `posix_memalign`(+7.8%) 및 `jemalloc`(+4.4~13.5%)보다 가장 빠릅니다. 단, 메모리 극한 환경에서는 코드 수정 없이 `LD_PRELOAD=libjemalloc.so.2`만으로 Peak RSS를 55~75 MiB(-5.5~7.5%) 줄일 수 있습니다.

#### 실험 목적 및 설계
LayoutEngine은 대량 도형 레코드와 PointList 바이트열을 수천만 번 할당하기 위해 청크 단위 범프 할당기(`misc::Arena`)를 사용합니다. 본 실험은 `Arena` 청크의 물리 메모리 공급 백엔드를 변경했을 때 Open 속도, 쿼리/렌더링 지역성, Peak RSS 변화를 검증합니다.
- **Baseline**: `mmap(MAP_PRIVATE | MAP_ANONYMOUS)`로 2 MiB 정렬 청크를 OS에서 직접 확보.
- **Arena(mmap) + `LD_PRELOAD` jemalloc**: Arena는 `mmap` 유지, 임시 `std::vector`/해시 버퍼 등 일반 힙 할당만 `jemalloc`으로 교체.
- **Heap `posix_memalign` (glibc)**: Arena 청크 할당 자체를 `mmap` 대신 glibc `posix_memalign`으로 교체.
- **Heap `posix_memalign` + jemalloc**: Arena 청크 및 일반 힙 할당 모두 `jemalloc`으로 통합.

#### 실험 결과 데이터
| 계층 | 항목 | 비교군 (Variant) | 데이터셋 | Open (ms) | Render Full (ms) | Render Mid (ms) | Box Query (ms) | Peak RSS (MiB) | 정합성 |
| :--- | :--- | :--- | :--- | ---: | ---: | ---: | ---: | ---: | :---: |
| `misc > arena` | `1-1` 할당 백엔드 (Arena mmap vs glibc vs jemalloc) | **Baseline (Segmented `mmap` Arena)** | `hier6_poly_cblock` | 517.4 | 636.5 | 32.30 | 6.07 | 1,001.7 | `BASE` |
| `misc > arena` | `1-1` 할당 백엔드 (Arena mmap vs glibc vs jemalloc) | Arena(mmap) + LD_PRELOAD jemalloc | `hier6_poly_cblock` | 540.1 (+4.4%) 🔴 | 626.4 (-1.6%) | 32.26 (-0.1%) | 6.54 (+7.8%) 🔴 | 947.1 (-5.5%) 🟢 | `PASS` |
| `misc > arena` | `1-1` 할당 백엔드 (Arena mmap vs glibc vs jemalloc) | Heap posix_memalign (glibc malloc) | `hier6_poly_cblock` | 557.9 (+7.8%) 🔴 | 630.5 (-0.9%) | 32.92 (+1.9%) | 6.49 (+6.8%) 🔴 | 969.3 (-3.2%) 🟢 | `PASS` |
| `misc > arena` | `1-1` 할당 백엔드 (Arena mmap vs glibc vs jemalloc) | Heap posix_memalign + jemalloc | `hier6_poly_cblock` | 587.2 (+13.5%) 🔴 | 630.0 (-1.0%) | 32.66 (+1.1%) | 6.51 (+7.2%) 🔴 | 926.8 (-7.5%) 🟢 | `PASS` |

#### 원인 분석 및 반영 권장안
- **원인 분석**: 12개 워커가 동시에 수백 MiB를 할당할 때 `mmap` 직결 청크는 allocator 전역/아레나 메타데이터 경합이 전혀 없고 즉시 2 MiB THP 정렬 주소를 받습니다. `jemalloc`은 스레드 로컬 임시 벡터(`std::vector`)의 glibc 힙 단편화를 억제해 Peak RSS를 55~75 MiB 낮추지만, 대용량 청크 할당 경로 오버헤드로 Open은 4.4~13.5% 느려집니다.
- **반영 권장안**: 엔진 코드 기본값은 Segmented `mmap` Arena **유지**. 메모리 절감이 우선인 배포 환경에서는 외부 실행 옵션(`LD_PRELOAD=libjemalloc.so.2`)으로 활용 권장.

---

### [1-2] misc > arena — HugePage(THP) 정책

> **결론 (➖ 유지)**: 2 MiB 이상 청크에 `MADV_HUGEPAGE`를 부여하는 **현재 정책을 유지**합니다. THP를 끄면(`MADV_NOHUGEPAGE`) 700 MiB+ Arena 접근 시 TLB 미스가 급증하여 Open 시간이 **+11.9%(+61.7 ms)** 악화됩니다.

#### 실험 목적 및 설계
ARM64(Cortex-X925)에서 4 KiB 기본 페이지로 700~1000 MiB DB 메모리를 순회하면 L2 TLB 엔트리 한계를 초과해 페이지 테이블 워크 지연이 발생합니다. `Arena` 청크 할당 직후 커널에 전달하는 `madvise` 힌트 정책을 비교했습니다.
- **Baseline**: 청크 크기 ≥ 2 MiB일 때 `madvise(MADV_HUGEPAGE)` 호출.
- **THP Always (`threshold=0`)**: 소형 청크 포함 모든 `mmap` 청크에 `MADV_HUGEPAGE` 호출.
- **THP Never (`MADV_NOHUGEPAGE`)**: THP 완전 비활성화.

#### 실험 결과 데이터
| 계층 | 항목 | 비교군 (Variant) | 데이터셋 | Open (ms) | Render Full (ms) | Render Mid (ms) | Box Query (ms) | Peak RSS (MiB) | 정합성 |
| :--- | :--- | :--- | :--- | ---: | ---: | ---: | ---: | ---: | :---: |
| `misc > arena` | `1-2` HugePage(THP) 정책 | **Baseline (`MADV_HUGEPAGE` (≥2 MiB 청크))** | `hier6_poly_cblock` | 517.4 | 636.5 | 32.30 | 6.07 | 1,001.7 | `BASE` |
| `misc > arena` | `1-2` HugePage(THP) 정책 | THP Always (threshold=0) | `hier6_poly_cblock` | 526.4 (+1.7%) | 634.0 (-0.4%) | 31.93 (-1.1%) | 6.61 (+8.9%) 🔴 | 994.2 (-0.7%) | `PASS` |
| `misc > arena` | `1-2` HugePage(THP) 정책 | THP Never (MADV_NOHUGEPAGE) | `hier6_poly_cblock` | 579.1 (+11.9%) 🔴 | 630.0 (-1.0%) | 32.71 (+1.3%) | 6.47 (+6.6%) 🔴 | 982.8 (-1.9%) | `PASS` |

#### 원인 분석 및 반영 권장안
- **원인 분석**: 2 MiB Transparent HugePage는 4 KiB 대비 TLB 커버리지를 512배 확장합니다. `THP Never`에서는 대용량 DB 빌드 및 R-Tree 정렬 시 TLB 미스로 +62 ms 손실이 발생하며, 반대로 2 MiB 미만 소형 청크까지 `THP Always`를 적용하면 커널의 불필요한 hugepage 승격 시도로 Open이 +1.7% 소폭 느려집니다.
- **반영 권장안**: 2 MiB 임계값 기반 `MADV_HUGEPAGE` 정책 **유지**.

---

### [1-3] misc > arena — 청크 크기 및 Double-Ended 배치

> **결론 (➖ 유지)**: **2 MiB 청크 + Double-Ended(`Alloc↑ / AllocRaw↓`) 배치를 반드시 유지**합니다. 특히 Double-Ended를 Single-Ended로 합치면 **Render Mid +11.6%, Box Query +11.5% 급락**하여 캐시라인 분리 설계의 핵심 효과가 실측 입증되었습니다.

#### 실험 목적 및 설계
`misc::Arena`는 한 청크 안에서 앞쪽(`cur_↑`)에는 고정 크기 정렬 도형 레코드(POD)를, 뒤쪽(`end_↓`)에는 가변 길이 raw PointList/Repetition 바이트열을 마주보며 채우는 Double-Ended 구조를 사용합니다. 청크 크기(256 KiB, 512 KiB, 2 MiB[Base], 8 MiB, 16 MiB)와 Double-Ended vs Single-Ended(`AllocRaw`를 `Alloc`으로 통합)를 비교했습니다.

#### 실험 결과 데이터
| 계층 | 항목 | 비교군 (Variant) | 데이터셋 | Open (ms) | Render Full (ms) | Render Mid (ms) | Box Query (ms) | Peak RSS (MiB) | 정합성 |
| :--- | :--- | :--- | :--- | ---: | ---: | ---: | ---: | ---: | :---: |
| `misc > arena` | `1-3` 청크 크기 및 Double-Ended 배치 | **Baseline (2 MiB 청크, Double-ended (`Alloc↑ / AllocRaw↓`))** | `hier6_poly_cblock` | 517.4 | 636.5 | 32.30 | 6.07 | 1,001.7 | `BASE` |
| `misc > arena` | `1-3` 청크 크기 및 Double-Ended 배치 | Chunk 256KiB | `hier6_poly_cblock` | 617.2 (+19.3%) 🔴 | 636.5 (+0.0%) | 33.26 (+3.0%) | 6.63 (+9.1%) 🔴 | 979.8 (-2.2%) | `PASS` |
| `misc > arena` | `1-3` 청크 크기 및 Double-Ended 배치 | Chunk 512KiB | `hier6_poly_cblock` | 580.5 (+12.2%) 🔴 | 634.2 (-0.4%) | 32.05 (-0.8%) | 6.54 (+7.7%) 🔴 | 994.6 (-0.7%) | `PASS` |
| `misc > arena` | `1-3` 청크 크기 및 Double-Ended 배치 | Chunk 8MiB | `hier6_poly_cblock` | 542.7 (+4.9%) 🔴 | 627.2 (-1.5%) | 32.15 (-0.5%) | 6.47 (+6.6%) 🔴 | 998.2 (-0.4%) | `PASS` |
| `misc > arena` | `1-3` 청크 크기 및 Double-Ended 배치 | Chunk 16MiB | `hier6_poly_cblock` | 510.1 (-1.4%) | 636.8 (+0.1%) | 33.00 (+2.2%) | 6.56 (+8.0%) 🔴 | 1,012.3 (+1.1%) | `PASS` |
| `misc > arena` | `1-3` 청크 크기 및 Double-Ended 배치 | Single-ended (AllocRaw->Alloc) | `hier6_poly_cblock` | 529.8 (+2.4%) | 637.9 (+0.2%) | 36.06 (+11.6%) 🔴 | 6.77 (+11.5%) 🔴 | 1,003.7 (+0.2%) | `PASS` |

#### 원인 분석 및 반영 권장안
- **원인 분석**: 256~512 KiB 소형 청크는 잦은 `mmap` 시스템 콜과 2 MiB THP 미적용으로 Open이 +12.2~19.3% 악화됩니다. 16 MiB는 Open -1.4%로 소폭 빠르지만 RSS +1.1%·Render Mid +2.2%로 실익이 없습니다. Single-Ended로 변경하면 쿼리/렌더링 시 BBox만 읽는 고정 도형 레코드 사이에 가변 바이트열이 끼어들어 CPU L1/L2 캐시라인 유효 밀도가 떨어져 Render Mid와 Box Query가 11.5% 이상 느려집니다.
- **반영 권장안**: 2 MiB 청크 + Double-Ended 배치 **유지**.

---

### [1-4] misc > hash — 해시 테이블 구현 (`RawBytePool`)

> **결론 (➖ 유지)**: **Open-Addressing Linear Probing을 유지**합니다. 표준 `std::unordered_multimap` 대비 **2.53배 빠르고**, Robin Hood(+3.3%)와 Quadratic Probing(+5.6%)보다도 우수합니다.

#### 실험 목적 및 설계
DB 빌드 중 `RawBytePool`은 수백만 개의 PointList·Repetition 바이트열을 중복 제거하기 위해 해시 테이블을 집중적으로 조회·삽입합니다. 해시 충돌 해결 전략별 Open 속도 및 Peak RSS를 비교했습니다.
- **Baseline**: 16B 슬롯 배열 기반 Open-Addressing Linear Probing.
- **Quadratic Probing**: 삼각수 오프셋(`slot = (slot + step) & mask`) 탐사.
- **Robin Hood Hashing**: PSL(Probe Sequence Length)을 추적해 긴 프로브 엔트리 우선 배치.
- **`std::unordered_multimap`**: STL 체이닝 노드 기반 해시 테이블.

#### 실험 결과 데이터
| 계층 | 항목 | 비교군 (Variant) | 데이터셋 | Open (ms) | Parse (ms) | Peak RSS (MiB) | RawPool (MiB) | 정합성 |
| :--- | :--- | :--- | :--- | ---: | ---: | ---: | ---: | :---: |
| `misc > hash` | `1-4` 해시 테이블 구현 (`RawBytePool`) | **Baseline (Open-Addressing Linear Probing)** | `hier6_poly_cblock` | 517.4 | 509.8 | 1,001.7 | 142.6 | `BASE` |
| `misc > hash` | `1-4` 해시 테이블 구현 (`RawBytePool`) | Quadratic Probing (RawBytePool) | `hier6_poly_cblock` | 546.4 (+5.6%) 🔴 | 539.0 (+5.7%) 🔴 | 1,000.4 (-0.1%) | 142.6 (+0.0%) | `PASS` |
| `misc > hash` | `1-4` 해시 테이블 구현 (`RawBytePool`) | Robin Hood Hashing (RawBytePool) | `hier6_poly_cblock` | 534.3 (+3.3%) 🔴 | 528.2 (+3.6%) 🔴 | 1,018.4 (+1.7%) | 142.6 (+0.0%) | `PASS` |
| `misc > hash` | `1-4` 해시 테이블 구현 (`RawBytePool`) | std::unordered_multimap (RawBytePool) | `hier6_poly_cblock` | 1,308.7 (+152.9%) 🔴 | 1,153.3 (+126.2%) 🔴 | 1,018.9 (+1.7%) | 142.6 (+0.0%) | `PASS` |

#### 원인 분석 및 반영 권장안
- **원인 분석**: Linear Probing은 충돌 시 인접한 같은 64B 캐시라인의 다음 슬롯을 순차 참조하므로 하드웨어 프리페처 친화성이 극대화됩니다. Robin Hood는 삽입 시 슬롯 스왑(write traffic)이 늘어나고, `std::unordered_multimap`은 노드마다 힙 할당과 포인터 체이싱이 발생해 Open이 517ms→1,309ms(+152.9%)로 붕괴합니다.
- **반영 권장안**: Open-Addressing Linear Probing **유지**.

---

### [1-5] misc > hash — 해시 함수 (`RawBytePool`)

> **결론 (➖ 유지)**: **`wyhash` 64-bit를 유지**합니다. Polygon PointList처럼 짧은 바이트열(20~80B)에서 `xxHash64`(+4.7%), ARM64 HW `CRC32C`(+9.8%), `FNV-1a`(+11.9%)보다 가장 빠릅니다.

#### 실험 목적 및 설계
`RawBytePool`의 바이트열 키(주로 20~120B 길이의 OASIS Raw PointList)에 적용하는 비암호화 해시 함수를 비교했습니다.
- **Baseline**: 128-bit `umulh` 기반 `wyhash`.
- **xxHash64-style**: 32B 스트라이프 누적 + 64-bit avalanche 믹서.
- **ARM64 HW CRC32C hash**: `__crc32cd`/`__crc32cw` 하드웨어 명령어 기반 해시.
- **FNV-1a 64-bit**: 1바이트 단위 순차 XOR-Multiply.

#### 실험 결과 데이터
| 계층 | 항목 | 비교군 (Variant) | 데이터셋 | Open (ms) | Parse (ms) | Peak RSS (MiB) | RawPool (MiB) | 정합성 |
| :--- | :--- | :--- | :--- | ---: | ---: | ---: | ---: | :---: |
| `misc > hash` | `1-5` 해시 함수 (`RawBytePool`) | **Baseline (`wyhash` 64-bit)** | `hier6_poly_cblock` | 517.4 | 509.8 | 1,001.7 | 142.6 | `BASE` |
| `misc > hash` | `1-5` 해시 함수 (`RawBytePool`) | FNV-1a 64-bit | `hier6_poly_cblock` | 579.3 (+11.9%) 🔴 | 569.8 (+11.8%) 🔴 | 1,003.3 (+0.2%) | 142.6 (+0.0%) | `PASS` |
| `misc > hash` | `1-5` 해시 함수 (`RawBytePool`) | xxHash64-style stripe mixer | `hier6_poly_cblock` | 541.8 (+4.7%) 🔴 | 532.7 (+4.5%) 🔴 | 1,004.6 (+0.3%) | 142.6 (+0.0%) | `PASS` |
| `misc > hash` | `1-5` 해시 함수 (`RawBytePool`) | ARM64 HW CRC32C hash | `hier6_poly_cblock` | 568.1 (+9.8%) 🔴 | 560.2 (+9.9%) 🔴 | 995.4 (-0.6%) | 142.6 (+0.0%) | `PASS` |

#### 원인 분석 및 반영 권장안
- **원인 분석**: `wyhash`는 16~48B 단문 입력에서 루프 없이 1~2회의 64×64→128-bit 곱셈(`mul`+`umulh`)으로 즉시 높은 분포 품질을 생성합니다. `FNV-1a`는 1바이트 직렬 의존 체인이 길고, HW `CRC32C`는 32-bit 결과 폭 확장 및 짧은 길이 분기 오버헤드로 `wyhash`보다 느립니다.
- **반영 권장안**: `wyhash` 64-bit **유지**.

---

### [1-6] misc > hash — 해시 테이블 Load Factor

> **결론 (🏆 채택)**: **Load Factor를 70% → 80%(`kLoadFactorNum = 8`)로 상향 채택**합니다. Open 속도는 사실상 동일(+0.5%, 517.4→519.9 ms)하면서 12개 워커의 해시 테이블 리사이즈 1단계를 억제해 **Peak RSS를 51.7 MiB(-5.2%) 절감**합니다.

#### 실험 목적 및 설계
`RawBytePool::Grow()`의 리사이즈 임계 Load Factor(`misc::hash_table::kLoadFactorNum / kLoadFactorDen`)를 50%, 60%, 70%(Base), 80%, 85%로 변경하며 Open 속도와 Peak RSS 변화를 측정했습니다.

#### 실험 결과 데이터
| 계층 | 항목 | 비교군 (Variant) | 데이터셋 | Open (ms) | Parse (ms) | Peak RSS (MiB) | RawPool (MiB) | 정합성 |
| :--- | :--- | :--- | :--- | ---: | ---: | ---: | ---: | :---: |
| `misc > hash` | `1-6` 해시 테이블 Load Factor | **Baseline (70% (`7/10`))** | `hier6_poly_cblock` | 517.4 | 509.8 | 1,001.7 | 142.6 | `BASE` |
| `misc > hash` | `1-6` 해시 테이블 Load Factor | Load Factor 50% | `hier6_poly_cblock` | 523.9 (+1.3%) | 519.8 (+2.0%) | 1,097.5 (+9.6%) 🔴 | 142.6 (+0.0%) | `PASS` |
| `misc > hash` | `1-6` 해시 테이블 Load Factor | Load Factor 60% | `hier6_poly_cblock` | 534.3 (+3.3%) 🔴 | 530.2 (+4.0%) 🔴 | 1,097.9 (+9.6%) 🔴 | 142.6 (+0.0%) | `PASS` |
| `misc > hash` | `1-6` 해시 테이블 Load Factor | Load Factor 80% | `hier6_poly_cblock` | 519.9 (+0.5%) | 512.4 (+0.5%) | 950.0 (-5.2%) 🟢 | 142.6 (+0.0%) | `PASS` |
| `misc > hash` | `1-6` 해시 테이블 Load Factor | Load Factor 85% | `hier6_poly_cblock` | 540.4 (+4.4%) 🔴 | 529.6 (+3.9%) 🔴 | 925.2 (-7.6%) 🟢 | 142.6 (+0.0%) | `PASS` |

#### 원인 분석 및 반영 권장안
- **원인 분석**: 2의 거듭제곱 크기 해시 테이블에서는 70% 임계값 직후 2배 증설이 12개 워커에서 동시 발생해 수십 MiB의 일시적 RSS 스파이크를 만듭니다. 80%는 `wyhash`의 균일 분포 덕분에 평균 프로브 길이가 1~2슬롯 증가에 그쳐 Open 손실 없이 테이블 크기를 절반으로 억제합니다. 85%부터는 클러스터링으로 Open이 +4.4% 느려집니다.
- **반영 권장안**: `src/misc/constants.h`의 `kLoadFactorNum`을 `7 → 8`로 기본값 변경 **🏆 채택** (Section 3 누적 빌드에 포함).

---

### [1-7] misc > compression — 디스크 캐시 블록 압축 코덱

> **결론 (⚖️ 트레이드오프)**: 기본 코덱은 **내장 LZ4(의존성 0, 빠른 열기)를 유지**하되, 스토리지 절약이 중요하면 **`Zstd-1`(용량 -30.5%, 저장 동등)**, 초고속 NVMe 환경이면 **`Raw`(저장 -81.2%, 열기 -62.3%)**를 선택할 수 있게 **API Config 옵션 노출을 권장**합니다.

#### 실험 목적 및 설계
Disk Cache(`Snapshot` 및 `Skeleton` 캐시 파일 `.hldc`) 블록 직렬화 시 사용하는 압축 코덱을 비교했습니다.
- **Baseline**: 내장 LZ4 블록 코덱.
- **Raw (No Compression)**: `--compress-cache 0` 무압축 직렬화.
- **Zstd (level 1 / level 3)**: 시스템 `libzstd` 연동.
- **zlib (level 1)**: 시스템 `zlib` 연동.

#### 실험 결과 데이터
| 계층 | 항목 | 비교군 (Variant) | 데이터셋 | Snap Save (ms) | Snap Open (ms) | Snap Size (MiB) | CheckCache (ms) | Skel Warm8T (ms) | 정합성 |
| :--- | :--- | :--- | :--- | ---: | ---: | ---: | ---: | ---: | :---: |
| `misc > compression` | `1-7` 디스크 캐시 블록 압축 코덱 | **Baseline (내장 LZ4)** | `hier6_poly_cblock` | 1,291.8 | 592.4 | 460.9 | 0.60 | 11.26 | `BASE` |
| `misc > compression` | `1-7` 디스크 캐시 블록 압축 코덱 | Zstd (level 1) | `hier6_poly_cblock` | 1,273.8 (-1.4%) | 813.5 (+37.3%) 🔴 | 320.1 (-30.5%) 🟢 | 0.51 (-14.4%) 🟢 | 11.64 (+3.4%) 🔴 | `PASS` |
| `misc > compression` | `1-7` 디스크 캐시 블록 압축 코덱 | Zstd (level 3) | `hier6_poly_cblock` | 2,182.0 (+68.9%) 🔴 | 829.5 (+40.0%) 🔴 | 311.5 (-32.4%) 🟢 | 0.24 (-59.8%) 🟢 | 10.20 (-9.5%) 🟢 | `PASS` |
| `misc > compression` | `1-7` 디스크 캐시 블록 압축 코덱 | zlib (level 1) | `hier6_poly_cblock` | 6,369.9 (+393.1%) 🔴 | 1,910.2 (+222.4%) 🔴 | 311.2 (-32.5%) 🟢 | 0.55 (-8.8%) 🟢 | 11.75 (+4.4%) 🔴 | `PASS` |
| `misc > compression` | `1-7` 디스크 캐시 블록 압축 코덱 | Raw (No Compression) | `hier6_poly_cblock` | 242.6 (-81.2%) 🟢 | 223.5 (-62.3%) 🟢 | 722.2 (+56.7%) 🔴 | 4.63 (+673.8%) 🔴 | 11.00 (-2.3%) | `PASS` |

#### 원인 분석 및 반영 권장안
- **원인 분석**: Snapshot 캐시(460.9 MiB)는 4 MiB 블록 단위 병렬 압축/해제를 수행합니다. `Raw`는 CPU 압축 비용이 0이라 가장 빠르지만 722.2 MiB(+56.7%)를 차지합니다. `Zstd-1`은 LZ4와 동일한 저장 속도(1273.8 vs 1291.8ms)로 크기를 320.1 MiB(-30.5%)까지 압축하지만 해제(Open)가 813.5ms(+37.3%)로 느려집니다. `zlib-1`은 저장 5배·열기 3.2배 느려 캐시 용도로 부적합합니다.
- **반영 권장안**: **⚖️ 트레이드오프** — 기본값은 내장 LZ4 Fast(`1-8`) 유지, `DiskCacheSaveOptions::codec` (`kLz4` / `kZstd` / `kNone`) 옵션 제공 권장.

---

### [1-8] misc > compression — LZ4 내부 압축 프로파일

> **결론 (🏆 채택)**: **LZ4 Fast (`kHashLog=12`, `kSkipTriggerShift=4`)를 기본값으로 채택**합니다. Snapshot 저장을 **-37.4%(1,291.8→808.7 ms)**, 열기를 **-6.6%(592.4→553.4 ms)** 동시 가속하며 파일 크기 증가는 +3.8%(17.5 MiB)에 불과합니다.

#### 실험 목적 및 설계
내장 `src/misc/lz4-block.cpp` 압축기의 해시 테이블 크기(`kHashLog`)와 비압축 구간 가속 시프트(`kSkipTriggerShift`)를 조정해 압축 속도·해제 속도·압축률 균형을 비교했습니다.
- **Baseline**: `kHashLog=14` (16K 엔트리, 64 KiB), `kSkipTriggerShift=6`.
- **LZ4 Fast**: `kHashLog=12` (4K 엔트리, 16 KiB — L1D 캐시 완전 상주), `kSkipTriggerShift=4`.
- **LZ4 Dense**: `kHashLog=16` (64K 엔트리, 256 KiB), `kSkipTriggerShift=7`.

#### 실험 결과 데이터
| 계층 | 항목 | 비교군 (Variant) | 데이터셋 | Snap Save (ms) | Snap Open (ms) | Snap Size (MiB) | CheckCache (ms) | Skel Warm8T (ms) | 정합성 |
| :--- | :--- | :--- | :--- | ---: | ---: | ---: | ---: | ---: | :---: |
| `misc > compression` | `1-8` LZ4 내부 압축 프로파일 | **Baseline (`HashLog=14` (64 KiB), `SkipTriggerShift=6`)** | `hier6_poly_cblock` | 1,291.8 | 592.4 | 460.9 | 0.60 | 11.26 | `BASE` |
| `misc > compression` | `1-8` LZ4 내부 압축 프로파일 | LZ4 Fast (HashLog=12, SkipShift=4) | `hier6_poly_cblock` | 808.7 (-37.4%) 🟢 | 553.4 (-6.6%) 🟢 | 478.4 (+3.8%) 🔴 | 0.53 (-11.4%) 🟢 | 11.49 (+2.0%) | `PASS` |
| `misc > compression` | `1-8` LZ4 내부 압축 프로파일 | LZ4 Dense (HashLog=16, SkipShift=7) | `hier6_poly_cblock` | 1,758.2 (+36.1%) 🔴 | 632.9 (+6.8%) 🔴 | 453.6 (-1.6%) | 0.51 (-14.2%) 🟢 | 11.05 (-1.8%) | `PASS` |

#### 원인 분석 및 반영 권장안
- **원인 분석**: Layout DB의 고정 레코드·R-Tree 배열에는 비압축성 좌표/포인터가 많아 `SkipTriggerShift=4`로 미스 구간을 빠르게 건너뛰고, 16 KiB 해시 테이블이 Cortex-X925 64 KiB L1D 캐시에 완전히 상주하면서 압축 속도가 1.60배 향상되었습니다. `LZ4 Dense`는 256 KiB 테이블이 L1D를 넘쳐 저장이 +36.1% 느려지면서 용량 이득은 -1.6%에 그쳤습니다.
- **반영 권장안**: `src/misc/lz4-block.cpp`의 `kHashLog=12`, `kSkipTriggerShift=4` 기본값 반영 **🏆 채택** (Section 3 누적 빌드에 포함).

---

### [1-9] misc > checksum — CRC32C 백엔드 (ARM64 HW vs SW Slice-8)

> **결론 (➖ 유지)**: **런타임 HW CRC32C 자동 디스패치를 유지**합니다. 165 MB 전체 파일 검증(`full_verify`)에서 SW Slice-8(73.0 ms) 대비 **3.22배 빠른 22.7 ms**를 달성하며, Snapshot 저장(-18.8%)·열기(-24.9%) 블록 체크섬도 대폭 가속합니다.

#### 실험 목적 및 설계
디스크 캐시 무결성 검증(`CheckCache` 및 블록 CRC32C)에 사용되는 체크섬 백엔드를 `--full-verify 1`(165 MB 전체 해시) 조건에서 비교했습니다.
- **HW ARM64 CRC32C**: `HWCAP_CRC32` 감지 시 `__crc32cd` 하드웨어 명령어 실행.
- **SW Slice-8**: 8×256 LUT 기반 소프트웨어 폴백 강제.

#### 실험 결과 데이터
| 계층 | 항목 | 비교군 (Variant) | 데이터셋 | Snap Save (ms) | Snap Open (ms) | Snap Size (MiB) | CheckCache (ms) | Skel Warm8T (ms) | 정합성 |
| :--- | :--- | :--- | :--- | ---: | ---: | ---: | ---: | ---: | :---: |
| `misc > checksum` | `1-9` CRC32C 백엔드 (ARM64 HW vs SW Slice-8) | **Baseline (ARM64 HW `CRC32C` (`HWCAP_CRC32`))** | `hier6_poly_cblock` | 1,291.8 | 592.4 | 460.9 | 0.60 | 11.26 | `BASE` |
| `misc > checksum` | `1-9` CRC32C 백엔드 (ARM64 HW vs SW Slice-8) | SW Slice-8 (Full Verify) | `hier6_poly_cblock` | 1,557.5 (+20.6%) 🔴 | 794.3 (+34.1%) 🔴 | 460.9 (+0.0%) | 73.01 (+12088.1%) 🔴 | 10.29 (-8.6%) 🟢 | `PASS` |
| `misc > checksum` | `1-9` CRC32C 백엔드 (ARM64 HW vs SW Slice-8) | HW ARM64 CRC32C (Full Verify) | `hier6_poly_cblock` | 1,264.1 (-2.1%) | 596.6 (+0.7%) | 460.9 (+0.0%) | 22.69 (+3687.6%) 🔴 | 11.28 (+0.2%) | `PASS` |

#### 원인 분석 및 반영 권장안
- **원인 분석**: ARMv8/v9 `crc32cx` 명령어는 단일 사이클 파이프라인으로 8바이트를 처리하는 반면, SW Slice-8은 바이트당 8회 LUT 로드 및 XOR 시프트가 필요해 3.2배 이상 느립니다.
- **반영 권장안**: 런타임 HW `CRC32C` 자동 디스패치(미지원 CPU만 SW Slice-8 폴백) **유지**.

---

### [1-10] misc > concurrency — WorkerPool 스케줄링 및 Lease 풀 캐시

> **결론 (➖ 유지)**: **Dynamic Work-Stealing Grain + `WorkerPoolLease` 재사용 풀을 유지**합니다. Static 1-block 분할은 셀 불균형으로 Open +5.8% 저하, Lease 풀 비활성화는 매 쿼리/빌드마다 스레드 재생성 비용으로 Render Mid +2.7% 저하가 발생합니다.

#### 실험 목적 및 설계
`misc::WorkerPool::ForEach`의 태스크 분배 전략과 `WorkerPoolLease` 스레드풀 캐시 유무를 비교했습니다.
- **Baseline**: `workers × 4` 동적 그레인 + 최대 4개 풀 캐시(`WorkerPoolLease`).
- **Static Partition (1 block/worker)**: 워커당 고정 1개 구간 정적 분할.
- **Fine Dynamic (32 blocks/worker)**: 초세밀 동적 분할.
- **No Pool Lease Cache (`kMaxCachedPools=0`)**: 호출마다 스레드풀 신규 생성·파괴.

#### 실험 결과 데이터
| 계층 | 항목 | 비교군 (Variant) | 데이터셋 | Open (ms) | Render Full (ms) | Render Mid (ms) | Box Query (ms) | Peak RSS (MiB) | 정합성 |
| :--- | :--- | :--- | :--- | ---: | ---: | ---: | ---: | ---: | :---: |
| `misc > concurrency` | `1-10` WorkerPool 스케줄링 및 Lease 풀 캐시 | **Baseline (Dynamic Grain + `WorkerPoolLease` 풀 캐시)** | `hier6_poly_cblock` | 517.4 | 636.5 | 32.30 | 6.07 | 1,001.7 | `BASE` |
| `misc > concurrency` | `1-10` WorkerPool 스케줄링 및 Lease 풀 캐시 | Static Partition (1 block/worker) | `hier6_poly_cblock` | 547.5 (+5.8%) 🔴 | 631.2 (-0.8%) | 32.88 (+1.8%) | 6.55 (+7.8%) 🔴 | 991.9 (-1.0%) | `PASS` |
| `misc > concurrency` | `1-10` WorkerPool 스케줄링 및 Lease 풀 캐시 | Fine Dynamic (32 blocks/worker) | `hier6_poly_cblock` | 525.0 (+1.5%) | 634.3 (-0.3%) | 32.10 (-0.6%) | 6.60 (+8.7%) 🔴 | 1,004.1 (+0.2%) | `PASS` |
| `misc > concurrency` | `1-10` WorkerPool 스케줄링 및 Lease 풀 캐시 | No Pool Lease Cache (kMaxCachedPools=0) | `hier6_poly_cblock` | 523.0 (+1.1%) | 639.5 (+0.5%) | 33.18 (+2.7%) | 6.69 (+10.1%) 🔴 | 1,005.4 (+0.4%) | `PASS` |

#### 원인 분석 및 반영 권장안
- **원인 분석**: OASIS 레이아웃은 셀 크기 편차가 극심하므로 Static 분할은 큰 셀을 맡은 워커의 tail latency로 +5.8% 손실이 발생합니다. Fine Dynamic(32×)은 원자적 카운터 경합이 소폭 늘어 +1.5% 느리며, Lease 풀 미사용은 짧은 8T 렌더·머지 호출에서 pthread 생성 비용이 노출됩니다.
- **반영 권장안**: 현재 Dynamic Grain + `WorkerPoolLease` 풀 캐시 **유지**.

---

### [1-11] misc > concurrency — ChunkPipeline 작업 큐 정책 (LPT vs FIFO)

> **결론 (➖ 유지)**: **LPT(Largest-First) 스케줄링을 반드시 유지**합니다. 단순 파일 도착 순서(FIFO)로 변경하면 Open 시간이 **517.4 → 662.2 ms (+28.0%, +145 ms)** 급락합니다.

#### 실험 목적 및 설계
병렬 파싱 단계에서 계획된 OASIS 청크들(53개)을 12개 워커에 투입하는 우선순위 큐 정책을 비교했습니다.
- **Baseline**: 바이트 크기 내림차순(LPT)으로 거대 셀/청크를 먼저 워커에 투입.
- **FIFO (Arrival Order)**: 파일 오프셋 순(도착 순)으로 투입.

#### 실험 결과 데이터
| 계층 | 항목 | 비교군 (Variant) | 데이터셋 | Open (ms) | Parse (ms) | Peak RSS (MiB) | RawPool (MiB) | 정합성 |
| :--- | :--- | :--- | :--- | ---: | ---: | ---: | ---: | :---: |
| `misc > concurrency` | `1-11` ChunkPipeline 작업 큐 정책 (LPT vs FIFO) | **Baseline (LPT (Largest-Processing-Time-First, 큰 청크 우선))** | `hier6_poly_cblock` | 517.4 | 509.8 | 1,001.7 | 142.6 | `BASE` |
| `misc > concurrency` | `1-11` ChunkPipeline 작업 큐 정책 (LPT vs FIFO) | FIFO (Arrival Order) | `hier6_poly_cblock` | 662.2 (+28.0%) 🔴 | 654.3 (+28.3%) 🔴 | 977.8 (-2.4%) | 142.6 (+0.0%) | `PASS` |

#### 원인 분석 및 반영 권장안
- **원인 분석**: `hier6_poly_cblock.oas`의 `L4_MACRO_00`(2.32M Polygon)처럼 거대 셀이 파일 후반에 배치된 경우, FIFO는 나머지 11개 워커가 모두 유휴 상태가 된 뒤 마지막 1개 워커가 거대 셀을 혼자 처리하는 심각한 Straggler 병목을 유발합니다.
- **반영 권장안**: LPT Largest-First 큐 정책 **유지**.

---
