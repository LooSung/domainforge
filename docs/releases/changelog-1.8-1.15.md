# DomainForge (OOPforge at the time) changelog — 1.8.0 to 1.15.2

Archived from the root changelog. Newest release first.

## [1.15.2] - 2026-12-01

### Changed

- Review comments now explain the impact in a short paragraph and highlight one concrete, respectfully phrased request on its own line.

## [1.15.1] - 2026-11-25

Review가 실험적 스택을 거절하지 않게 고쳤다.

### Fixed

- `workflow/review.md`가 아직 "OOPforge는 Java Spring과 Python FastAPI 백엔드를 다룬다"고 적고 있어서, Kotlin Spring이나 TypeScript NestJS 백엔드 diff를 범위 밖으로 볼 수 있었다. 이제 `lang/backend-stack.md`의 스택 목록(실험적 스택 포함)을 따른다.

## [1.15.0] - 2026-11-25

TypeScript 백엔드는 NestJS로: 실험적 NestJS 스택을 넣고 Next.js 서버 코드 스택을 뺐다.

### Added

- 실험적 스택 `typescript-nestjs-layered`, `typescript-nestjs-hexagonal`(+ CQRS). `nest new --strict`가 만드는 NestJS 12 구성(ESM, TypeScript 6, Vitest 4, oxlint)에 Zod 4, `@nestjs/swagger`, dependency-cruiser를 더했다. 계산기 3종(`calculator-typescript-nestjs-*`)은 Java 테스트를 옮겼고, 경계 규칙은 dependency-cruiser, 코드 수준 하드룰은 oxlint가 맡는다. `lang/typescript-nestjs.md`는 기능 모듈 안의 레이어 폴더, abstract class 포트(Nest는 런타임 토큰으로 주입하고 interface는 런타임에 없다), Zod `@Body({ schema })` 경계, NestJS CLI가 함께 까는 공식 에이전트 스킬과의 역할 분담을 정한다. `skeleton/lint-enforcement-typescript.md`는 dependency-cruiser·oxlint 템플릿으로 다시 썼다. `tsPreCompilationDeps: true`가 없으면 `import type`으로 가져온 repository가 경계를 통과한다.

### Changed

- `archlint.py`가 NestJS 구조를 읽는다. `*.spec.ts`·e2e spec·`dist/`는 건너뛰고, CQRS 역할은 `place-order-command.service.ts` 같은 kebab-case 이름에서도 읽는다. 도메인 리뷰는 `domain/`의 `@nestjs/*`, `class-validator`, `class-transformer` import와 데코레이터가 붙은 public 필드를 보고한다. 고정된 ref를 올린 대상 프로젝트는 이 지적을 새로 받을 수 있다. Java·Kotlin·Python 결과는 그대로다.

### Removed

- 실험적 스택 `typescript-next-layered`, `typescript-next-hexagonal`(+ CQRS)을 뺐다(v1.13.0에서 추가). Next.js 앱은 route handler와 server action까지 Compforge 몫이고, 비즈니스 규칙은 OOPforge가 지원하는 별도 백엔드에 둔다. 계산기 3종(`calculator-typescript-next-*`), `lang/typescript-next.md`, Next.js용 ESLint 존 스킬, archlint의 `route.ts` 규칙이 함께 빠졌다. 실험적 스택이라 1.x 호환 약속 밖이다. `.ts` 검사는 남는다.

## [1.14.0] - 2026-11-25

대상 코드를 좁게 읽는 Startup 규칙.

### Changed

- 공통 Startup 게이트에 **Read narrowly** 단계를 추가했다: 대상 코드와 로그는 검색으로 위치를 찾아 필요한 범위만 읽고, 명령 출력은 요약과 실패만 받는다. 계획, 작업 문서, 규칙, 스킬 파일은 전체를 읽는다. 요청마다 이미 읽은 내용을 다시 싣는 비용을 줄이기 위한 규칙이며, 효과는 측정하지 않았다. `gates.md`의 목차 줄은 뺐다.

## [1.13.0] - 2026-11-20

실험적 스택 두 개: Kotlin Spring, Next.js 앱의 TypeScript 서버 코드.

### Added

