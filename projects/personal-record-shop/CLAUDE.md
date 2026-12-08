# Claude Code 지침

@AGENTS.md

프로젝트명은 아직 미정이다. 프로젝트 개요와 스택 후보, 요구사항과 작업 절차는 README 및 docs의 문서를 읽는다. 최초 세션에서는 사용자에게 PRD의 Open Questions를 확인하고 범위/실행 명령을 확정한다. 현재 문서는 기획 초안이며 앱은 미구현이다.

Planner, Generator, Static Reviewer, Unit Tester, E2E Tester 역할을 분리하는 Harness를 구성할 수 있다. 한 번에 active 상태는 하나만 허용한다. 각 기능의 검증 근거 없이 passing 처리하지 않는다. Codex가 검토자로 참여하면 같은 파일을 동시에 편집하지 않는다.
