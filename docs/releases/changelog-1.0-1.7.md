# DomainForge (OOPforge at the time) changelog — 1.0.0 to 1.7.1

Archived from the root changelog. Newest release first.

## [1.7.1] - 2026-10-28

### Fixed

- **워크플로 단계 연결** — Design 다음 단계가 Delivery Plan이다. 범위가
  유스케이스 하나인 작은 Craft 경로만 Skeleton으로 바로 간다. 유스케이스를
  모두 구현하면 Test로 넘어간다. continuity 작업 문서의 Stage에
  `delivery-plan`이 있다.
- **Refactor 분기** — 리팩터링 중 동작 변경이 필요하면 별도 Craft 작업으로
  나눈다. Test와 같은 규칙이다.
- **규칙 문구** — `AGENTS.md`의 크기 제한을 한 번만 적고, 메서드 20줄을
  제한으로 통일했다. domain 프레임워크 import 0개를 Hard Rule로 적는다. Craft의
  중복 문장과 CQRS skill의 로드맵 표현을 지웠다.

## [1.7.0] - 2026-10-27

### Added

- **Jira 백로그** — `/oopforge:jira`에 백로그 템플릿이 있다. 본문은
  배경·결과·범위·미결·참고다. Jira에 백로그 이슈 타입은 없으므로, 같이 말한
  스토리·작업·버그로 만들고 말이 없으면 스토리다. 스프린트는 비운다.
- **Jira 자식** — `/oopforge:jira`로 이미 있는 에픽이나 스토리의 자식 작업을
  한 번에 쓴다. 제목은 `[F.E]` `[B.E]` `[AI]` `[DOC]` 중 하나다. 문서나 리포트
  자체가 결과일 때만 `[DOC]`이다. 이 저장소의 트랙이
  아닌 자식은 다른 저장소가 어떻게 연결해서 작업하는지를 적는다. 부모 본문은
  바꾸지 않는다.

## [1.6.0] - 2026-10-26

### Changed

- **Jira 타입** — `/oopforge:jira`는 작업(Task)이 기본이고, 요청에 스토리·버그·에픽이 있으면 그 타입의 고정 템플릿으로 이슈 하나를 쓴다. 에픽 본문에는 출발 자식만 적고, 이후 자식은 부모 연결로만 늘린다.

## [1.5.0] - 2026-10-26

### Added

- **Jira command** — `/oopforge:jira`(Codex/Cursor는 `Use OOPforge jira: …`)가
  개요·작업 내용·영향 범위·테스트 확인·참고 다섯 절의 고정 템플릿으로 Jira 작업
  카드 하나를 쓴다. 코드는 바꾸지 않고, Jira 쓰기는 명시 요청 때만 HTML
  task-list 로 저장한다.

## [1.4.2] - 2026-08-26

### Fixed

- **Cursor Test source isolation** — 전역 OOPforge Test intent가 임시 후보보다
  먼저 선택돼도 실행별 probe가 explicit/project-local 후보를 구분한다.

## [1.4.1] - 2026-08-26

### Fixed

- **설치본 Claude live smoke** — Bash 3.2의 `set -u`에서 빈 배열 확장이 중단되던 경로를 명시적 installed/candidate 분기로 교체했다.

## [1.4.0] - 2026-08-26

### Added

- **Test command** — Claude Code의 `/oopforge:test`와 Codex/Cursor의
  `Use OOPforge test: …`가 저장소 근거로 가장 작은 테스트 범위를 고르며,
  제품 코드 변경과 자동 E2E 실행을 금지한다.

### Changed

- **공개 커맨드 안내** — 영문·한국어 README와 세 하네스 설정 문서에서
  Craft, Refactor, Consult, Test의 호출법과 서로 다른 쓰기 범위를 바로 보여준다.
- **하네스 Test 근거** — 정적 패키징 검사와 세 하네스의 Test 전용
  positive/source-isolated negative live smoke를 추가했다.

## [1.3.1] - 2026-08-25

### Fixed

- **Harness live-smoke isolation** — Codex negative token의 무해한 문장부호를
  허용하면서 loaded-token 충돌은 계속 차단하고, Cursor는 실행별 임시 source
  probe로 전역 Claude skill 자동 발견과 현재 후보 로드를 구분한다.

## [1.3.0] - 2026-08-25

### Added

