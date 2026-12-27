# ZSD_ORDER_FI_ALV

SD 주문 조회 결과를 바탕으로 MM 재고 가용성 선검증과 사전 검증 통제, 모의 FI 전표 채번·상태 저장을 수행하는 SAP ABAP 모듈화 ALV 리포트입니다.

## 1. 한 줄 요약 및 시작 이유
- **한 줄 요약:** 표준 영업 주문 데이터(`VBAK`, `VBAP`, `KNA1`, `MAKT`)와 커스텀 테이블(`ZSD_ORDER`)을 Open SQL 조인으로 연계해 회계 처리 상태를 조회하고, `CHECK_MM_AVAILABILITY`·`CHECK_FI_PRECONDITIONS` 검증 후 모의 FI 전표(`90...`) 채번 및 상태(`'C'`, `'E'`)를 저장·갱신하는 모듈화 ALV 리포트
- **시작 이유:** ABAP 모듈화 구조(선택 화면, `0100` 스크린 PBO/PAI, Include 분리, ALV 이벤트·갱신)와 SD–MM–FI 연계 흐름, 전기 전 데이터 무결성 통제를 검증하기 위해 구현
- **구현 범위 및 한계:** 학습/모의 구현으로 `MARC`/`MARD` 기반 가용성 선검증까지는 반영했으나, 실제 자재출고(`BAPI_GOODSMVT_CREATE`), 실제 FI 기표(`BAPI`), 표준 기간 통제(`T001B`), PP 생산 오더 로직은 미포함

## 2. 프로그램 구조
- `ZSD_ORDER_FI_ALV_main`: 메인 리포트 및 `START-OF-SELECTION` 실행 흐름
- `TOP` / `S01` / `C01`: 전역 선언(`WERKS`, `LGORT`, `MM_OK` 포함), 셀렉션 스크린(`s_vbeln`, `s_kunnr`, `s_budat`, `s_status`), `DOUBLE_CLICK` 이벤트 핸들러
- `O01` / `I01`: 스크린 `0100` PBO/PAI 및 `USER_COMMAND_0100` 명령 분기(`POST_FI` → `get_data` → `refresh_grid` 일원화)
- `F01`: 조회, 필드 카탈로그/레이아웃(`gs_stable` 스크롤 유지), `CHECK_MM_AVAILABILITY`, `CHECK_FI_PRECONDITIONS`, 모의 전표 처리, AX 적요(AI/규칙 Fallback·50자 제한), ALV 출력·갱신
- `SCREEN_0100`: ALV 컨테이너 및 사용자 커맨드 화면 정의(레포지토리 파일명 `SCRREN 0100` → `SCREEN_0100` 정리 대상)

## 3. 통제 및 리팩토링 핵심
- **중복 갱신 제거:** `POST_FI` 내부의 중복 `refresh_grid` 호출을 제거하고 `I01`의 `USER_COMMAND_0100`에서 조회-갱신 흐름을 단일화(`CALL_AX`는 루틴 내 갱신 유지)
- **MM 선검증 및 FI 사전 검증:** 채번(`90...`) 직전에 `CHECK_MM_AVAILABILITY`(플랜트/저장위치·`MARC`/`MARD-LABST`)와 `CHECK_FI_PRECONDITIONS`(금액/통화/수량/단위/전기일 당해 연도 기준 모의 기간 체크)를 순차 수행
- **오류 분리 및 결과 집계:** 검증 실패 건은 채번 없이 `ZSD_ORDER`에 상태 `'E'`로 기록하고, 완료 시 정상(`lv_cnt_ok`)·오류(`lv_cnt_err`)·기처리 제외(`lv_cnt_skip`) 건수를 상태바 메시지로 집계

## 4. 테스트 케이스 및 검증 결과

| 구분 | 입력 조건 (테스트 데이터) | 기대 결과 (DB / ALV / 메시지) | 검증 포인트 |
| :--- | :--- | :--- | :--- |
| **정상 (`'C'`)** | 미처리 주문, `NETWR > 0`, `WAERK`/`KWMENG`/`VRKME` 정상, 당해 연도 전기일 | `90...` 모의 전표 채번, `ZSD_ORDER` 상태 `'C'` 저장, ALV 신호등 녹색 표시 | 정상 채번 및 `COMMIT` 흐름 |
| **오류 (`'E'`)** | MM 가용성/위치 미충족 또는 FI 사전 검증 실패 건 | 채번(`90...`) 건너뜀, `ZSD_ORDER` 상태 `'E'` 저장, ALV 신호등 적색 표시 | 선검증 차단 및 번호 오염 방지 |
| **기처리 제외 (Skip)** | 이미 `BELNR`이 채번되었거나 상태가 `'C'`인 행 재선택 후 `POST_FI` 실행 | 기존 전표 번호·상태 유지, `lv_cnt_skip` 증가 및 저장 대상 제외 | 중복 채번 방지 로직 |
| **혼합 실행** | 정상·오류·기처리 행 동시 선택 후 `POST_FI` 실행 | 상태바에 정상/오류/기처리 제외 건수 집계 출력, `I01`에서 `get_data`→`refresh_grid` 1회 갱신 | 일괄 처리 결과 집계 및 화면 갱신 단일화 |

## 5. 실행 화면 캡처

<img width="1234" height="150" alt="스크린샷 2026-12-27 122933" src="https://github.com/user-attachments/assets/dfcf77c2-efe2-4777-ba35-17b8d2e59f3b" />

- 초록(`'C'`, `90...` 채번), 빨강(`'E'`, 미채번), 노랑(미처리) 신호등 및 상태바 결과 확인

<img width="569" height="197" alt="se16n-zsd-order" src="https://github.com/user-attachments/assets/44b5acf6-a60a-4201-a33d-939d847563eb" />

- `4970` 품목 기준 상태 `'C'`/`'E'`, 채번 여부, 연도·전기일 기록 확인(`ERNAM` 마스킹 적용)

<img width="390" height="206" alt="detail-popup" src="https://github.com/user-attachments/assets/7b8ca80f-e7eb-4cd0-8c24-a5e74c486612" />

- 행 더블클릭 시 주문·고객·자재·수량·금액·전표 상태 요약 팝업 확인

## 6. 향후 확장 메모
- 오류 사유·변경 이력 추적용 로그 테이블(`ZFI_LOG`) 및 역분개 흐름 추가
- `T001B` 기간 통제, `SNRO` 채번, `ENQUEUE`/`DEQUEUE` 잠금 및 `BAPI_GOODSMVT_CREATE` 연계
- 외부 AI API 키/엔드포인트의 `SM59` 및 커스텀 설정 테이블 분리
