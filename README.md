# Pstack Lite

GitHub 이슈의 완료 조건을 바탕으로 변경을 계획하고, 구현자와 독립된 리뷰어·검증자가 같은 변경본을 확인하는 Codex 스킬이다.

## 사용

설치 후 개발 요청에 맞춰 Codex가 스킬을 자동으로 선택할 수 있다. 확실히 적용하려면 `$pstack-lite`를 명시한다. 기존 PR을 검토할 때는 PR 번호를, 구현할 때는 관련 이슈나 기대 동작을 제공하면 된다.

- **조사·리뷰·점검**은 저장소를 변경하지 않고 근거와 미확인 범위를 보고한다.
- **구현**은 원격 쓰기가 허용되면 검증한 변경을 `develop` 대상 PR로 전달한다. 로컬 검증까지만 진행하도록 범위를 지정할 수도 있다. PR을 올리면 CI와 자동 리뷰를 최대 30분 추적한다. 병합과 운영 배포는 각각 승인이 필요하다.
- **저장소 정리**는 지정한 영역만 다룬다. 일반 개발에서는 변경의 영향을 받는 곳만 확인한다.

## 적용 환경

[진입 지침](SKILL.md)에서 작업별 절차를 선택한다. [역할과 모델](references/agents.md)은 구현 담당자별 Git 워크트리와 독립적인 서브에이전트 실행을, [브랜치 정책](references/workflow.md)은 GitHub Issues와 `main`·`develop`을 사용하는 프로젝트를 전제로 한다. 다른 환경에 적용할 때는 이 두 문서의 기본값을 먼저 확인한다.

## 출처

[Cursor pstack](https://github.com/cursor/plugins/tree/6e5454d3122958dd6a90e7299668a37cf2440ec3/pstack)의 [원본 문서 12개](https://github.com/withJihyuk/pstack-lite/commit/748548b)를 [조사와 계획](references/plan.md), [코드 변경](references/change.md), [리뷰와 검증](references/review.md)으로 통합했다. [이슈와 브랜치 운영](references/workflow.md)은 [우아한형제들의 Git-flow 사례](https://techblog.woowahan.com/2553/)를 바탕으로 정리했다.

작업 분담과 PR 검토는 [My-Agent-Skill](https://github.com/J-Hoplin/My-Agent-Skill), 오류 재현과 테스트는 [Matt Pocock의 개발 스킬](https://github.com/mattpocock/skills/tree/main/skills/engineering)과 [Superpowers](https://github.com/obra/superpowers/tree/main/skills/systematic-debugging), 웹 성능과 접근성 점검은 [Vercel Agent Skills](https://github.com/vercel-labs/agent-skills)를 참고했다. 커밋 전 정리 기준은 [Cursor의 deslop](https://github.com/cursor/plugins/blob/6e5454d3122958dd6a90e7299668a37cf2440ec3/cursor-team-kit/skills/deslop/SKILL.md)을 참고했다. 별도 스킬 설치는 필요 없다.

[MIT License](LICENSE) · Copyright (c) 2026 Lauren Tan
