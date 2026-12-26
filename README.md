# 复杂任务总指挥

在请求里明确说“这是个复杂任务”，或指定 `$complex-task-orchestrator`。给出目标和已知限制即可。协调者会补查行业做法、比较不同路径，并说明现有证据支持投入到哪一步。

- 只想比较时，可以说“先查专业团队怎样做，给我方案和理由，暂时不要制作”。
- 路线已定时，可以说“工具已定，只比较工具内的做法，在副本上执行”。
- 需要续作时，给出新条件或已有记录位置。可以查到的材料无需重复提交。

正式执行以明确授权为限。实际效果以对应输入和环境下的验证为准。

## 安装

首次安装可将仓库克隆到 Codex 个人技能目录。若已有同名技能，先备份并检查本地改动。

```bash
git clone https://github.com/wwa38502-web/complex-task-orchestrator.git ~/.codex/skills/complex-task-orchestrator
```

在新会话中可以用 `$complex-task-orchestrator` 指定这个技能。

## 维护

[入口](SKILL.md)按任务需要引用[探索与调研](references/exploration.md)、[执行与协作](references/orchestration-protocol.md)、[续作与变更](references/continuity.md)及[验收与复核](references/verification.md)。改动后可用[22 个测试场景](tests/scenarios.md)核对行为。
