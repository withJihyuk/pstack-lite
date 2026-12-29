---
name: pstack-lite
description: 기존 코드의 동작을 추적하고 기능을 설계·구현하거나 버그, 리팩터링, 성능 문제, 변경 영향과 출시 위험을 검증한다. 설계안이나 코드의 전제를 반례로 검토할 때도 사용한다.
---

# Pstack Lite

먼저 사용자가 관찰할 결과와 지켜야 할 기존 동작을 구분한다. 간단한 국소 수정은 해당 코드와 검증 경로부터 확인한다. 아래에서 현재 판단에 필요한 문서만 읽는다.

| 작업 | 읽을 문서 |
| --- | --- |
| 현황 파악, 원인 조사, 기획 | [조사](references/investigation.md) |
| 상태 소유권이나 모듈 경계 결정 | [설계](references/architect.md) |
| 기능 구현, API 변경 | [구현](references/feature.md) |
| 오류 재현과 수정 | [디버깅](references/bug-fix.md) |
| 동작을 유지하며 구조 변경 | [리팩터링](references/refactoring.md) |
| 성능 개선 | [병목 확인](references/perf-issue.md) |
| 변경이 다른 영역에 미치는 영향, 출시 점검 | [영향 분석](references/blast-radius.md) |
| 설계나 코드의 결함 검토 | [반례 검증](references/interrogate.md) |

## 공통 기준

- 조사·기획·리뷰만 요청받으면 변경을 적용하지 않는다. 제품 정책이 결과를 바꿀 때는 선택지와 추천 근거를 제시한다.
- 구현은 독립적으로 확인할 수 있는 단위로 진행한다. 저장소의 필수 검사와 변경된 실제 경로를 모두 확인한다. 테스트를 작성하거나 고칠 때는 [동작 검증 기준](references/principle-test-behavior-not-implementation.md)을 적용한다.
- 위임이 허용된 경우 역할과 모델은 적용 중인 AGENTS.md를 따른다. 담당자가 낸 결과도 직접 확인한다. 커밋·푸시·배포는 요청 범위에 따른다.
- 결론과 근거를 먼저 전한다. 관찰한 결과, 추론, 실행하지 못한 검사를 구분한다.
