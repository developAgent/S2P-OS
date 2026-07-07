# 阶段3：技术契约冷冻 → 强类型接口 + 测试用例

## Scope
Apply to **one task at a time** from the WBS. Only process the user-designated task.

## Execution Steps (Sequential — No Skipping)

### Step 1: Define Strongly-Typed Interface
- Use project's language/framework type system (TypeScript, Python+Typing, Java, etc.)
- Output complete method signatures with parameter/return types
- Annotate each field with validation rules (length, range, regex)
- List all possible exceptions and their business semantics

### Step 2: Generate Automated Test Suite
Write test cases ONLY — no implementation yet. Cover:

- **Happy path**: all parameters valid, normal call
- **Boundary tests**: extremes, empty lists, edge cases
- **Error tests**: invalid params, expired state, resource not found
- **Concurrency/idempotency tests**: duplicate requests, concurrent writes (if applicable)

Use project's test framework (Jest, Pytest, JUnit, etc.).

## Output Format
Interface definition + test suite merged into:

`workspace/<项目名>/tasks/<任务编号>/spec_and_tests.md`

## Freeze Requirement
User confirms interface design and test coverage are correct before Phase 4.

**NO business implementation code in this phase.**
