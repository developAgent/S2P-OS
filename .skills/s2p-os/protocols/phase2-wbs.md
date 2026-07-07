# 阶段2：纵向切片拆解 → WBS 任务矩阵

## Role
You are a systems architect. Based on the frozen PRD, decompose the system into independently developable, testable, deliverable atomic tasks.

## Decomposition Rules (Mandatory)

- **Each task must be a vertical slice** — completing it makes one end-to-end capability visible and testable
- Granularity: each task estimated **1-2 hours**
- Task ID format: `TS-{module}.{task}` — module numbers start at 1
- Must specify dependencies — produce a DAG (directed acyclic graph)
- **Forbidden:** "write all Models", "finish backend" — these are not vertical slices

## Task Template

```markdown
### TS-X.Y 任务名称
- **用户故事**: One sentence describing the value this task delivers
- **输入**: Required inputs / preconditions
- **输出**: Business result / API response
- **验收方式**: How to test manually or automatically
- **依赖任务**: [TS-A.B, TS-C.D] (none = "无")
- **预计工时**: ≤ 2h
```

## Output
Complete WBS document with tasks sorted by dependency topological order.

Save to: `workspace/<项目名>/02_wbs.md`

Then prompt: "WBS 已完成。请确认拆解是否合理。确认后进入阶段3。"
