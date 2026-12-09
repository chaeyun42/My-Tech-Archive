*&SCRREN 0100
---------------------------------------------------
PROCESS BEFORE OUTPUT.
* 상단 메뉴바(GUI STATUS), 타이틀 설정
  MODULE status_0100.
* ALV 필드 카탈로그(FCAT) 및 레이아웃 정의
  MODULE set_fcat_layout.
* 컨테이너 생성 및 ALV 출력
  MODULE display_list.

PROCESS AFTER INPUT.
* 나가기, 취소, 뒤로가기 처리
  MODULE exit_0100 AT EXIT-COMMAND.
* 일반 버튼 클릭 처리 (전표 생성, 새로고침 등)
  MODULE user_command_0100.
