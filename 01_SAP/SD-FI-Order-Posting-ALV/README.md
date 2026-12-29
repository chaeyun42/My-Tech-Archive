# ZSD_ORDER_FI_ALV

SD 주문 조회 결과를 바탕으로 MM 재고 가용성 선검증과 FI 사전 검증 통제, 모의 FI 전표(`90...`) 채번 및 상태 저장을 수행하는 SAP ABAP 모듈화 ALV 리포트입니다. 별도 확장 트랙으로 동일 도메인 스냅샷(`zsd_order_snapshot`, `zfi_log`, `ERNAM` 마스킹, 50자 적요 규칙) 기반의 읽기 전용 Text-to-SQL 프로토타입(`query_guard.py`, `run_agent.py`, `audit_log.jsonl`)을 구현·검증했습니다.

## 1. 한 줄 요약 및 시작 이유
- **한 줄 요약:** `VBAK`, `VBAP`, `KNA1`, `MAKT`와 `ZSD_ORDER`를 Open SQL 조인으로 연계해 회계 처리 상태를 조회하고, `CHECK_MM_AVAILABILITY`·`CHECK_FI_PRECONDITIONS` 검증 후 모의 전표(`90...`) 채번 및 상태(`'C'`, `'E'`)를 저장·갱신하는 모듈화 ALV 리포트
- **시작 이유:** ABAP 모듈화 구조(선택 화면, 0100 스크린 PBO/PAI, Include 분리, ALV 이벤트·갱신)와 SD–MM–FI 연계 흐름, 전기 전 데이터 무결성 통제를 검증하기 위해 구현
- **구현 범위 및 한계:**
  - ABAP 리포트는 학습/모의 구현으로 `MARC`/`MARD` 기반 가용성 선검증까지 반영했으며, `BAPI_GOODSMVT_CREATE`, 실제 FI 기표 BAPI, `T001B` 기간 통제, PP 생산 오더 로직은 미포함
  - AI/AX 확장 트랙은 실 ECC·BTP AI Core·Joule 연동이 아닌 로컬 SQLite 스냅샷 및 API 기반 프로토타입 수준으로 제한됨

## 2. 프로그램 및 연계 구성
- `ZSD_ORDER_FI_ALV_main`: 메인 리포트 및 `START-OF-SELECTION` 실행 흐름
- `TOP` / `S01` / `C01`: 전역 선언(`WERKS`, `LGORT`, `MM_OK`), 셀렉션 스크린(`s_vbeln`, `s_kunnr`, `s_budat`, `s_status`), `DOUBLE_CLICK` 이벤트 핸들러
- `O01` / `I01`: 스크린 0100 PBO/PAI 및 `USER_COMMAND_0100` 명령 분기(`POST_FI` → `get_data` → `refresh_grid` 단일화)
- `F01`: 조회, 필드 카탈로그/레이아웃(`gs_stable`), `CHECK_MM_AVAILABILITY`, `CHECK_FI_PRECONDITIONS`, 모의 전표 처리, AX 적요(AI/규칙 Fallback·50자 제한), ALV 출력·갱신
- `SCREEN_0100`: ALV 컨테이너 및 사용자 커맨드 화면 정의(레포지토리 파일명 `SCRREN 0100` → `SCREEN_0100` 정리 대상)
- **AX 연계 프로토타입(로컬 검증):** `mfg_erp.db` 스냅샷 대상 읽기 전용 질의 에이전트(`query_guard.py` 금지어 차단, SQLite `set_authorizer`, `MAX_RETRIES=2` 자동 교정, `audit_log.jsonl` 기록, 규칙 기반 폴백)

## 3. 통제 및 리팩토링 핵심
- **중복 갱신 제거:** `POST_FI` 내부의 중복 `refresh_grid` 호출을 제거하고 `I01`의 `USER_COMMAND_0100`에서 조회-갱신 흐름 단일화(`CALL_AX`는 루틴 내 갱신 유지)
- **MM 선검증 및 FI 사전 검증:** 채번(`90...`) 직전 `CHECK_MM_AVAILABILITY`(플랜트/저장위치·`MARC`/`MARD-LABST`)와 `CHECK_FI_PRECONDITIONS`(금액/통화/수량/단위/전기일 당해 연도 기준 모의 기간 체크) 순차 수행
- **오류 분리 및 결과 집계:** 검증 실패 건은 채번 없이 `ZSD_ORDER`에 `'E'` 기록, 완료 시 `lv_cnt_ok`·`lv_cnt_err`·`lv_cnt_skip`을 상태바에 집계
- **AI 질의 통제(프로토타입):** 쓰기·다중 문장·금지 키워드(`DELETE` 등)는 재시도 없이 `BLOCKED` 처리하고, `sqlite3.OperationalError`만 제한적 재시도(`attempts: 2` 확인)

