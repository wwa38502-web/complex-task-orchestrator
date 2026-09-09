# Complex Task Orchestrator

一个面向 Codex 的通用复杂任务中枢 Skill。

它解决的问题很简单：面对多文件、多阶段、多工具或高风险任务时，AI 不应该从一句需求直接跳到最终执行。这个 Skill 会先判断任务复杂度，再由中枢明确目标、拆分工作包、协调执行、维护状态，并对最终结果进行独立验收。

## 适合哪些任务

- 多个文件或信息来源需要联合处理；
- 任务包含三个以上相互依赖的阶段；
- 需要调用多种工具或软件；
- 包含选题、设计、剪辑、文案等主观选择；
- 需要并行执行或交给多个智能体；
- 执行时间较长，可能跨会话或跨机器继续；
- 会产生外部、不可逆、高成本或高错误代价的操作；
- 最终结果需要测试、渲染、播放或独立复核。

简单、可逆、一步即可完成的任务会直接处理，不会被强制套上繁琐流程。

## 工作方式

```text
用户目标
   ↓
复杂度判断
   ↓
中枢：目标、边界、事实、假设、验收标准
   ↓
工作包：输入、输出、权限、依赖、检查方法
   ↓
执行层：研究、处理、实现、制作或转换
   ↓
独立验收：按原始目标检查结果
   ↓
中枢整合、修订并交付
```

## 主要能力

- 自动区分简单任务与复杂任务；
- 明确目标、最终用户、交付物和验收标准；
- 区分事实、假设、推断、未知和决策；
- 按可独立验收的结果拆分工作包；
- 判断哪些任务适合并行，哪些必须顺序执行；
- 为执行层设置明确的授权边界；
- 为长任务保存状态、决策和输出位置；
- 在主观、高成本或不可逆节点设置确认点；
- 使用独立视角检查最终结果；
- 保留原始输入，为修改结果生成新版本。

## 安装

将仓库克隆到个人 Codex skills 目录：

```bash
git clone https://github.com/wwa38502-web/complex-task-orchestrator.git ~/.codex/skills/complex-task-orchestrator
```

重新打开 Codex 任务后即可使用。

## 使用

显式调用：

```text
使用 $complex-task-orchestrator 处理这个任务。先由中枢拆解，再协调执行，最后独立验收。
```

也可以直接表达类似需求：

```text
这是一个复杂任务，先不要直接执行。先检查现状、拆分工作包并给出验收标准，然后继续完成。
```

Skill 默认允许隐式触发。当任务同时包含多个复杂度信号，或存在高风险操作时，Codex 可以自动采用中枢流程。

## 文件结构

```text
complex-task-orchestrator/
├── SKILL.md
├── agents/
│   └── openai.yaml
├── references/
│   └── orchestration-protocol.md
└── assets/
    ├── task-brief-template.md
    ├── work-package-template.md
    ├── status-template.md
    └── review-template.md
```

- `SKILL.md`：复杂度判断、中枢职责、执行规则和验收要求；
- `orchestration-protocol.md`：多工作包、交接、重试、状态维护和验收方法；
- `assets/`：任务书、工作包、状态和独立验收模板；
- `agents/openai.yaml`：Codex 界面信息与自动调用设置。

## 设计原则

这套 Skill 的重点不是让所有任务都变复杂，而是在任务本身已经复杂时，避免遗漏必要的前期判断和中间产物。中枢负责目标和边界，执行层负责具体工作，验收层负责从最终用户视角发现问题。

---

## English

Complex Task Orchestrator is a reusable Codex skill for planning, coordinating, executing, and independently reviewing complex multi-stage work.

It activates for tasks involving multiple sources, tools, deliverables, dependencies, subjective decisions, long-running execution, or consequential changes. Simple single-step tasks remain direct. For complex work, it establishes the objective and acceptance criteria, creates bounded work packages, coordinates workers or deterministic tools, maintains recoverable state, and reviews the final result against the original goal.

