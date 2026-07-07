# 🚀 S2P-OS (Spec-to-Production Operating System)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-hierarchy)](http://makeapullrequest.com)
[![Built for Claude/Cursor](https://img.shields.io/badge/Built%20for-Claude%20%7C%20Cursor-blueviolet)](https://anthropic.com)

**S2P-OS** 是一套面向独立开发者与 AI 协同团队的**生产级软件工程落地协议**。

### 😭 你是否也饱受"AI 偷懒综合征"的折磨？

- 满心欢喜让 AI 帮你写功能，结果吐出来的全是 `// TODO: 此处省略`
- 核心业务逻辑全靠硬编码，一跑全是 Mock 数据，根本无法直连数据库
- 缺乏边界处理与防御性编程，只能跑通 Happy Path，一上生产就崩溃

**S2P-OS 的核心宗旨：通过无情的"工程契约死锁"，彻底将 AI 从"只会写 Demo 的二把刀"逼成"严谨交付的资深全栈工程师"。**

---

## 📂 仓库结构

```
S2P-OS/
├── README.md                      # 本文件
│
├── .skills/s2p-os/                # 🎯 Skill 入口（AI 工具自动加载）
│   ├── skill.md                   # Skill 定义：触发条件、流程、全局约束
│   └── protocols/
│       ├── phase1-prd.md          # 阶段1：需求逆向拷问
│       ├── phase2-wbs.md          # 阶段2：纵向切片拆解
│       ├── phase3-spec-tdd.md     # 阶段3：技术契约冷冻 + TDD
│       └── phase4-dod-code.md     # 阶段4：DoD 红线轰炸
│
└── workspace/                     # 📂 规范化项目开发沙盒
    └── <项目名>/
        ├── 01_prd.md              # 被冷冻的结构化 PRD
        ├── 02_wbs.md              # WBS 任务矩阵
        └── tasks/
            └── TS-{模块}.{序号}/  # 原子任务隔离区
                ├── spec_and_tests.md
                ├── src/           # 生产代码
                └── production_code.md
```

---

## 🔥 四阶段核心流程

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│  阶段1       │───▶│  阶段2       │───▶│  阶段3       │───▶│  阶段4       │
│  需求逆向拷问  │    │  纵向切片拆解  │    │  技术契约冷冻  │    │  DoD红线轰炸  │
└─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘
      │                  │                  │                  │
   PRD 冻结           WBS 冻结         接口+测试冻结        生产代码交付
      │                  │                  │                  │
      ◀──────────────────┴────需求变更──────┴──────────────────◀
```

| 阶段 | 名称 | 输出 | 核心约束 |
|:---:|------|------|----------|
| 1 | 需求逆向拷问 | `01_prd.md` | 只聊业务逻辑，禁聊技术实现 |
| 2 | 纵向切片拆解 | `02_wbs.md` | 每任务 1-2h，形成依赖 DAG |
| 3 | 技术契约冷冻 | `spec_and_tests.md` | 先出接口+测试，不写实现 |
| 4 | DoD 红线轰炸 | `src/` + `production_code.md` | 零 TODO、零硬编码、全测试通过 |

**每阶段必须用户确认后才能进入下一阶段。中途需求变更自动回退到阶段1。**

---

## 🔧 如何让 AI 工具加载 Skill

### Cursor / Windsurf

在项目根目录 `.cursorrules` 中添加：

```yaml
skills:
  - .skills/s2p-os/skill.md
```

### Claude Projects (网页版)

将 `.skills/s2p-os/` 文件夹上传到 Project Knowledge，在 Instructions 中写：

```
When user starts a development task, load and strictly follow .skills/s2p-os/skill.md.
```

### Claude Code (CLI)

在项目根目录 `.clauderc` 中加入：

```
--load .skills/s2p-os/skill.md
```

---

## 🚀 启动方式

对 AI 工具说以下任一启动语：

- **启动 S2P-OS：我要做一个用户邀请码功能。**
- 帮我开发一个在线签到系统
- 把这个需求落地成代码：XXX

AI 会自动进入**阶段1：需求逆向拷问**，开始向你追问用户场景、数据边界、异常处理等问题。

---

## 💡 效果演示：用户邀请码功能

**用户**：我要做一个用户邀请码功能。

**AI（阶段1 逆向拷问）**：

> S2P-OS 已激活。我们将从阶段1开始：需求逆向拷问。请描述您要开发的功能。

**用户**：就是用户注册时需要填写邀请码，有的话给奖励。

**AI 开始拷问**：

- **场景**：谁在发放邀请码？管理员？普通用户？每人限发多少个？
- **数据边界**：邀请码格式是什么？（纯数字/字母/混合？几位？）有效期多久？是否区分大小写？
- **状态**：邀请码有哪些状态？（未使用/已使用/已过期/已撤销）可以逆操作吗？
- **奖励**：奖励什么？（积分/会员天数/现金）奖励何时发放？发放失败怎么办？
- **异常**：邀请码输错了怎么处理？一个人能用多个邀请码吗？同一邀请码能被多人用吗？
- **并发**：两个用户同时输入同一个邀请码，怎么仲裁？

**PRD 冻结后** → 进入阶段2拆解 WBS → 阶段3逐任务出接口+测试 → 阶段4交付生产代码。

---

## 📌 工程契约死锁原则

| 原则 | 说明 |
|------|------|
| **不冻结不下一步** | 每阶段产物必须用户确认才算冻结 |
| **不越阶段讨论** | 阶段1只聊业务，阶段3才聊技术选型 |
| **发现偏离立刻停止** | 代码与契约不符 → 打回重做 |
| **Todo = 拒绝交付** | 阶段4代码中如有 TODO，必须消除才能验收 |
| **测试不过不交付** | 阶段3的测试用例必须全部绿灯 |

---

## 📄 许可证

MIT License - 欢迎自由使用、修改和分发。