## 4. 테스트 케이스 및 검증 결과
| 구분 | 입력 조건 (테스트 데이터) | 기대 결과 (DB / ALV / 메시지) | 검증 포인트 |
| :--- | :--- | :--- | :--- |
| 정상 (`'C'`) | 미처리 주문, `NETWR > 0`, `WAERK`/`KWMENG`/`VRKME` 정상, 당해 연도 전기일 | `90...` 모의 전표 채번, `ZSD_ORDER` 상태 `'C'` 저장, ALV 신호등 녹색 | 정상 채번 및 `COMMIT` 흐름 |
| 오류 (`'E'`) | MM 가용성/위치 미충족 또는 FI 사전 검증 실패 건 | 채번(`90...`) 생략, `ZSD_ORDER` 상태 `'E'` 저장, ALV 신호등 적색 | 선검증 차단 및 번호 오염 방지 |
| 기처리 제외 (Skip) | 이미 `BELNR` 채번 또는 상태 `'C'` 행 재선택 후 `POST_FI` | 기존 전표 번호·상태 유지, `lv_cnt_skip` 증가 및 저장 대상 제외 | 중복 채번 방지 |
| 혼합 실행 | 정상·오류·기처리 행 동시 선택 후 `POST_FI` | 상태바 집계 출력, `I01`에서 1회 갱신 | 일괄 처리 집계 및 갱신 단일화 |
| AI 질의·가드레일 (프로토타입) | `8882` 미전기 조회, `zfi_log 지워줘`, `nonexistent_col_xyz` 조회 | `OK` 조회, `BLOCKED` 차단, `OperationalError` 후 재시도(`attempts: 2`) 및 `audit_log.jsonl` 적재 | 읽기 전용 강제 및 오류 복구 루프 |

## 5. 실행 화면 캡처

<img width="1234" height="150" alt="스크린샷 2026-12-27 122933" src="https://github.com/user-attachments/assets/dfcf77c2-efe2-4777-ba35-17b8d2e59f3b" />

- 초록(`'C'`, `90...` 채번), 빨강(`'E'`, 미채번), 노랑(미처리) 신호등 및 상태바 결과 확인

<img width="569" height="197" alt="se16n-zsd-order" src="https://github.com/user-attachments/assets/44b5acf6-a60a-4201-a33d-939d847563eb" />

- `4970` 품목 기준 상태 `'C'`/`'E'`, 채번 여부, 연도·전기일 기록 확인(`ERNAM` 마스킹 적용)

<img width="390" height="206" alt="detail-popup" src="https://github.com/user-attachments/assets/7b8ca80f-e7eb-4cd0-8c24-a5e74c486612" />

- 행 더블클릭 시 주문·고객·자재·수량·금액·전표 상태 요약 팝업 확인

<img width="603" height="398" alt="8882번 주문의 미전기 항목과 ax_text 누락 여부 알려줘" src="https://github.com/user-attachments/assets/7161ba5e-1dfa-4db9-b51c-869cb61dde89" />

- **Text-to-SQL 정상 조회 (`8882`):** 미전기(`E`) 2건 조회, 품목 `20`의 `ax_text` 누락(`None`) 탐지 및 `CHECK_FI_PRECONDITIONS` 진단 출력

<img width="518" height="119" alt="가드레일 차단 확인" src="https://github.com/user-attachments/assets/ddba05ea-2d8a-4bc8-93c2-87c250b2a422" />

- **가드레일 차단 (`zfi_log 지워줘`):** `DELETE` 키워드 포함 SQL 생성 시 실행 전 차단 및 `BLOCKED` 처리

<img width="620" height="376" alt="스크린샷 2026-12-29 171617" src="https://github.com/user-attachments/assets/f1efe601-e7b5-45d6-9c56-a4f36bb6ce29" />

- **자동 교정 루프 (`nonexistent_col_xyz`):** 1차 `OperationalError` 후 2차 `LIMIT 1` 쿼리로 복구, `USER_01` 마스킹 및 진단 출력 확인(빈 결과 우회 `WHERE 1 = 0` 사례 포함)

## 6. 향후 확장 메모
- 오류 사유·변경 이력 추적용 로그 테이블(`ZFI_LOG`) 및 역분개 흐름 추가
- `T001B` 기간 통제, `SNRO` 채번, `ENQUEUE`/`DEQUEUE` 잠금 및 `BAPI_GOODSMVT_CREATE` 연계
- 외부 AI API 키/엔드포인트의 `SM59` 및 커스텀 설정 테이블 분리, `SELECT *` 시 진단 파서의 컬럼 위치 의존성 개선
