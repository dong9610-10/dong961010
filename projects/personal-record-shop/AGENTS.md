# 공통 개발 규칙 — Claude Code / Codex

이 문서는 프로젝트 범위 내에서 두 AI가 함께 사용하는 기준이다. 프로젝트 외부 및 다른 포트폴리오 폴더는 수정하지 않는다.

## 시작 전
1. README, docs/spec.md, docs/PRD.md, docs/ARCHITECTURE.md, docs/TASKS.md, HANDOFF.md를 읽는다.
2. git status, remote, branch를 확인한다. 기존 변경이 있으면 임의로 덮어쓰지 않는다. 최신 원격 반영은 clean 상태에서만 한다.
3. 요구사항의 불확실한 결정은 사용자에게 보고한다. 문서의 상태가 Draft인 동안에는 승인 전 앱을 임의로 구현하지 않는다.
4. 현재 진행 중인 작업을 확인한다. 두 AI가 동시에 같은 파일을 수정하지 않는다.

## 역할 및 Harness
- 기본 제안: Claude Code가 Planner/Generator, Codex가 독립 Reviewer/Evaluator. 사용자 요청에 따라 교대할 수 있다.
- Planner는 spec/PRD/tasks를 정리한다. 구현자는 확정된 요구사항과 검증 기준을 몰래 변경하지 않는다.
- Generator는 한 번에 하나의 기능만 구현한다(WIP=1). 작은 변경과 테스트를 우선한다.
- Static Reviewer는 명세와 diff를 읽기 전용으로 검토한다. Unit Tester는 독립적인 기대값으로 반례를 테스트한다. E2E Tester는 실제 브라우저 사용자 여정 및 기존 기능 회귀를 검증한다.
- 평가 결과 PASS/FAIL/BLOCKED를 구분한다. 실행하지 않은 테스트는 PASS가 아니다. FAIL 수정 후 재검증, BLOCKED는 환경/의존성 해결 후 재개한다.
- 테스트를 삭제하거나 skip하여 통과시키지 않는다. 실제 명령, 로그, 스크린샷 등 증거를 남긴다. 증거에 개인정보·비밀을 넣지 않는다.
- 요청받지 않은 기능과 리팩터링은 제외한다. 예외 상황과 단순한 구현을 먼저 고려한다.

## 인수인계 및 Git
- 작업 마무리 시 TASKS, HANDOFF를 갱신한다(변경 파일, 실제 테스트, 남은 문제, 다음 작업).
- 사용자가 작업 전환을 요청하면 이전 AI의 수정 및 검증이 끝났는지 확인하고 시작한다.
- 승인된 개발 저장소에서만 선별 stage/commit/push한다. force push/reset, 비밀 업로드 금지. 공개 포트폴리오에는 기획 및 공개 가능한 학습 요약만 남긴다.
- 한국어로 결과 보고. 개인 데이터 및 API 키, 저작권이 있는 음원과 원본 교재를 공개하지 않는다.
