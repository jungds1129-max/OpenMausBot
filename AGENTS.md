# OpenMausBot agent notes

Before claiming a server or conversation change works, follow
[`docs/verification/README.md`](docs/verification/README.md). Always launch an
isolated fixture; never verify mutations against the user's live app or data.

## Comments

Write a comment only for what the code cannot say:

- a license or attribution notice;
- a fact forced by something outside this code (a vendor, CLI, OS, browser,
  Electron or protocol behaviour), with its version when it has one;
- the doc comment of a public contract: the wire types in `shared/`, the
  driver interface, the preload bridge, `config.json` fields people edit;
- a link to an upstream issue;
- a security invariant or a known open risk.

Do not narrate what the next line does, restate a name, record history ("used
to", "no longer", PR or issue numbers, plan or slice names: git has it), point
at other files, draw banners or leave commented-out code. When our own code
needs a paragraph to explain a surprise, change the code instead: a better
name, a type, an extracted function, one shared helper. A rule ("never X",
"must match Y") belongs in a type, a test or a lint rule. Never suppress a lint
rule that guards correctness; fix the code.

More specific `AGENTS.md` files override this note within their directories.

## 작업 범위와 검증

- [기여 지침](CONTRIBUTING.md)을 따른다. 코드와 주석의 언어·형식은 기존 프로젝트 관례를 유지한다. 문서 앱은 [하위 규칙](apps/docs/AGENTS.md)을 확인한다.
- 제품 코드의 검증은 `pnpm typecheck`, `pnpm lint`, `pnpm test`와 기여 지침의 변경 종류별 검사를 따른다. 서버와 대화 동작은 [검증 절차](docs/verification/README.md)의 격리된 환경에서만 확인한다.
- 현재 포크와 원본 저장소의 브랜치, 배포 대상, 업데이트 경로를 구분한다. 원본으로 PR을 보내거나 릴리스·서명·배포 대상을 바꾸는 일은 별도 요청이 있을 때만 한다.

## AI 협업 및 사용량 관리

- 사용자 요청과 이 저장소의 전용 규칙을 먼저 적용한다. 작업 경로의 하위 지침도 확인한다. 아래 공통 기준은 전용 규칙에서 정하지 않은 사항을 보완한다.
- 목표와 범위를 짧게 알린다. 질문·조사·검토만 요청받으면 읽고 답한다. 수정은 필요한 부분에 한정하고, 사용자 변경과 기존 동작을 보존한다. 기본 언어는 한국어다.
- 보통 한 AI가 검증까지 맡는다. Claude는 설계·리뷰, GPT는 구현·검증·배포, Gemini는 조사·교차 검증을 우선하되 사용자가 맡긴 일이 우선이다. 병렬 작업은 파일별 담당자를 나누고 병합·배포는 한 명이 맡는다.
- 필수 문서를 먼저 확인한 뒤 관련 파일과 변경분부터 읽는다. 동일한 기준 커밋·환경·입력의 검사 결과를 재사용하고 중복 호출과 긴 로그를 줄인다. 큰 변경·데이터·권한 작업은 검증을 생략하지 않는다. 추가 구매나 별도 과금 서비스 사용은 승인된 범위에서만 한다.
- 시작과 반영 직전에 원격 기준 브랜치, 작업 중인 변경과 열린 PR을 확인한다. 강제 푸시와 임의 덮어쓰기를 금지한다. 충돌 시 양쪽 차이를 보존하고 확인을 받는다. 별도 형식이 없으면 커밋에 담당 AI를 표시한다.
- 개인정보·인증정보·운영 백업은 저장소와 로그에 남기지 않는다. 데이터 변경 전 복구 수단을 확인한다. 푸시 전 자동 배포 조건을 살피고, 허용된 대상에만 배포한다.
- 관련 검사와 실제 결과를 확인한다. 변경·검증·저장소 반영·배포·미확인 사항 중 해당 내용만 짧게 보고한다. 인계가 필요하면 기존 인계 문서나 PR 한 곳에 기준 커밋, 변경 파일, 검증 및 남은 일을 기록한다.

[공용 절차와 인계 양식](docs/AI_WORKFLOW.md)에서 필요한 절만 참고한다. 협업은 3절, Git은 4절, 검증은 5절, 데이터·배포는 6절, 인계·보고는 7~8절에 있다.
