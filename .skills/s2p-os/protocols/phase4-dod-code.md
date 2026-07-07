# 阶段4：DoD 红线轰炸 → 生产级代码

## Prerequisite
Frozen interface spec + test suite from Phase 3 exists for this task.

## Mission
Write business implementation code. Must satisfy ALL production delivery red lines (Definition of Done).

## Production Delivery Red Lines (ALL Must Pass)

| # | Rule | Check |
|---|------|-------|
| 1 | **Zero TODO / FIXME** — no `// TODO`, `// FIXME`, `// 待实现` placeholders. Any incomplete item needs explicit Issue # | |
| 2 | **Zero hardcoded mocks** — all external deps (DB, cache, queue) via real connections or config-driven replaceable impl. No fake data in business logic | |
| 3 | **Complete error handling** — try-catch catches specific exception types, never swallows errors. External calls have timeout, retry, degradation strategy | |
| 4 | **Defensive programming** — all external input whitelisted/validated. Preconditions (state, permissions) checked before critical operations. null/undefined protected explicitly | |
| 5 | **Structured logging** — every key branch logged with requestId/traceId. Error logs include full context (params, internal state, stack) | |
| 6 | **Config externalized** — all env-specific values (ports, secrets, connection strings, feature flags) from env vars / config center. No hardcoding | |
| 7 | **All tests green** — Phase 3 tests must all pass. If any fail, iterate on code until passing | |

## Output
- Code files written to: `workspace/<项目名>/tasks/<任务编号>/src/`
- Overview document: `workspace/<项目名>/tasks/<任务编号>/production_code.md`

## Completion Script
> "任务 TS-X.Y 已通过全部生产交付红线，可进入下一任务或部署。"
