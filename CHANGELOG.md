# Changelog

완료된 사용자 가시 변경은 릴리스 전 `Unreleased`에 기록한다.
[Keep a Changelog](https://keepachangelog.com/) 형식.
미래 계획, 백로그, 내부 지표는 이 파일에서 관리하지 않는다.

## [Unreleased]

## [2.4.0] - 2026-12-28

### Changed

- **Jira 부모와 하위를 한 번에** — 한 요청에서 에픽이나 스토리와 그 하위 작업을 함께 말하면, 물어볼 것을 먼저 묻고 부모를 쓴 뒤 같은 차례에 하위 작업까지 쓴다. 전에는 부모만 쓰고 하위는 다음 차례로 미뤘다. 요청하지 않은 이슈는 만들지 않고, 하위는 최대 6개다. 트랙만 말하면 그 트랙의 하위만 쓴다.
- **실패한 수정의 뜻을 넓힘** — 버그 수정 플레이북에서, 재현 테스트가 통과해도 리뷰가 전에는 맞던 다른 입력에서 틀린 결과를 보이면 실패한 수정으로 센다. 덧붙이지 않고 빼고 다시 하며, 세 번이면 멈춘다.

### Fixed

- **새 카드와 부모 키 구분** — 에픽 키를 주고 그 아래 새 스토리를 부탁하면, 그 에픽을 고쳐 쓰지 않고 새 스토리를 쓴다.
- **리뷰 체크리스트 경로** — `consult`와 `craft`가 체크리스트를 찾는 팩 경로를 적었다. 전에는 설치본에서 파일을 못 찾아 그 단계가 빠질 수 있었다.

## [2.3.2] - 2026-12-23

### Changed

- **반복 문구 정리** — `craft`, `refactor`, `crucible`, `continuity`, `oop-discipline`, `SKILL.md`에서 같은 규칙을 두 번 말하던 문장을 한 곳으로 모았다. 규칙은 빼지 않았다. 설치 안내도 `docs/setup/install.md` 한 곳에 모았다. 근거: `docs/verification/trim-2026-12-23.md`.
- **중복 코드 정리** — 리뷰와 archlint의 겹치는 도우미를 합쳤다. 결과는 같다.

### Removed

- **비교 실험 도구와 기록** — `docs/proof/`, `scripts/proof/`, `docs/assets/`. 지원을 끝낸 하니스에서만 돌던 것이다. 옛 릴리스 기록은 v2.3.1 태그 링크로 바꿨다.

## [2.3.1] - 2026-12-23

### Added

- **나눈 뒤 중복 확인** — Refactor 체크리스트에 한 줄을 더했다. 파일을 나눈 뒤 같은 상수·타입·함수가 두 곳에 정의된 채 남지 않았는지 확인하고, 남았으면 하나만 두고 가져다 쓴다. 원래 있던 비슷한 구현을 합치는 일은 지금처럼 별도 작업이다.

### Changed

- 1.15.2 이하의 이력을 [`docs/releases/`](https://github.com/LooSung/domainforge/tree/v2.3.1/docs/releases)로 옮겼다. 내용은 그대로다.

## [2.3.0] - 2026-12-22

### Added

- **변경 범위 확인(Change reach)** — `workflow/gates.md`에 게이트 하나를 더했다. Craft와 Refactor가 이미 쓰이는 것의 이름·형태·의미를 바꾸기 전에 컴파일러가 못 잡는 연결(SQL·컬럼 목록, 문자열 키·경로, 직렬화 필드, 이벤트, 설정, mock)을 찾고, 이 저장소 밖에서 그것을 쓰는 곳(클라이언트, 형제 서비스, 같은 테이블을 쓰는 작업)을 적는다. 완료 보고에 `Reach: <쓰는 곳> — changed | unaffected | not checked (<이유>)` 줄이 생긴다. 읽지 않은 코드는 `unaffected`로 적지 않는다. 새 코드와 비공개 변경은 건너뛴다. 저장소 밖의 코드는 요청 없이 고치지 않는다.

### Changed

- Refactor의 표면 우선 순서가 "호출자가 드러난다"를 이 저장소 안의 호출자로 한정한다.
- `gates.md`가 통째로 들어가는 네 command의 크기 한도를 올렸다(craft·refactor·test·crucible, 각각 약 650바이트).

## [2.2.0] - 2026-12-21

### Added

- **Review: 두 번 따로 찾고 한 번 더 확인** — 새 스킬 `workflow/review-passes.md`. Review가 새 에이전트 둘에게 서로의 결과를 보여주지 않고 문제를 찾게 한다. 찾기 A는 diff 순서로, 찾기 B는 테스트부터 읽고 나머지는 diff 역순으로 읽는다. 그다음 새 에이전트 하나가 찾은 지적마다 기준 커밋의 코드를 다시 열어 확인하고, 확인된 지적만 P1–P3에 올린다. 떨어진 수는 보고서의 `Passes` 줄(`Dropped after verify`)에 적는다. 하네스가 에이전트마다 모델을 고를 수 있으면 찾기 A와 확인은 가장 강한 모델, 찾기 B는 한 단계 낮은 모델로 돈다(Claude Code 예: Fable과 Opus, Opus와 Sonnet). 기본으로 켜져 있다. 대상 프로젝트 `AGENTS.md`에 `DomainForge review passes: single`이 있거나, diff가 1,000줄(추가+삭제, lock·생성 파일 제외)을 넘거나, 에이전트를 띄울 수 없으면 한 번 찾고 같은 세션에서 확인하며, 그 이유를 Not checked에 `Second pass: not run`으로 적는다. 기본 review는 에이전트를 최대 셋 띄운다.

### Changed

- Crucible의 독립 리뷰는 review를 single mode로 돌린다(띄워진 에이전트는 다시 에이전트를 띄우지 못할 수 있다).

## [2.1.0] - 2026-12-18

### Added

- **Rust 기능 slice workspace (`rust-axum-slices`, experimental)** — 기능이 둘 이상이거나 여러 사람·에이전트가 병렬로 고치는 Rust Axum 서비스를 위한 세 번째 구조. 기능마다 crate 하나, 기능끼리는 서로를 의존하지 않고 조립 crate만 기능을 적는다. 기능의 SQL은 `app` 안 비공개 모듈 `db`에 두고, CI가 그 SQL을 서비스가 쓰는 DB 엔진으로 실제 실행할 때만 저장소 trait 없이 갈 수 있다(아니면 `lang/rust-axum-ports.md`의 저장소 trait을 유지). trait는 외부 서비스와 기능 간 협력에만 두고, 협력 실패를 빈 값으로 바꾸지 않는다. 기능마다 동시성 전략 하나를 적는다. 새 스킬 `lang/rust-axum-slices.md`, `skeleton/lint-enforcement-rust-slices.md`.
- **구조 선택** — `lang/rust-axum.md`가 새 프로젝트에 셋 중 하나를 권한다: 기능 하나면 `rust-axum-layered`(기본), 기능 둘 이상이나 병렬 작업이면 `rust-axum-slices`, 출고되는 outbound 어댑터가 둘 이상이면 `rust-axum-hexagonal`. 기존 workspace를 이 기준으로 리뷰하지는 않는다.
- **참조 예제 `examples/calculator-rust-slices`** — 계산과 메모리(M+) 두 기능, `sqlx` 0.9.1로 SQLite에서 SQL을 실제로 돌린다(`libsqlite3-sys` 0.40.0, RUSTSEC-2026-0459 이후 버전). 거절하는 조건부 쓰기(409 `memory_changed`), 경로표 하나(`OpenApiRouter`), `connect()`/`compose()` 분리, 규칙마다 심은 위반으로 자기 검사하는 `boundaries.rs`. examples CI에 들어간다.
- **`archlint.py slices <root>`** — 루트 `Cargo.toml`의 `[workspace.metadata.domainforge]`(structure, domain, features, composition, domain_allow)를 읽어 `S0 config`, `S1 feature-dependency`, `S2 domain-dependency`, `S3 db-visibility`, `S4 sql-outside-db`를 낸다. Python 3.11 이상이 필요하고, 그 미만에서는 `slices`만 exit 2이고 `layered`·`cqrs`는 그대로 돈다. arch-lint CI가 예제에 돌린다.
- **domain review의 slices 읽기** — slices workspace 안에서는 도메인을 설정 표로만 정하고, `domain_allow`를 빼고 framework import를 보고, `pub` 필드는 불변식을 지키는 struct(비공개 필드, `Result`/`Option` 팩토리, `TryFrom`·`FromStr` impl)에서만 보고한다. 규칙 ID `ARCHLINT_SLICES_CONFIG`, `ARCHLINT_FEATURE_DEPENDENCY`, `ARCHLINT_DOMAIN_DEPENDENCY`, `ARCHLINT_DB_VISIBILITY`, `ARCHLINT_SQL_OUTSIDE_DB`. slices가 아닌 코드에서 무엇을 지적하는지는 그대로이고, 두 가지만 달라졌다. (1) 도메인 `.rs` 파일의 중괄호 root import(`use {serde, tokio};`)도 framework import로 읽는다. 로컬 crates.io 캐시의 Rust 파일 28,337개에서는 이 때문에 새로 생긴 지적이 0건이었다. (2) PR 리뷰가 archlint 지적을 경로·규칙·대상(S1·S2는 crate, S3는 모듈이나 경로, S4는 sqlx 키, S0는 설정 키, C2는 메서드)으로 구분한다. 그래서 같은 파일의 두 번째 위반은 새 지적이고, 대상이 그대로인 채 내용만 바뀐 것(C2의 반환 타입 변경 등)은 새 지적이 아니다. L1 flat-package는 섞인 계층 수가 늘 때만 악화로 본다.
- `lang/rust-axum-ports.md`: RPITIT 포트와 `Dyn*` 쌍 대안(참조 없음), `connect()`/`compose()` 분리. `lang/rust-axum-traps.md`: 비-UTF-8 경로 조각, 배열을 받는 `deny_unknown_fields`.

### Changed

- **`expect_used`** — 테스트 밖에서도 deny를 유지하되, 이유를 적은 `#[expect(clippy::expect_used, reason = "..")]` 하나를 그 item에 붙이는 것은 허용한다. 이유 없는 `#[expect]`는 `allow_attributes_without_reason = "deny"`가 있는 곳(slices 참조)에서 Clippy가 막고, 그 밖에서는 리뷰가 본다. 테스트 밖의 `#[allow(clippy::expect_used)]`는 금지다.
- **20줄 규칙** — 숫자는 그대로이고 예외 둘을 적었다: 한 `match`가 본문인 표 함수(arm마다 한두 줄), 기준 코드와 줄 단위로 맞춰야 하는 이식 코드. domain review의 `METHOD_TOO_LONG`은 Rust match 표만 건너뛴다(정확한 판정은 `scripts/ci/review/method_length.py`). 이식 코드는 리뷰가 볼 수 없으니 PR에 적는다.
- `archlint.py layered`는 slices workspace 안의 `.rs`를 보지 않는다(다른 서비스에 `controller/`가 있는 monorepo에서 `app/service.rs`가 `L1 misplaced`로 나오던 오탐).
- `templates/github/domainforge-domain-review.yml`이 v2.1.0을 가리킨다(slices 검사는 2.1.0부터 있다).

## [2.0.0] - 2026-12-16

### Changed (Breaking)

- **이름을 OOPforge에서 DomainForge로 바꿨다.** 지원 언어가 Java·Python·Kotlin·NestJS·Rust로 늘어 "OOP"가 팩의 핵심(DDD 전술 설계, layered/hexagonal 구조, 단계별 흐름)을 가리키지 못했다. 규칙과 workflow는 그대로이고, "OOP Contract", `skills/oop/`, `principles/oop-discipline.md` 같은 개념 이름도 그대로다.
- 바뀐 이름: 저장소 `LooSung/domainforge`, plugin과 marketplace 항목 `domainforge`, 명령 `/domainforge:*`, Codex·Antigravity 호출 `Use DomainForge …`, 설치 위치 `~/.domainforge`, 하네스 링크 `~/.claude/skills/domainforge`·`~/.claude/commands/domainforge`·`~/.codex/skills/domainforge`·`~/.gemini/config/skills/domainforge`, 활성화 프로브 `DOMAINFORGE_ACTIVATION_PROBE`/`DOMAINFORGE_LOADED`, 환경 변수 `DOMAINFORGE_HOME`·`DOMAINFORGE_REPO_URL`·`DOMAINFORGE_BRANCH`, 예제 패키지 `com.domainforge.example`, 레지스트리 schema `domainforge.skill-stability.v1`, proof schema `domainforge.proof-evaluation.v2`.
- 옛 이름은 호환 없이 바로 끊었다. `/oopforge:*`, `~/.oopforge`, `OOPFORGE_*`는 더 이상 동작하지 않고 `install.sh update`는 옛 링크를 지우지 않는다. 옛 링크와 clone을 지우고 새로 설치하는 순서(이미 2.0.0으로 pull된 `~/.oopforge`도 포함)는 `docs/setup/install.md`의 "Upgrade from OOPforge 1.x"에 있다. FuseForge는 0.18.0 이상이 필요하다.
- domain review가 PR에 남기는 요약 댓글의 표지가 `<!-- domainforge-domain-review -->`로 바뀌어, 이미 요약 댓글이 있는 PR에는 새 댓글이 하나 더 달린다.
- 재사용 domain review workflow의 입력이 `oopforge_ref`에서 `domainforge_ref`로 바뀌었다. `templates/github/domainforge-domain-review.yml`은 v2.0.0을 가리킨다. GitHub Actions `uses:`는 저장소 이름 변경 redirect를 믿지 말고 `LooSung/domainforge`로 고친다.
- **명령 예산** — 명령 본문의 이름이 한 번에 3바이트씩 늘어 네 명령이 예산을 넘었다. 새 크기 바로 위 100단위로 올렸다: craft 20800→20900, refactor 19200→19300, test 12500→12600, crucible 12000→12100 (실측 20830, 19235, 12542, 12030). 늘어난 내용은 이름뿐이다.
- 호환 약속(`docs/reference/support-scope.md`, 실험 스택 안내)이 1.x에서 2.x로 바뀌었다. 날짜가 붙은 기록(이전 CHANGELOG 항목, `docs/releases/`, `docs/verification/`, `docs/proof/results/`, `docs/assets/craft-demo.cast`)은 당시 이름 OOPforge를 그대로 둔다.

### Changed

- `AGENTS.md` Checks: `lint-skills.sh` 주석을 스크립트가 실제로 하는 일에 맞췄다. `AGENTS.md`에서는 `skills/` 아래 `.md` 경로만 존재를 확인하고(`docs/`, `scripts/` 경로는 보지 않는다), 두 `plugin.json`의 JSON 문법·버전 일치와 `.claude-plugin/plugin.json`의 경로도 검사한다.
- `CLAUDE.md`에서 `.claude-plugin/`과 `commands/`를 설명하던 문장을 뺐다. `CLAUDE.md`가 불러오는 `AGENTS.md` Layout 표에 같은 내용이 있다.

## [1.24.0] - 2026-12-16

### Changed

- gates Verification: 테스트·스크립트·서버 기동·live 요청 전에 남아 있는 데이터베이스(로컬 개발 DB 포함)의 스키마나 데이터가 바뀌는지(마이그레이션, seed, 롤백, 기동 시 자동 마이그레이션) 확인한다. 바꾸는 일은 사용자가 대상과 범위를 밝혀 요청했을 때만 한다. SQL 파일, 빌드 통과, 승인된 계획, Live run 동의는 그 요청이 아니다. 대상·변경·되돌리는 방법을 보여 주고 기다린다. 승인 없이 쓸 수 있는 단계만 보류하고 안전한 검사는 계속한다. 잘못 적용한 것을 묻지 않고 되돌리지 않는다. 테스트가 만들고 지우는 DB는 예외다.
- crucible Stops: 계획 승인 뒤에도 `gates.md`가 요구하는 승인에서는 멈춘다. long-run: 사용자가 정한 승인 지점과 `gates.md`의 필수 승인을 따로 지킨다. implement: 첫 통합 테스트 전에 위 항목을 적용하고, DB 승인 대기로 보류된 필수 검사가 있으면 use case를 완료로 치지 않는다.
- **명령 예산** — 위 gates 문장(454바이트)이 네 명령에 복사되고, crucible은 Stops 첫 문장이 9바이트 줄었다. 새 크기 바로 위 100단위로 올렸다: craft 20400→20800, refactor 18800→19200, test 12100→12500, crucible 11600→12000 (실측 20797, 19199, 12497, 11994). 마이그레이션 파일을 쓰라는 요청, 승인된 계획, Live run 동의만으로 로컬이나 공유 DB가 바뀌는 일을 막는 값이다.

## [1.23.0] - 2026-12-16

### Changed

- Rust Axum(experimental): Rust를 고르면 기본 구조는 `rust-axum-layered`다. `rust-axum-hexagonal`은 한 port에 실제로 함께 배포되는 outbound adapter가 둘 이상이거나(test fake만으로는 해당하지 않는다), 컴파일러가 의존 방향을 막아 줘야 할 때만 권한다. stack은 여전히 사용자가 정하고, 이미 hexagonal인 프로젝트는 review 지적 대상이 아니다. 공통 선택 표(`lang/backend-stack.md`)는 그대로 두고, 그 아래에 Rust 기준을 가리키는 한 줄을 넣었다(`lang/rust-axum.md`).
- Rust Axum: Java/OOP 용어를 Rust 형태로 옮긴 표를 넣었다. class → `struct` + `impl`, interface → port나 실제 두 번째 구현이 있을 때만 쓰는 `trait`, `@Transactional` → adapter가 여는 TX 또는 명시적 `Tx` 값, 닫힌 집합의 다형성 → `enum` + `match` 등이다. 여기서 "OOP"는 상속이 아니라 캡슐화와 불변식을 뜻한다는 문장도 함께 넣었다.
- Rust Axum layered: domain 필드는 private로 둔다. 한 crate에서는 `pub(crate)` 필드를 service와 controller가 읽고 쓸 수 있기 때문이다. domain review가 layered domain(`src/domain/`, `src/domain.rs`)에서 crate root까지 보이는 필드(`pub(crate)`, `pub(in crate)`, `domain` 밖으로 올라가는 `super` 경로)를 `PUBLIC_MUTABLE_DOMAIN_FIELD`로 보고한다. hexagonal의 `domain` crate에서는 그대로 허용된다.
- Rust Axum의 Traps와 "What the checks cannot see" 절을 새 experimental skill `lang/rust-axum-traps.md`로 옮겼다. 내용은 그대로이며, `rust-axum.md`를 200줄 제한 안에 두기 위해서다.
- 측정: Sonnet으로 `review-rust-pasted-diff`를 최종 코드에서 5회 돌렸다. findings 채점은 5회 모두 통과했다. 형식 채점까지 모두 통과한 것은 3회이고, 2회는 P3 지적에 요청 문단이나 `Next:`가 빠져 형식 채점 1~2개가 떨어졌다. 같은 조건에서 v1.22.0은 2회 중 1회가 모두 통과했다. 다른 언어와 예제 코드는 바뀌지 않았다.

## [1.22.0] - 2026-12-16

### Changed

- Rust Axum(experimental): DB 같은 async I/O port의 기본형을 `Arc<dyn Port>` + `#[async_trait]`로 정했다. port를 하나 더 붙여도 router state와 handler가 그대로이기 때문이다. 이 경우 `application`의 경계 검사에 `async-trait`을 허용하고, async 테스트용 `tokio` dev-dependency는 검사에서 뺀다(`lang/rust-axum-ports.md`).
- Rust Axum: transaction은 adapter가 연다. port 호출 하나(`save(calculation, outbox)`)가 Aggregate와 outbox 메시지를 한 commit으로 저장한다. TX를 thread(`ThreadId`, thread-local)로 찾지 않는다. async task는 `.await` 뒤에 다른 thread에서 이어질 수 있다. 한 use case가 여러 번 저장해야 하면 명시적 `Tx` 값을 넘긴다.
- `calculator-rust-hexagonal`: `TransactionRunner`와 thread별 TX를 뺐다. handler는 outbox 메시지를 돌려주고, service가 이벤트를 dispatch한 다음 한 번에 `save`한다. 테스트 수는 39개로 같다. 중첩 TX 거부와 TX 안 panic을 보던 테스트 둘은 handler panic 테스트와 "Aggregate와 outbox를 함께 저장" 테스트로 바뀌었다. 다른 언어 예제는 그대로이고, `oop/domain-events.md`에 Rust 예외를 한 줄 적었다.
- 근거: `docs/verification/rust-axum-async-ports-2026-12-16.md`. sqlx 0.8 + SQLite로 네 변형을 만들어 비교했다. 기존 방식(thread로 TX 찾기)은 동시 20건 중 0~1건만 저장했다.
- 측정: Sonnet으로 `review-rust-pasted-diff`를 1회 돌렸다. 채점 8개를 모두 통과했다.

## [1.21.1] - 2026-12-16

### Fixed

- `AGENTS.md`: 예제 CI 단계를 다시 돌려야 하는 경우에 `scripts/ci/archlint_rust.py` 수정도 넣었다. `archlint.py`가 Rust 규칙을 이 파일에서 가져오므로, 이 파일만 고쳐도 arch-lint 결과가 바뀐다.

## [1.21.0] - 2026-12-16

### Changed

- Rust Axum(experimental): port와 wiring 규칙을 `lang/rust-axum.md`에서 새 skill `lang/rust-axum-ports.md`로 옮겼다. 새 skill에는 두 규칙을 더했다. 데이터베이스, 네트워크, 파일에 닿는 port는 async로 두고 use case가 `.await`한다. async 경로에서는 blocking I/O나 긴 CPU 작업을 `spawn_blocking`으로 보내고, `std::sync::Mutex` guard를 `.await` 너머로 쥐지 않는다.
- `rust-axum-hexagonal`의 규칙, skeleton, 예제에서 구현이 하나뿐인 inbound port(`provided/Calculate`)를 뺐다. web adapter가 `Arc<CalculateService>`를 쥐고 `handle`을 직접 부르며, command·result·error 타입은 `application/src/service/`의 service 옆에 둔다. 500 테스트는 대역 service 대신 실패하거나 panic하는 `TransactionRunner`를 진짜 service에 붙여 확인한다. 테스트 수는 39개 그대로다. CQRS 예제는 `oop/cqrs.md`대로 `command/`·`query/` port를 유지한다. 옛 skeleton으로 만든 프로젝트는 그대로 동작한다.
- 측정: Sonnet으로 `review-rust-pasted-diff`를 1회 돌렸다. 모든 채점(`findings`와 정규식 `format` 일곱 개)을 통과했고, 리뷰의 `Read:` 줄에 `lang/rust-axum.md`와 `lang/rust-axum-ports.md`가 함께 있었다.

## [1.20.0] - 2026-12-16

### Changed

- Design은 outbound port를 후보로만 적고, Implement 2단계에서 use case와 port fake를 쓴 use-case test를 함께 쓰며 그 use case가 부르는 메서드만 port에 더한다. 뒤의 use case가 부를 수 있는 후보는 남기고, 아무 use case도 부르지 않는 후보는 마지막 cycle에서 버린다. Design이 놓친 port는 이때 더한다. 더하거나 버린 것은 완료 보고의 Design Decisions에 적는다. use case 시그니처는 그대로 Design에서, 외부 계약은 그대로 Delivery Plan에서 정한다. 구현 순서(domain → use case → outbound adapter → inbound adapter → integration test)는 바뀌지 않았다. Skeleton은 port를 메서드 없는 빈 타입으로 만든다.
- library-loan 가이드: `LoanRepository`에서 `findById`를 뺐다. 이 slice의 `borrowBook`은 부르지 않고 `returnBook`은 범위 밖이다. 5단계 Application 절에서 use-case test를 service와 함께 쓰라고 가리킨다.

## [1.19.2] - 2026-12-14

### Changed

- Review의 지적 형식을 분명히 했다. P3를 포함한 모든 지적이 지적 형식을 따르고, P3도 목록 항목이나 한 줄짜리로 쓰지 않는다. 굵은 요청은 질문 하나나 요청 하나인 한 문장으로 따로 한 문단에 두고, 리포트에서 굵게 쓰는 글은 그것뿐이다(제목, 개수, 라벨은 굵게 쓰지 않는다). **Not checked**에는 확인하지 못한 것과 그 이유만 적는다. 눈에 띈 문제는 심각도를 붙인 지적이 되거나 빠지며, Not checked 항목이 되지 않는다. 변경 전부터 있던 문제가 변경을 이해하는 데 걸리면 그 문제 때문에 확인하지 못한 것을 Not checked에 적는다.
- **Evals** — `review-rust-pasted-diff`의 `findings` 채점에서 결함마다 어긴 규칙의 이름을 대라는 조건을 뺐다. 통과 줄은 세 결함을 보고하는지만 보는데 머리말과 항목 1·2는 규칙 이름까지 요구해 기준이 서로 맞지 않았다. 두 리뷰 케이스의 LLM `format` 채점은 지우고 정규식 채점 일곱 개(`format-target`, `format-title`, `format-no-bullet-finding`, `format-pointer`, `format-request`, `format-bold-only-request`, `format-one-sentence`)로 바꿨다. LLM 채점은 형식대로 손으로 쓴 리뷰도 통과시키지 못했고, 형식과 상관없는 문구만 바꿔도 판정이 뒤집혔다. 새 채점은 리포트 머리 줄과 지적 형식(태그 붙은 제목 줄, `파일:줄` 위치, 따로 한 문단인 한 문장짜리 굵은 요청, 요청 말고는 굵은 글 없음, 목록형·한 줄짜리 지적 없음)을 확인하고, 말투와 Not checked 내용은 정해진 규칙으로 판정할 수 없어 채점하지 않는다. 정규식은 `evals/build-format-graders.mjs`가 만든다. `findings` 가중치는 7로 올려 점수의 절반을 유지한다.
- 측정(Sonnet 판정, `docs/verification/review-eval-format-2026-12-14.md`): 고친 리뷰로 새로 돌린 16회 중 12회가 모든 채점을 통과했다(이전 LLM `format`은 0/20). `findings`는 32회 중 31회 통과했다. 굵은 요청이 없는 P3 지적은 49개 중 41개에서 34개 중 8개로 줄었다.

## [1.19.1] - 2026-12-14

### Changed

- Review가 붙여 넣은 diff를 포함해 모든 대상에서 판정 전에 Hard Rules(`AGENTS.md`), `oop-discipline.md`, 리뷰어 체크리스트, 그리고 `lang/backend-stack.md`가 그 diff의 스택에 지정한 언어 스킬을 파일로 연다. 리포트에는 연 팩 파일을 적는 `Read:` 줄이 생겼고, 열지 못한 파일은 **Not checked**에 적는다. Sonnet으로 `review-rust-pasted-diff`를 문구 두 판으로 2회씩 돌린 4회 모두 Hard Rules와 `lang/rust-axum.md`를 열었다(이전 2회는 둘 다 열지 않았다). `findings` 채점은 첫 문구에서 2/2, 최종 문구에서 0/2로 4회 중 2회 통과했고(이전 0/2), `format`은 4회 모두 실패했다. Python 대조 케이스는 4회 모두 `findings`가 통과했고 `format`은 1회 통과했다(`docs/verification/rust-review-eval-2026-12-14.md`).
- **Evals** — `review-rust-pasted-diff`에서 hexagonal diff의 controller→repository 결함을 뺐다. 그 규칙은 layered 배치의 Hard Rule이라 이 diff의 채점 기준이 아니다.

## [1.19.0] - 2026-12-14

실험적 Rust + Axum 백엔드를 넣었다. FuseForge는 Rust 백엔드를 지원하지 않으며, 0.14.1부터 선택 단계에서 Rust 백엔드를 내놓지 않고 OOPforge만 쓰도록 안내한다.

### Added

- 실험적 스택 `rust-axum-layered`, `rust-axum-hexagonal`(+ CQRS)의 계산기 3종(`calculator-rust-*`). Axum 0.8, Rust 1.100(edition 2024) 기준이고 OpenAPI 문서를 `/v3/api-docs`로 낸다(Swagger UI 없음). Kotlin 계산기를 옮긴 것이고, 다르게 동작하는 부분은 각 README에 적었다. layered는 `controller`·`service`·`repository`·`domain` 모듈을 둔 crate 하나이고 `tests/architecture.rs`가 경계를 본다. hexagonal 두 종은 `domain`·`application`·`adapters`·`app` workspace이고, `domain`은 `thiserror`와 `uuid`에만 의존하며 crate 의존성과 `boundaries.rs`가 경계를 지킨다. 셋 다 Clippy에서 테스트 밖의 `unwrap`·`expect`를 막는다. 저장소는 in-memory뿐이라 DB 연동 예제는 없고, FuseForge는 Rust 백엔드를 지원하지 않는다.
- `lang/rust-axum.md`는 Hard Rule의 Rust 형태, 레이어·crate 배치, 오류를 HTTP로 바꾸는 규칙, dyn 호환 포트, probe에서 확인한 Axum 함정을 정한다. `skeleton/lint-enforcement-rust.md`는 cargo 경계 테스트, Cargo의 Clippy 설정, archlint와 도메인 리뷰의 `.rs` 규칙을 정한다.
- **Evals** — Rust Axum diff를 리뷰하는 `review-rust-pasted-diff` 케이스를 더했다.

### Changed

- `archlint.py`가 Rust 구조를 읽는다. layered에서는 `controller.rs`처럼 폴더 옆에 둔 모듈 루트를 그 레이어로 보고, controller가 repository 모듈을 경로로 직접 부르면 위반이다. CQRS에서는 `*_query_service.rs`의 변경 호출과 `&mut self`, `*_command_service.rs`의 public 함수나 trait 구현 함수가 읽기 타입을 돌려주는 것을 잡는다. `target/`, `tests/`, `#[cfg(test)]` 모듈은 건너뛴다.
- 도메인 리뷰가 `.rs`를 읽는다. `domain`의 프레임워크 경로(axum, tokio, serde, sqlx 등)와 `pub` 필드를 보고하고, 파일 300줄·함수 20줄 규칙도 적용한다. `.rs` 파일이 있는 대상 프로젝트는 고정된 ref를 올리면 지적을 새로 받을 수 있다. Java·Kotlin·Python·NestJS 결과는 그대로다.

## [1.18.0] - 2026-12-11

지원 하니스가 바뀌었다. Antigravity가 들어왔다. Claude Code와 Codex CLI의 경로와 호출은 그대로다. FuseForge와 함께 쓰려면 FuseForge 0.14.0 이상이 필요하다.

### Added

- **Antigravity 지원** — `install.sh`가 `~/.gemini/config`가 있으면(`INSTALL_ANTIGRAVITY=1`이면 없어도) `~/.gemini/config/skills/oopforge` 링크를 만든다. Codex 링크와 같은 방식이고, `uninstall.sh`와 `doctor.sh`도 그 링크를 다룬다. Antigravity 앱과 `agy` CLI에서 `Use OOPforge craft: <요청>`처럼 부른다. Antigravity용 플러그인 매니페스트는 넣지 않았다. 설정은 `docs/setup/antigravity.md`.
- **`harness-smoke.sh live antigravity`** — 임시 작업 폴더의 `.agents/skills/oopforge`에 후보 스킬 사본을 실행별 표식과 함께 연결해 Test 경로를 확인하고, 링크 없는 폴더에서 `OOPFORGE_NOT_LOADED`를 확인한다. 통과는 링크가 있을 때 후보 사본의 글이 모델에 닿았다는 뜻이다. Antigravity가 그 폴더를 스킬로 등록했다는 것과 전역 링크로 로드된다는 것은 이 검사로 알 수 없다.
- **`docs/verification/antigravity-2026-12-11.md`** — `agy` 1.5.28에서 돌린 기록이다. 후보 스킬 사본을 `~/.gemini/config/skills/oopforge`에 연결하자 `agy`가 그 항목을 스킬 목록에 냈고, 활성화 프로브에 사본에만 있는 표식 줄까지 답했다. 링크를 만들기 전에는 목록에 없었고, 지운 뒤에는 목록에도 없고 프로브에도 답하지 않았다. 작업 폴더 링크로 돌린 실행은 후보의 답을 냈지만, Antigravity가 그 폴더를 스킬로 등록했는지는 보여 주지 못한다. smoke의 첫 문구는 실패해서 고쳤다. 설치된 `~/.oopforge`를 가리키는 링크로 로드한 실행, 활성화 프로브 이후의 실제 워크플로 요청, Antigravity 앱은 돌려 보지 않았다.

## [1.17.0] - 2026-12-11

Crucible이 Build 뒤에 새 에이전트의 리뷰를 한 번 받는다. 계획에는 Review Focus가 생겼고, bug-fix는 수정이 세 번 실패하면 멈춘다.

### Added

- **Crucible의 독립 리뷰** — Build가 commit한 뒤, 이 세션의 맥락이 없는 새 에이전트 하나가 `workflow/review.md`로 그 commit 범위를 한 번 리뷰한다. 리뷰어는 계획 경로와 commit 범위만 받고, 읽기만 한다. P1·P2 지적은 Review가 붙이는 `Next` 줄로 나눈다. `craft`는 실패하는 테스트로 재현될 때만 bug-fix 경로로 따로 commit해 고치고, 재현되지 않으면 미확인으로 보고한다. `refactor`는 Refactor 단계가, `test`는 Test 단계가 받는다. 고친 뒤 다시 리뷰하지 않는다. 고치지 않은 지적은 완료 보고의 Remaining Risks에 `Next` 줄과 함께 남고, `Next` 줄이 없는 P1·P2 지적은 사용자에게 묻는 멈춤이다. 에이전트를 띄울 수 없는 하네스에서는 `Review: not run — <이유>`를 적고 새 세션에서 돌릴 Review 명령을 알려 준다. 프로젝트 `AGENTS.md`에 `OOPforge independent review: off`를 적으면 띄우지 않는다. Crucible 한 번에 에이전트 하나가 더 돌고 수정 commit이 생길 수 있다.
- **Delivery Plan의 Review Focus** — 계약이 암시하지만 테스트 전략에 없는 입력(경계값, 빈 입력이나 중복 입력, 반복 요청, 순서가 어긋난 상태)을 적고, 입력마다 기대 결과와 그것을 지킬 테스트를 붙인다. 결과가 정해지지 않은 입력은 Open Questions로 간다. Crucible의 Test 단계가 빠진 테스트를 채우고, Review는 테스트 없는 입력을 P2로 본다.
- **bug-fix의 세 번 실패 규칙** — 재현 테스트가 여전히 실패하거나, 통과했지만 다른 테스트가 깨지면 실패한 수정이다. 실패한 수정은 다음 시도 전에 걷어 낸다. 세 번 실패하면 네 번째를 시도하지 않고 멈춘다. 구조를 다시 보고(규칙이 엉뚱한 객체에 있는지, 같은 상태를 두 곳이 쓰는지, 고칠 때마다 실패가 자리를 옮기는지), 세 번의 시도와 각각이 보여 준 것을 보고한 뒤 새 원인으로 계속할지 별도의 Refactor·Design 작업을 열지 묻는다. Crucible의 멈춤 조건에도 넣었다.
- **`docs/verification/crucible-review-2026-12-11.md`** — Claude Code에서 돌린 실측 4회의 기록이다. 계획 단계가 Review Focus라는 이름만 알려 줬을 때는 리뷰 질문 목록이 나와서, 정의를 Crucible의 Plan 단계에 넣었다. 그 뒤 실행에서는 리뷰어가 한 번 뜨고 아무것도 바꾸지 않았으며, 테스트 없는 Review Focus 입력을 P2로 잡았다. 손으로 심은 결함은 P1로 잡혀 실패하는 테스트와 함께 따로 commit됐다. 끄는 줄을 적으면 에이전트가 뜨지 않았다. 재현되지 않는 지적, `refactor` 지적, 세 번 실패 멈춤, 에이전트를 띄울 수 없는 하네스, Codex는 실행해 보지 않았다.

### Changed

- **Review 대상** — commit 범위(`<base>..<head>`)를 받은 그대로 리뷰한다. 연결된 작업 카드뿐 아니라 승인된 계획도 범위를 판단하는 근거로 읽는다.
- **"에이전트를 시작하지 않는다"의 예외** — `docs/project/positioning.md`. OOPforge가 시작하는 에이전트는 Crucible의 Build 끝에 도는 읽기 전용 리뷰어 하나뿐이다. 단계를 다른 에이전트에게 넘기지 않고 동시에 돌리지 않는 것은 그대로다. "읽기 전용"은 프롬프트의 지시이고, 편집 도구가 없는 에이전트 정의를 배포하지는 않는다.
- **명령 예산** — crucible 10100→11600. 늘어난 1,506바이트는 계획의 Review Focus 정의, 리뷰어를 띄우는 방법, 지적을 단계로 나누는 규칙, 멈춤 조건 두 줄, 완료 보고의 Review 줄이다. 만든 에이전트만 자기 결과를 점검하던 것을 바꾸는 값이다.
- `README.md`·`README.ko.md`의 명령 표와 프로젝트 스위치 표, `docs/reference/methodology.ko.md`, `docs/reference/support-scope.md`, `docs/guides/harness-guardrails.md`, `docs/guides/library-loan/03-delivery-plan.md`의 예시 계획에 위 내용을 반영했다.

## [1.16.1] - 2026-12-11

README의 시작점을 FuseForge로 옮겼다. 처음 오는 사람은 FuseForge 하나만 설치하면 된다.

### Changed

- **README 시작점** — `README.md`와 `README.ko.md`의 Forge family 표에서 FuseForge 행을 시작점으로 안내하고(실험적), Install 맨 앞에 "Forge가 처음이라면" 안내와 FuseForge 설치 두 줄을 넣었다. 기존 OOPforge 설치 줄은 이 팩만 설치하는 방법으로 이름을 붙여 그 뒤에 그대로 두었다. `.claude-plugin/marketplace.json`에서는 FuseForge 항목의 설명을 바꾸고, FuseForge를 설치하면 나머지 두 팩도 함께 설치되게 했다. 스킬, 명령, 스크립트는 바뀌지 않았고 OOPforge는 전과 같이 단독으로 설치하고 쓸 수 있다.
- `AGENTS.md` Checks 목록을 CI 워크플로와 맞췄다. `./scripts/ci/harness-smoke.sh static`, 셸 문법 검사(`bash -n`), `shellcheck`를 더했고, 예제에 도는 `archlint.py`·`lint-imports`(`arch-lint.yml`)와 예제 테스트(`examples.yml`)는 언제 돌리는지 한 문단으로 적었다. `commands/`는 craft·refactor·test·crucible의 인라인 블록만 생성물이고, `skills/principles/oop-discipline.md`를 고쳐도 다시 생성해야 한다고 바로잡았다(`CLAUDE.md`의 같은 문장 포함). 명령 예산은 생성물만이 아니라 `commands/*.md` 전부에 적용된다고 고쳤다. Layout 표에 `scripts/proof/`와 `evals/`를 넣었다.
- `CLAUDE.md`에서 `AGENTS.md`와 겹치던 명령 재생성 문장을 뺐다. 규칙은 `AGENTS.md` Checks 아래에 한 번만 두고, 생성된 블록이 아니라 스킬 원본을 고친다는 말을 그 자리로 옮겼다. `AGENTS.md` Layout 표의 `gates.md` 설명은 Hard Rules의 명령 예산 항목과 겹쳐서 줄였다.

## [1.16.0] - 2026-12-02

길게 맡기는 작업을 위한 규칙: 기본 브랜치에서는 수정 전에 묻고, 실제로 돈 테스트만 통과로 치고, 맡긴 순서대로 묶음 단위로 진행한다. 공통 코어 추출 플레이북을 넣었다.

### Added

- **Branch 단계 (Startup 게이트)** — `main`, `develop`, 기본 브랜치에서는 첫 수정 전에 멈추고 거기서 작업할지 묻는다. 작업 브랜치가 없으면 에이전트가 만들지(`feature/…`, `refactor/…`, `bugfix/…`) 사용자가 만들지 묻는다. 파일을 고치지 않는 작업은 멈추지 않는다. Crucible은 이 질문을 Build 직전의 계획 승인과 함께 묻고, 다른 에이전트가 위임한 실행은 묻지 않고 프롬프트가 정한 브랜치를 쓴다. 기본 브랜치에서 실행 작업을 시작하면 전에는 없던 질문이 한 번 생긴다. 프로젝트 `AGENTS.md`에 `OOPforge branch check: off`를 적으면 묻지 않는다. 사람 없이 도는 실행(headless)은 기본 브랜치에서 수정 전에 멈추므로, 작업 브랜치에서 돌리거나 이 줄을 적어야 한다. `scripts/proof/run-comparison.sh`는 비교 작업 공간을 `proof-run` 브랜치에서 돌리도록 바꿨다.
- **`workflow/long-run.md` (실험적)** — 사용자가 "순서대로 쭉 진행"을 맡겼거나 같은 작업에 세션을 여러 개 열었을 때의 규칙이다. 세션 하나가 묶음 하나(따로 검증하고 문서로 남길 수 있는 가장 작은 단위)를 끝내고, 컨텍스트 예산이 허락하면 다음 묶음으로 간다. 조정 세션 하나가 공유 브랜치·문서·트래커를 맡고, 파일마다 쓰는 세션은 하나다. 트래커 변경은 묶음 끝에 한 번 모아 승인받고, 실제로 한 항목만 체크한다. OOPforge가 세션이나 워크트리를 만들지는 않는다. `gates.md` Startup과 `continuity.md`의 "결정 하나로 줄인다" 규칙에는 맡긴 순서가 있을 때 이 파일을 읽으라는 예외를 달았다.
- **`playbooks/extract-to-shared-core.md` (실험적)** — 여러 앱에 복사된 백엔드 로직을 결과를 바꾸지 않고 공통 라이브러리 하나로 옮기는 플레이북이다. 앱 하나를 끝까지 한 뒤 다음 앱으로 간다. 원본 코드를 고치지 않고 돌려 기대값을 만들고, 옛 코드를 legacy로 둔 채 설정으로 고르고, 설정 조합마다 전체 테스트를 돌리고, 일부러 고쳐 테스트가 잡는지 확인한다. 결과가 바뀌는 수정은 따로 승인받아 낸다. Craft 실행 경로 표와 Refactor의 "Move first, merge later"가 이 파일을 가리킨다.
- **`docs/guides/harness-guardrails.md`** — 프롬프트에만 있는 규칙을 하네스 장치(훅, 권한 목록, 읽기 전용 에이전트 정의, 규칙을 담는 스킬 하나)로 강제하는 방법이다. 문서일 뿐이고 OOPforge가 이 설정을 배포하지는 않는다. 이름은 Claude Code 기준이다.
- **`docs/reference/methodology.ko.md`** — "길게, 여러 세션으로 맡길 때"와 "공통 코어로 옮기기" 절.

### Changed

- **Verification 게이트** — 통과로 적기 전에 테스트가 실제로 돌았는지 본다. 테스트 수가 0보다 크고, 기대한 이름이 나오고, 이전 결과 파일을 읽은 것이 아니어야 한다. 변경이 빌드 입력 밖(환경 변수, 실행 옵션)에 있으면 강제로 다시 돌린다. 관찰로 확인하지 못한 원인은 사실이 아니라 추정으로 보고한다.
- **명령 예산** — `gates.md`는 네 명령에 복사된다. Branch 단계, Verification 두 줄, 맡긴 순서 예외로 740바이트가 늘었고, craft에는 실행 경로 한 줄, refactor에는 포인터 두 줄, crucible에는 계획 승인 지점의 두 줄이 더 들어갔다. 예산을 새 크기 바로 위 100단위로 올렸다: craft 19500→20400, refactor 18000→18800, test 11500→12100, crucible 9500→10100. 0개가 돌았는데 통과로 적히는 일과 기본 브랜치에 바로 쌓이는 커밋을 막는 값이다.
- **Jira 쓰기** — 한글은 그대로 보내고 `\uXXXX` 이스케이프를 손으로 쓰지 않는다. 저장 직후와 보고 전에 다시 읽어, 프로젝트 자동화가 본문을 바꿨으면 다시 쓴다.
- **`docs/project/positioning.md`** — 멀티 에이전트 오케스트레이션·워크트리 관리·세션 스케줄링을 하지 않는다는 항목에, OOPforge는 에이전트·세션·워크트리를 만들지 않고 `long-run.md`는 사용자가 직접 길게 또는 여러 세션으로 돌릴 때의 행동만 정한다고 덧붙였다.

## Older releases

1.15.2 and older: [`docs/releases/` at v2.3.1](https://github.com/LooSung/domainforge/tree/v2.3.1/docs/releases).
