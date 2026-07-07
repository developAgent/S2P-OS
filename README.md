# 🚀 S2P-OS (Spec-to-Production Operating System)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-hierarchy)](http://makeapullrequest.com)
[![Built for Claude/Cursor](https://img.shields.io/badge/Built%20for-Claude%20%7C%20Cursor-blueviolet)](https://anthropic.com)

**S2P-OS** 是一套面向独立开发者与 AI 协同团队的**生产级软件工程落地协议**。

### 😭 你是否也饱受“AI 偷懒综合征”的折磨？
* 满心欢喜让 AI 帮你写功能，结果吐出来的全是 `// TODO: 此处省略`。
* 核心业务逻辑全靠硬编码，一跑全是 Mock 数据，根本无法直连数据库。
* 缺乏边界处理与防御性编程，只能跑通 Happy Path，一上生产环境就崩溃。

**S2P-OS 的核心宗旨是：通过无情的“工程契约死锁”，彻底将 AI 从“只会写 Demo 的二把刀”逼成“严谨交付的资深全栈工程师”。**

---

## 💡 核心工程哲学

S2P-OS 拒绝“一句话需求直接变代码”的作坊式开发，而是将软件生命周期拆解为 **4 大高壁垒 Skill 节点**：

1. **需求逆向拷问 (Idea ➡️ PRD)：** 拒绝盲目脑补。利用大厂最佳实践选项，反向逼迫人类/AI 补齐业务漏洞与极值。
2. **纵向切片拆解 (PRD ➡️ WBS)：** 拒绝一口吃胖。将系统解耦，肢解为颗粒度在 1-2 小时内的原子级 Task 矩阵。
3. **技术契约冷冻 (Task ➡️ Spec + TDD)：** 先契约，后代码。编写业务前，强行冻结强类型接口与自动化测试用例。
4. **DoD 红线轰炸 (Spec ➡️ Production Code)：** 终局守门人。以严苛的生产环境交付红线（DoD），逼出零 `// TODO` 的高健壮度代码。

---

## 📂 仓库目录结构

```text
s2p-os/
├── s2p-skills.xml                # Claude Projects 专属常驻技能配置文件（XML强约束版）
├── .cursorrules                  # Cursor 生产红线自动加载规则
├── .clauderc                     # Claude Code 终端命令行工具全局规则
│
├── protocols/                    # 📂 模块化 Prompt 协议库
│   ├── 01_idea_to_prd.md         # P1: 需求孵化与逆向拷问协议
│   ├── 02_prd_to_wbs.md          # P2: 系统规划与 WBS 拆解协议
│   ├── 03_task_to_spec.md        # P3: 技术契约与 TDD 单测生成协议
│   └── 04_spec_to_code.md        # P4: Code DoD 生产级编码执行协议
│
├── engine/                       # 📂 Python 自动化驱动管道（可选）
│   ├── config.yaml               # 引擎配置文件
│   └── s2p_engine.py             # CLI 自动化运行驱动脚本
│
└── workspace/                    # 📂 规范化项目开发沙盒
    └── example-project/          # 项目空间示例
        ├── 01_prd.md             # 被冷冻的结构化 PRD
        ├── 02_wbs.md             # 系统拓扑与 WBS 看板
        └── tasks/                # 纵向切片原子任务隔离区
            └── TS-1.1_sample/    # 独立任务沙盒：Spec -> Test -> Code 闭环