- **Refactor command** — Claude Code의 `/oopforge:refactor`와 Codex/Cursor의
  `Use OOPforge refactor: …`가 기존 동작 보존 Refactor workflow로 직접 진입한다.
- **Consult command (experimental)** — 질문·대안·검토·명시적 계획 문서를
  answer/proposal/review/document 중 한 모드로 처리하며 기본은 읽기 전용이다.

### Changed

- **Craft command boundary** — Craft를 호환 가능한 기본 진입점으로 유지하면서,
  명시적인 리팩터 요청은 기능 변경을 금지하는 좁은 command 계약으로 분리했다.
- **Cursor 검증 경계 문서화** — 명시적 plugin과 project-local 로드는 동작하지만,
  최신 CLI가 전역 Claude skill도 발견해 source-isolation negative control을
  오염시킬 수 있음을 지원 범위에 기록했다.

## [1.2.0] - 2026-08-25

### Changed

- **공개 문서 책임 축소** — 공개 로드맵과 분산된 future-work 표현을 제거하고,
  tracked 문서는 현재 동작·지원 범위·검증 근거·완료 이력만 설명하도록 정리했다.
- **루트 문서 정리** — GitHub가 자동 인식하는 기여·행동강령·보안 정책을
  `.github/`로 이동하고 기여 가이드의 실제 스킬 규칙과 Covenant 버전을
  저장소 기준에 맞췄다.
- **하네스 경로 정합성** — Claude 매니페스트 스키마, Cursor skill 상대 경로와
  command 범위, 설치 환경변수 및 6단계 워크플로 설명을 실제 지원 계약에 맞췄다.
- **가이드와 검증 정렬** — library-loan walkthrough의 Delivery Plan·조립·이벤트
  경계를 보완하고 Proof 입력 고정, fork PR delivery, 예제 검증 명령을 교정했다.
- **릴리스 이력 보관** — 300줄 리뷰 한계를 지키면서 과거 기록을 보존하도록
  0.x 이력을 [`docs/releases/`](./)로 분리했다.

## [1.1.1] - 2026-08-24

### Fixed

- **Python 테스트 타입 게이트** — 세 FastAPI 참조 프로젝트의 strict mypy
  범위를 `tests`까지 확장하고 fixture·fake·negative test 타입 오류를
  suppression 없이 바로잡았다.

## [1.1.0] - 2026-08-24

### Added

- **Python Pydantic 타입 안전성** — FastAPI 경계의 직접 Pydantic 의존성,
  mypy 공식 플러그인, strict 정적 검사, 요청 계약 테스트를 정본 스킬과 세
  Python 계산기 예제에 추가했다.

### Changed

- **명시적 요청 계약** — 계산 요청은 알 수 없는 필드, 숫자 문자열,
  `NaN`/`Infinity`를 거부하고 CQRS 시간 응답은 OpenAPI `date-time` 의미를
  보존한다.

## [1.0.0] - 2026-08-21

### Added

- **3-Harness 지원 범위** — Claude Code, Codex CLI, Cursor Agent CLI의 canonical
  로드 경로와 Craft 호출을 문서화하고 같은 후보에서 재검증했다.
- **스킬 성숙도 레지스트리** — 배포되는 모든 스킬을 `stable` 또는
  `experimental`로 등록하고 정적 검사로 누락과 중복을 차단한다.
- **재현 가능한 활성화 검사** — 세 하네스의 positive control, 격리된
  negative control, advisory Craft 라우팅 증거를 기록했다.
- **v1 핵심 호환성 계약** — canonical load path, Craft 호출, 단계·체크포인트,
  Hard Rule, OOP Contract, stable 기본 경로의 1.x SemVer 경계를 명시했다.
- **강제 timeout 실행기** — 로컬 하네스 프로브가 자식 프로세스와 함께 제한
  시간 안에 종료되는 표준 라이브러리 기반 실행기와 자체 테스트를 추가했다.

### Changed

- **문서 책임 분리** — `docs/`를 setup, reference, project, verification으로
  구조화하고 탐색 인덱스와 전체 내부 링크를 정렬했다.
- **릴리즈 위생** — 보안 정책, 하네스 호출 예시, issue/workflow 템플릿과
  v1 로드맵을 실제 지원 범위에 맞췄다.
- **라이브 검증 가시성** — 세 하네스의 CLI 버전과 각 positive/negative probe
  시작을 출력하고, provider credential은 로컬 검증에만 사용하도록 명시했다.
