# pstack-lite

GitHub 이슈를 기준으로 개발 작업을 나누고, 구현과 리뷰, 검증을 각각 다른 담당자에게 맡기는 Codex 스킬이다. [SKILL.md](SKILL.md)에서 작업별 지침을 선택한다. 담당자 배정 기준과 역할별 모델·추론 강도는 [에이전트 운영](references/agents.md)에서 관리한다.

평소에는 변경 범위 안에서 코드와 문서, 검증 절차를 함께 정리한다. [저장소 유지 관리](references/maintenance.md)는 요청한 범위만 점검하며, 점검만 요청하면 발견한 문제와 근거를 보고하는 데서 끝난다.

[Cursor pstack](https://github.com/cursor/plugins/tree/6e5454d3122958dd6a90e7299668a37cf2440ec3/pstack)의 [원본 문서 12개](https://github.com/withJihyuk/pstack-lite/commit/748548b)를 [조사와 계획](references/plan.md), [코드 변경](references/change.md), [리뷰와 검증](references/review.md)으로 통합했다. [이슈와 브랜치 운영](references/workflow.md)은 [우아한형제들의 Git-flow 사례](https://techblog.woowahan.com/2553/)를 바탕으로 정리했다.

작업 분담과 PR 검토는 [My-Agent-Skill](https://github.com/J-Hoplin/My-Agent-Skill), 오류 재현과 테스트는 [Matt Pocock의 개발 스킬](https://github.com/mattpocock/skills/tree/main/skills/engineering)과 [Superpowers](https://github.com/obra/superpowers/tree/main/skills/systematic-debugging), 웹 성능과 접근성 점검은 [Vercel Agent Skills](https://github.com/vercel-labs/agent-skills)를 참고했다. 커밋 전 정리 기준은 [Cursor의 deslop](https://github.com/cursor/plugins/blob/6e5454d3122958dd6a90e7299668a37cf2440ec3/cursor-team-kit/skills/deslop/SKILL.md)을 참고했다. 별도 스킬 설치는 필요 없다.

[MIT License](LICENSE) · Copyright (c) 2026 Lauren Tan