- 실험적 스택 `kotlin-spring-layered`, `kotlin-spring-hexagonal`(+ CQRS). Java 레퍼런스와 같은 툴체인(Spring Boot 3.5, Gradle 8.12, JDK 21)에 Kotlin 2.4.21. 계산기 3종(`calculator-kotlin-*`)은 Java 테스트를 1:1로 옮겼고 ArchUnit이 그대로 돈다. `lang/kotlin-spring.md`는 하드룰의 Kotlin 형태를 정한다: 도메인은 `val`만, private 생성자 `data class`에는 `@ConsistentCopyVisibility`(없으면 `copy()`가 팩토리를 우회한다), 검증 어노테이션은 `@field:`(Kotlin 2.0.21에서는 붙이지 않으면 조용히 무시된다), `Double` 같은 원시 타입은 누락 필드가 0이 되므로 `fail-on-null-for-primitives`로 막는다.
- 실험적 스택 `typescript-next-layered`, `typescript-next-hexagonal`(+ CQRS): Next.js App Router 앱 안의 `src/server/` 도메인·애플리케이션 코드. `src/app/`의 route 파일은 핸들러를 다시 내보내는 한 줄이고, server action은 OpenAPI 대상이 아닌 내부 RPC다. 계산기 3종(`calculator-typescript-next-*`)은 Compforge `todo-react-next`와 같은 툴체인이며 zod 경계, `/v3/api-docs`, ESLint `import/no-restricted-paths` 존을 갖는다. 규칙은 `lang/typescript-next.md`, 존 템플릿은 `skeleton/lint-enforcement-typescript.md`. Next.js 페이지·컴포넌트는 Compforge 몫이다.
- `archlint.py`와 도메인 리뷰가 `.kt`, `.ts`를 검사한다. 지금까지 Kotlin·TypeScript만 있는 루트는 검사 없이 통과했다. finding ID는 그대로다. Kotlin·TypeScript command service의 공개 함수가 반환 타입을 선언하지 않으면 C2로 보고한다. `.tsx`는 Compforge 영역이라 보지 않는다.

### Changed

- 고정된 ref를 v1.13.0 이상으로 올린 대상 프로젝트는 `.kt`, `.ts` 파일에도 도메인 리뷰 지적을 받는다. 리뷰는 여전히 job을 실패시키지 않는다.
- 스택 목록은 `lang/backend-stack.md` 한 곳에만 둔다. Craft 범위 게이트, Review, 한국어 방법론은 목록을 복사하지 않고 그 파일을 가리킨다.

## [1.12.0] - 2026-11-19

주석 규율(쓰기·읽기), Review의 `Next` 명령.

### Added

- Review: 지적마다 바로 실행할 수 있는 `Next:` 명령을 붙인다. 동작 결함은 `/oopforge:craft`, 빠지거나 약한 테스트는 `/oopforge:test`, 동작을 바꾸지 않는 구조 개선은 `/oopforge:refactor`. 보고서 끝 `Next` 묶음은 craft → test → refactor 순서로, 테스트가 동작을 고정한 뒤 refactor한다. Review 자체는 여전히 코드를 바꾸지 않는다.

### Changed

