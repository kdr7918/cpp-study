# LayoutEngine 9-Layer OFAT 아키텍처 성능 비교 리포트

> **핵심 결론 (두괄식)**: 6-depth Polygon 위주 OASIS(`hier6_poly_cblock.oas` 165MB · `hier6_poly_plain.oas` 282MB) 및 실데이터(`soc_l.prod.oas`, `opc_l.prod.oas`) 기준 9개 계층 58개 세부 항목(총 **234건** OFAT 실측)을 평가한 결과, **기존 엔진 설계 40개 항목은 최적 유지(`➖ 유지`)**, **10개 항목은 기본값 반영(`🏆 채택`)**, **7개 항목은 API Config 노출(`⚖️ 트레이드오프`)**, **1개 항목 기각(`❌ 기각`)**으로 확정했습니다.
>
> **🏆 채택 10개 통합 빌드 End-to-End 개선 폭 (4개 데이터셋 정합성 100% `PASS`)**:
> - **Open 속도**: `hier6_poly_cblock` **-38.4%** (`517.4 → 318.6 ms`), `hier6_poly_plain` **-47.1%** (`531.4 → 280.9 ms`), `soc_l.prod` **-11.3%**, `opc_l.prod` **-1.2%**, API `Layout::Open` **-48.8%**
> - **렌더링 · 쿼리 · 피킹**: `Render Full` **-3.0%**, `Render Mid 1T` **-2.4%** (`soc_l` **-6.7%**), `Render 8T` **-5.0%**, `Box Query` **-6.2%**, `Point Query 50×` **-30.6%** (`soc_l` **-50.0%**, `opc_l` **-49.4%**)
> - **메모리 · Boolean · DRC · I/O**: Peak RSS **-7.4% (-74.5 MiB)**, Boolean Flat OR **-39.5%** / AND **-28.3%**, DRC Width **-64.5%** / Space **-71.3%** / Interact **-54.3%**, Snapshot Save **-30.1%** / Open **-9.3%**, OASIS Writer **-51.9%**, Edit Clip **-26.0%** / ChangeDBU **-33.8%**

---

## 문서 목차 (Layer별 분리 · 두괄식 구성)

각 Layer 문서는 **① 계층 핵심 결론 요약표 → ② 항목별 결론(두괄식) → ③ 실험 목적 및 설계 상세 설명 → ④ `계층`·`항목` 컬럼 분리 결과 데이터 테이블 → ⑤ 원인 분석 및 반영 권장안** 순으로 구성되어 있습니다.

| 구분 | 파일 | 포함 계층 및 핵심 내용 |
| :---: | :--- | :--- |
| **종합** | [`layout-engine-ofat-bench/00_OVERVIEW_AND_SUMMARY.md`](layout-engine-ofat-bench/00_OVERVIEW_AND_SUMMARY.md) | 최상위 결론 · 🏆 채택 10개 누적 검증 · 58개 전 항목 총괄표 · API Config 체계 · 환경/Baseline |
| **Layer 1** | [`layout-engine-ofat-bench/layer01_misc.md`](layout-engine-ofat-bench/layer01_misc.md) | `misc` — Arena/THP/청크 · 해시/Load Factor(`1-6` 🏆) · LZ4 Fast(`1-8` 🏆) · HW CRC32C · WorkerPool/LPT |
| **Layer 2** | [`layout-engine-ofat-bench/layer02_parser.md`](layout-engine-ofat-bench/layer02_parser.md) | `parser` — `pread`/mmap · 청크 입도 · CellOffsets · Raw Passthrough · CblockAhead · Demand Reader |
| **Layer 3** | [`layout-engine-ofat-bench/layer03_db.md`](layout-engine-ofat-bench/layer03_db.md) | `db` — 저장 모드 · Dedup 스코프/Bypass(`3-5` 🏆) · FindLayer(`3-7` 🏆) · Cache/LRU/Slab · R-Tree/Prefetch(`3-15` 🏆) |
| **Layer 4** | [`layout-engine-ofat-bench/layer04_geom.md`](layout-engine-ofat-bench/layer04_geom.md) | `geom` — Path BBox · Sutherland-Hodgman vs Exact Clip · Curve/Circle 테셀레이션 |
| **Layer 5** | [`layout-engine-ofat-bench/layer05_query_render.md`](layout-engine-ofat-bench/layer05_query_render.md) | `ops > query & render` — FastBoxXform · 격자 필터 · Single-Pass · PixelMask · LOD · 8T 분할 · QueryPoint(`5-8` 🏆) |
| **Layer 6** | [`layout-engine-ofat-bench/layer06_boolean.md`](layout-engine-ofat-bench/layer06_boolean.md) | `ops > boolean` — Auto vs Boost.Polygon · DSU 클러스터 · Noding(`6-3` 🏆) · Grid2D 타일링(`6-5` 🏆) · BooleanHier |
| **Layer 7** | [`layout-engine-ofat-bench/layer07_drc.md`](layout-engine-ofat-bench/layer07_drc.md) | `ops > drc` — 에지 페어 가속기 · CheckInteract 필터 · Global+Tiled(`7-3` 🏆) vs Local Merge(`FAIL` ❌) |
| **Layer 8** | [`layout-engine-ofat-bench/layer08_writer_edit.md`](layout-engine-ofat-bench/layer08_writer_edit.md) | `ops > writer & edit` — OASIS CBLOCK zlib L3(`8-1` 🏆) · 셀 병렬화(`8-2` ❌) · Edit 병렬화 |
| **Layer 9** | [`layout-engine-ofat-bench/layer09_api_runtime.md`](layout-engine-ofat-bench/layer09_api_runtime.md) | `api > runtime` — `PinLayoutFast` TLS Pin 캐시 · Interrupt 체크 주기 |

## 원시 측정 데이터
- [`layout-engine-ofat-bench/results.csv`](layout-engine-ofat-bench/results.csv) (전체 234건 CSV)
- [`layout-engine-ofat-bench/results.jsonl`](layout-engine-ofat-bench/results.jsonl) (전체 234건 JSONL)
- [`layout-engine-ofat-bench/baseline.json`](layout-engine-ofat-bench/baseline.json) (4개 데이터셋 Baseline JSON)
