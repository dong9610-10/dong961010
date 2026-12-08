# Task 목록 (Draft)

WIP=1. 상태: not_started / active / blocked / passing. 모든 작업은 현재 not_started. 각 기능은 behavior, verification, evidence를 기록하고 독립 평가를 마친 뒤 passing으로 전환한다.

| ID | behavior | verification | state | evidence |
|---|---|---|---|---|
| T00 | PRD 승인, 기술/데이터 권리·실행 환경 확정 | 명령 및 정책 체크, 결정 기록 | not_started | — |
| T01 | 앱 기반 및 UI 구조 생성 | 실행, 기본 화면, 빌드 확인 | not_started | — |
| T02 | 수동 곡 목록 등록 및 검증 | 빈 입력/중복/유효 목록 단위 테스트 | not_started | — |
| T03 | 허용된 음악 카탈로그와 외부 링크 | 출처, 실제 곡 링크, 없는 ID 테스트 | not_started | — |
| T04 | 플랫폼별 import | 각각 인증/실패/실제 조회 검증, 불가 시 blocked | not_started | — |
| T05 | 취향 프로필과 테마 생성 | 서로 다른 입력·같은 seed 재현 검증 | not_started | — |
| T06 | 인터랙티브 매장 및 진열대 | 클릭/탐색/음반 상세 E2E | not_started | — |
| T07 | 추천 엔진 | 등록곡 제외, 후보 ID/링크 검증 | not_started | — |
| T08 | AI 점원 | 상황별 추천, 환각 방지, 장애 대안 | not_started | — |
| T09 | 이달의 추천 진열대 | 추천 표시/갱신/찜/중복 방지 | not_started | — |
| T10 | 계정·매장 저장/재방문 | 재접속 복원, 소유권 및 비공개 확인 | not_started | — |
| T11 | 음반 매장 거리·타인 방문 | 두 계정으로 공개 방문 및 비공개 차단 | not_started | — |
| T12 | 반응형/접근성/통합 검증 | 전체 CUJ, 회귀, 오류, 빌드 및 데모 | not_started | — |

권한 확보가 오래 걸리는 T04는 T00에서 사전 확인하고, 막히면 blocked로 명시한 뒤 사용자와 순서를 재결정한다. 단순 데모 데이터를 실제 연동 또는 실제 이용자 매장으로 표시하지 않는다.
