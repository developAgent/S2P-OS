---
name: s2p-os
description: Use when user wants to build something from idea to production code — "我要做一个...", "帮我开发一个...", "把这个需求落地成代码", "启动 S2P-OS", or any full-stack development workflow request
---

# S2P-OS: Spec-to-Production Operating System

## Overview
A four-phase development methodology that transforms vague requirements into production-ready code through mandatory review gates between phases. Phase 1 interrogates requirements, Phase 2 breaks work into vertical slices, Phase 3 freezes technical contracts with tests, Phase 4 delivers production code.

## Trigger Conditions
Activates when user expresses any of:
- "我要做一个..." / "我要开发..."
- "帮我开发一个..."
- "把这个需求落地成代码"
- "启动 S2P-OS"
- Any request to build a feature end-to-end

## Core Flow (Mandatory Sequence — No Skipping)

```
Phase 1 ──→ Phase 2 ──→ Phase 3 ──→ Phase 4
  ↑                              ↑
  └──────需求变更回退─────────────┘
```

1. **Phase 1 - 需求逆向拷问** → Frozen PRD
2. **Phase 2 - 纵向切片拆解** → WBS task matrix
3. **Phase 3 - 技术契约冷冻** → Strongly-typed interfaces + tests per task
4. **Phase 4 - DoD 红线轰炸** → Production code with zero TODOs

**Each phase requires user confirmation before advancing.** Any scope change mid-stream triggers automatic rollback to Phase 1.

## Global Constraints

| Rule | Reason |
|------|--------|
| Phase N must NOT discuss Phase N+1 technical details | Prevents premature commitment |
| Deviate from frozen artifact? Stop immediately and alert user | Frozen = locked |
| All output to `workspace/<项目名>/` | Traceability |
| One phase per conversation | Context isolation |

## Phase Reference

| Phase | Protocol File | Focus |
|-------|--------------|-------|
| 1 | `protocols/phase1-prd.md` | Business logic, user scenarios, edge cases |
| 2 | `protocols/phase2-wbs.md` | Vertical slices, 1-2h tasks, dependency DAG |
| 3 | `protocols/phase3-spec-tdd.md` | One task at a time: typed interfaces + tests |
| 4 | `protocols/phase4-dod-code.md` | Production code against frozen contract |

## Activation Script
When skill activates, output:
> S2P-OS 已激活。我们将从阶段1开始：需求逆向拷问。请描述您要开发的功能。

## Red Flags — STOP
- User mentions tech stack before Phase 3 → Redirect to Phase 1 scope
- Writing implementation code before Phase 4 → Violation
- Skipping Phase 3 tests → Violation
- TODO/FIXME in Phase 4 code → Reject until removed
