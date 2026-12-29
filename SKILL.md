---
name: pstack-lite
description: GitHub 이슈를 기준으로 개발 작업을 분담하고 설계·구현·리뷰·검증을 진행한다. 기존 코드 조사, 버그 수정, 리팩터링, PR 검토와 출시 점검에 사용한다.
---

# Pstack Lite

작업 목록은 GitHub 이슈로만 관리한다. `TODO.md` 같은 파일은 만들지 않는다.

메인은 작업을 나누기 전에 [작업 배정과 역할별 모델 정책](references/agents.md)을 읽고 적용한다.

## 필요한 문서만 읽기

- 현황 파악, 설계 선택, 여러 PR의 순서 결정에는 [조사와 계획](references/plan.md)을 읽는다.
- 코드나 문서를 변경하기 전과 PR·출시 처리 시에는 [이슈와 브랜치 운영](references/workflow.md)을 확인한다.
- 구현할 때는 [코드 변경](references/change.md)에서 기능 개발, 버그 수정, 리팩터링 중 해당 절만 적용한다.
- [리뷰와 검증](references/review.md)에서 단독 검토와 통합 후 리뷰는 ‘설계·코드 리뷰’를 따른다. 검증 담당자는 ‘변경 검증’에서 UI·성능·출시 등 해당 항목을 확인한다.