- 주석 규율(`oop-discipline` #12)을 쓰기·읽기 두 쪽으로 바꿨다. 쓰기: 의도는 이름 → 타입 → 깨지는 테스트 순으로 담고, 주석은 그걸로 못 담는 why만 이미 있는 테스트나 링크를 근거로 남긴다. 문서 주석과 도구 지시 주석은 대상이 아니다. 읽기: 주석은 주장이지 근거가 아니다. 주석이 코드와 어긋나면 테스트나 어느 쪽이 나중에 바뀌었는지 보여 주는 이력으로만 움직이고, 없으면 둘 다 두고 보고한다. 내 변경이 틀리게 만든 주석만 고치고 나머지는 보고한다.
- `AGENTS.md` Hard Rules의 주석 두 줄을 위와 맞추고 "주석은 주장이지 근거가 아니다" 한 줄을 추가했다. Review는 diff가 틀리게 만든 주석을 P2, 새 서술 주석을 P3로 본다. 버그 수정 플레이북·리뷰어 체크리스트·한국어 방법론도 같은 규칙으로 맞췄다.

## [1.11.0] - 2026-11-19

Forge 마켓플레이스, 짧아진 README·AGENTS·CLAUDE.

### Added

- Claude Code 플러그인 마켓플레이스 `forge` (`.claude-plugin/marketplace.json`, 실험적). `/plugin marketplace add LooSung/oopforge` 후 `/plugin install oopforge@forge`. 같은 카탈로그에 `compforge@forge`, `fuseforge@forge`도 있다. 설치·업데이트·제거와 실제 로드 검증: `docs/verification/marketplace-2026-11-19.md`.
- `skills/SKILL.md`: 플러그인으로 로드되면 플러그인 루트를 팩 루트로 본다.

### Changed

- `README.md`·`README.ko.md`를 설치 한 줄 → 사용 예시 → 명령 표 → 동작 방식 순서의 짧은 문서로 다시 썼다. Forge 패밀리(Compforge·OOPforge·FuseForge) 표와 프로젝트 스위치 표를 추가했다.
- `AGENTS.md`를 이 저장소를 수정하는 에이전트용 지도(구조·CI 체크·규칙)로 줄였다. Hard Rules는 그대로 두고, 중복이던 Skill Routing·Skill Selection 표는 `skills/SKILL.md`에만 둔다.
- `CLAUDE.md`는 `@AGENTS.md`와 Claude 전용 두 줄만 남겼다. 이전에는 명령 7개 중 3개만 적혀 있었다.
- 설치·업데이트·제거 상세는 `docs/setup/install.md`로 옮겼다.

## [1.10.0] - 2026-11-18

Crucible, shared gates, plan input, and command budgets.

### Added

- **`/oopforge:crucible`** (experimental) — 한 요청으로 Consult(계획 문서) → Craft → Refactor(필요할 때만)
  → Test(빈 곳 보강)를 차례로 실행한다. 계획 승인에서 한 번 반드시 멈추고, 이후에는 결정이 필요하거나
  검사가 실패할 때만 멈춘다. 자체 규칙은 없고 기존 워크플로를 그대로 쓴다. 보고는 마지막에 한 번.

### Changed

- **Gates** — 시작·이어하기·검증·완료 보고를 `skills/workflow/gates.md` 하나로 옮겼다. Craft·Refactor·Test·Crucible이
  같은 파일을 쓰고, Refactor·Test 명령은 더 이상 Craft 전체를 싣지 않는다. 명령 크기: refactor −28%, test −55%,
  craft +3%(계획 입력 추가).
- **Plan input** — 승인된 계획 문서(Consult가 쓴 Delivery Plan·Design 등)를 지정하면 그 결정은 확정으로 보고 다시 묻지 않는다.
  Assumptions에는 계획이 남긴 것만 쓰고, 계획과 코드가 어긋나면 멈추고 묻는다.
- **Environment Facts** — 알게 된 사실이 있을 때만 쓴다(`none` 줄을 매번 쓰지 않는다).
- **Command budget** — 생성된 명령마다 바이트 예산(`scripts/ci/command-budget.json`)을 두고 넘으면 검사가 실패한다.

## [1.9.0] - 2026-11-18

Public-versus-internal names and environment facts.

### Changed

- **Names** — 구조를 정당화하는 "사용자의 단어" 규칙은 이름마다 묻게 하는 규칙이 아니다.
  공개 이름(경로·엔드포인트·오류 코드·화면 문구·도메인 개념)만 묻고, 내부 이름은 기존 관례를 따른
  기본값으로 정해 목록 하나로 보여준다.
- **Environment Facts** — 완료 보고에 이번 세션에서 알게 된 환경 사실을 적는다. 사용자가 동의하면
  대상 프로젝트 `AGENTS.md`에 덧붙이고, 에이전트 메모리나 `.craft/`에만 두지 않는다.
- **Proof template** — 증명 결과에 걸린 시간, 토큰, 사람에게 물은 결정 수와 추천이 바뀐 수,
  설계 단계에서 잡은 결함과 그 비용을 기록한다. 채점기는 실행 전에 커밋을 기록하고, 이후 수정은
  재채점으로 따로 보고한다.
- **Context budget** — 대화가 한 번 자동 요약되었거나, 단계 둘 이상을 끝냈거나, 같은 상태 질문·같은 파일 읽기가 반복되면 안전한 지점에서 세션을 끊는다.
  안전한 지점은 실행 중인 에이전트·명령·머지가 없고, 변경이 커밋·기록되었고, `next-session-prompt.md` 가 커밋·대화 속 결정·남은 순서를 담은 때다.

## [1.8.3] - 2026-11-16

### Changed

- **Size gate** — 기존 파일 두 개 이하를 고치고 새 Aggregate·use case·port·endpoint·migration·트랜잭션 경계를 만들지 않으며
  의존성·공개 API를 바꾸지 않는 작업은 작은 작업이다. Assumptions와 OOP Contract는
  한 줄씩, 완료 보고는 `Changed`·`Verified`·`Scope drift` 세 줄이다. 규칙, 테스트,
  Scope drift는 그대로 적용된다. 측정에서 형식 분량은 줄었지만 비용은 거의 같았다.
  남은 출력의 대부분은 버그 수정 규칙이 요구하는 회귀 테스트다.
- **Evals** — `craft-small-fix` 케이스를 더했다.

## [1.8.2] - 2026-11-16

### Changed

- **명령에 workflow 본문 포함** — `craft`, `refactor`, `test` 명령은 workflow와 원칙 파일의
  본문을 명령 안에 담는다. 파일을 하나씩 읽는 턴이 없어진다. `claude plugin eval`
  측정에서 refactor는 10턴에서 4턴으로 줄었지만 계획을 더 길게 써서 비용은 거의
  같았다. Compforge craft에서는 비용이 약 34% 줄었다.
  원본은 계속 `skills/`이고, `scripts/ci/build-commands.py`가 복사한다. lint가
  `--check`로 어긋남을 잡는다. 스킬을 고친 뒤에는 이 스크립트를 다시 돌린다.

## [1.8.1] - 2026-11-16

### Changed

- **Live run** — 기본으로 꺼져 있다. 사용자가 그 요청에서 부탁했거나 대상
  `AGENTS.md`에 `OOPforge live run: on`이 있을 때만 서버를 띄운다. 꺼져 있으면
  `Live run: not run`과 손으로 확인할 것을 한 줄로 보고한다. 서버 실행이 팩에서
  가장 비싼 동작이라 Craft와 Refactor마다 돌지 않게 했다.
- **Refactor cleanup pass** — 기본으로 꺼져 있다. 사용자가 부탁했거나
  `OOPforge cleanup pass: on`이 있을 때만 `/simplify`를 돌린다.

## [1.8.0] - 2026-11-16

### Fixed

- **플러그인 로드 경로** — 모든 명령이 `${CLAUDE_PLUGIN_ROOT}/skills/workflow/`를
  먼저 읽고, 없을 때 symlink 설치 경로를 읽는다. 전에는 symlink 경로만 있어서
  세션 플러그인이나 `claude plugin eval`처럼 플러그인으로 로드되면 workflow를
  찾지 못하고 일반 지식으로 답했다. 패키징 검사가 두 경로를 함께 요구한다.
- **SKILL.md** — Workflow Rules 번호 `11`이 두 번 나오던 것을 고쳤다.

### Added

- **Review** — `/oopforge:review`는 끝난 변경 하나(현재 diff, 브랜치, PR, 붙여넣은 diff)를
  기준 커밋에 고정해 리뷰한다. 의견은 P1(머지 전 필수)·P2(머지 전 권장)·
  P3(선택)이고, 각 의견에 근거 줄과 가장 작은 수정 방향을 적는다. 도메인 규칙,
  레이어 방향, 트랜잭션·멱등성, API 계약, 마이그레이션, 권한을 본다. PR 본문의
  "먼저 봐 주세요"·테스트·자가 점검을 읽기 순서와 검증할 주장으로 쓴다. 코드는
  바꾸지 않고, PR 코멘트는 요청할 때만 단다. 팩 리뷰어(`scripts/ci/review`),
  `archlint.py`, 하네스의 버그 리뷰(`/code-review`)는 있으면 쓴다.
- **Refactor cleanup pass** — 검증이 통과한 뒤 하네스에 diff 범위 정리
  스킬(`/simplify`)이 있으면 한 번 돌리고, 테스트와 빌드를 다시 돌리고, 바뀐
  것을 refactor plan의 Verification에 적는다.
- **Live run** — `workflow/test.md`에 하네스의 실행 스킬(`/verify`, `/run`)로
  서버를 띄워 바뀐 엔드포인트를 실제로 호출하는 섹션이 있다. 테스트 파일을
  만들지 않는 관찰이라 E2E가 아니다. 기존 시작 명령과 로컬 설정만 쓰고, 외부
  서비스와 운영 환경은 부르지 않는다. Craft는 테스트 통과 후, Refactor는 첫
  단계 전과 마지막 단계 후에 같은 요청으로 이 섹션을 따른다.
- **Evals** — `evals/`에 `claude plugin eval` 케이스 세 개(review, consult,
  refactor)가 있다. 플러그인 유무를 비교해 점수 차이를 보고한다.

### Changed

- **Consult Review** — 설계, 코드 영역, 기존 코드 질문을 다룬다. 끝난 diff나
  PR은 `/oopforge:review`로 안내한다.
- **SKILL.md** — description을 3인칭으로, 핵심 용도부터 쓴다. `stability`는
  Agent Skills 스펙에 맞춰 `metadata` 아래로 옮겼다(claude.ai 업로드와 Skills
  API가 스펙 밖 키를 거부한다). 모든 스킬 파일을 SKILL.md에서 바로 링크하고,
  compaction 뒤에는 라우팅된 workflow를 다시 읽는다.
- **목차** — 100줄이 넘는 스킬 파일은 제목 아래 `Contents:` 한 줄을 둔다.
- **명령** — 모든 명령에 `argument-hint`가 있다.
- **패키징 검사** — SKILL.md frontmatter가 스펙 키만 쓰고 YAML을 깨는
  `: `가 없는지 확인한다.
