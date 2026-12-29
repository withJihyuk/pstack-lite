# pstack-lite

[Cursor pstack](https://github.com/cursor/plugins/tree/6e5454d3122958dd6a90e7299668a37cf2440ec3/pstack)에서 개발과 검증에 필요한 문서만 추린 Codex 스킬이다. [SKILL.md](SKILL.md)는 작업에 맞는 문서를 선택한다. 모든 문서를 한꺼번에 읽을 필요는 없다.

예를 들어 주문 요청이 시간 초과 후 중복 처리된다면 [디버깅](references/bug-fix.md)으로 첫 요청의 처리 시점과 재시도 조건을 재현한다. [멱등성 원칙](references/principle-make-operations-idempotent.md)에 따라 중단 지점별로 최종 상태를 확인하고, [동작 검증 기준](references/principle-test-behavior-not-implementation.md)에 따라 사용자가 확인할 수 있는 주문과 외부 효과가 한 번만 발생하는지 검사한다.

## 원본과 수정 범위

[원문을 가져온 커밋](https://github.com/withJihyuk/pstack-lite/commit/748548b)에서 12개 문서를 확인할 수 있다. 원본 경로는 pstack의 skills 디렉터리를 기준으로 한다.

| 원본 | 적용 방식 |
| --- | --- |
| poteto-mode/playbooks 아래 investigation, feature, bug-fix, refactoring, perf-issue | 조사·구현·수정·검증 절차를 한국어로 압축했다. |
| architect, blast-radius, interrogate, benchmark-checklist의 SKILL.md | 설계 대안 비교, 안전 가정 검증, 반례 재현, 측정 기준을 독립 문서로 옮겼다. |
| principle-make-operations-idempotent, principle-separate-before-serializing-shared-state, principle-test-behavior-not-implementation의 SKILL.md | 스킬 등록용 메타데이터만 제거하고 본문은 원문 그대로 유지했다. |

Cursor 전용 명령, 강제 위임, 자동 PR 생성은 제외했다. 모델과 저장소별 검증 명령은 각 환경의 AGENTS.md에서 관리한다.

[MIT License](LICENSE) · Copyright (c) 2026 Lauren Tan
