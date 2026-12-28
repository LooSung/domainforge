---
name: workflow-craft
description: DomainForge execution orchestrator that classifies an existing backend OOP task and runs it via the smallest appropriate path.
tags: [workflow, oop, ddd]
stability: stable
---

# Workflow — Craft

Contents: Purpose · Startup procedure · Execution-path selection · Production Gate opt-in · Size gate · Ambiguity resolution (before implementation) · Assumptions (before Contract) · OOP Contract · Craft checks

## Purpose

Run a backend OOP task via the smallest appropriate execution path. Add or
change code only when that path requires it; the application service
orchestrates and domain objects hold the behavior.

## Startup procedure

1. Run the **Startup** and, when a plan is named, **Plan input** gates in
   `skills/workflow/gates.md`.
2. Read `skills/principles/oop-discipline.md`.
3. Review the user request and the existing code.
4. Select one smallest execution path from the table below.
5. For an execution request, copy the checklist of the chosen skill, playbook, or workflow into your task list.
6. Write the **Assumptions** block, then the **OOP Contract** (both below), before implementing business logic. On the small path (**Size gate**), each is one line.
7. Run the `gates.md` **Change reach** gate, then implement and test along the chosen path. Keep changes surgical (`oop-discipline` #13).
8. Verify and report with the `gates.md` **Verification** and **Completion report** gates, plus the Craft checks below.

## Execution-path selection

| Request signal | Execution path |
|---|---|
| Design a single Aggregate, Value Object, or Domain Event | `skills/oop/domain-model.md` |
| Design a single use case, application service, or Repository port | `skills/oop/use-case-boundary.md` |
| Add behavior, a use case, or an API to an existing domain | `skills/playbooks/feature.md` |
| Fix a business-rule error, regression, or wrong state transition | `skills/playbooks/bug-fix.md` |
| God Service, moving responsibility, removing duplication, behavior-preserving cleanup | `skills/workflow/refactor.md` |
| Move logic duplicated across apps into a shared library without changing results | `skills/playbooks/extract-to-shared-core.md` |
| Multi-Aggregate save in one TX, unclear Transaction Boundary on the Contract | `skills/oop/transaction-boundary.md` |
| Use case must both write state and publish an event or notify another system | `skills/oop/outbox.md` |
| Anemic domain, fat controller, smart repository, god Aggregate, flat package | matching file under `skills/antipatterns/` |
| Read/write model split, lifting complex queries off the domain, applying CQRS | `skills/oop/cqrs.md` |
| New domain or large feature | every stage from `skills/workflow/discovery.md` to Test, with its human approvals |
| User explicitly asks to deploy or asks about deployment, production, or operational readiness | the normal task path, plus the **Production Gate** below |
| Not a backend OOP change (environment, tooling, docs, ops, investigation) | say so in one line; skip Assumptions and OOP Contract; keep Verification and Scope drift |
| Advisory request that wants a recommendation only | recommend the smallest path and do not implement |
| Execution request but a decision is missing ("make a calculator") | fill the decision via **Ambiguity resolution** below, then select a path |

## Production Gate opt-in

Only that explicit request activates `skills/workflow/production-readiness.md`.
A normal feature or API request, generic "ready" language, release notes,
deploy-risk fields in a plan, validation, security, or observability alone do
not. When active, complete it and report its blockers or accepted risks; it
never moves operational NFR concerns into the domain model.

## Size gate

Decide once, after selecting the path. A task is **small** when all hold:

- it changes at most two existing files and adds no Aggregate, use case, port, endpoint, migration, or transaction boundary;
- it adds no dependency and changes no public API, route, or schema;
- it is not a workflow stage, and the user did not ask for the full format.

On the small path only the paperwork shrinks. Project rules, tests, and Scope drift
still apply, and no continuity work doc is created.

- Assumptions: one line, or `none`.
- Contract: one line — `Contract: n/a — small change (<why>)`.
- Completion report: the three-line form in `gates.md`.

If the work grows past these limits, say so and switch to the standard path.

## Ambiguity resolution (before implementation)

When the intent is execution but a decisive input is empty (language, architecture, persistence, history/query = whether CQRS, supported operations/edge cases), resolve it once before code.

1. **Language and architecture must pass the `skills/lang/backend-stack.md` scope gate.** If unspecified, steer to a stack it lists; for an unsupported stack state that DomainForge does not apply (plain build only if insisted).
2. For items you can set safely, **state the default** and proceed (e.g., in-memory, layered, four arithmetic operations).
3. Ask only the 1–2 questions that actually change the result (architecture/scope) (e.g., "Do you need history/queries? -> add CQRS").
4. You may offer the `examples/` calculator family (layered/hexagonal/+CQRS) as a reference menu.
5. On resume, the Resume block's `Continue this, or a new request instead?` is that question. Do not invent a default that drops unfinished previous work.

## Assumptions (before Contract)

For any standard-size task that requires implementation, fill this once
(`oop-discipline` #10). Keep it short. If nothing is uncertain, write `none` with a reason.

```markdown
## Assumptions

Assumptions:
Alternatives considered:
Why this path:
```

If interpretations diverge and the choice changes architecture or scope, list the
options in one sentence and ask — do not silently pick one.

## OOP Contract

Under the same condition, fill this once before writing code. For items that do
not apply, write `none` and leave a reason.

```markdown
## OOP Contract

Use Case:
Aggregate Root:
Domain Invariants:
State Transition:
Required Ports:
Transaction Boundary:
```

## Craft checks

In addition to the `gates.md` Verification gate:

- Spot-check relevant `skills/antipatterns/` symptoms on the diff (anemic domain, fat controller, smart repository, god Aggregate, flat package).
- For each structure you added (Aggregate, port, layer, new type), name the invariant it protects and the user's word for it, or put it back on the ladder (`oop-discipline` #7).
- Confirm anything a person was asked to approve was written in their words, not Contract jargon (`oop-discipline` #14).
- Check comments on the diff against `oop-discipline` #12.
- If the use case writes domain state, confirm Transaction Boundary names one Aggregate (`skills/oop/transaction-boundary.md`).
- If broader review is needed, run the per-layer checks in
  `{pack}/docs/reference/reviewer-checklist.md` (`{pack}` is the plugin root in a
  plugin install, else `$DOMAINFORGE_HOME`, else `~/.domainforge`; when none exists,
  the parent of the real `skills/` folder).
