# SnowStack

我的个人 AI 开发方法库，沉淀经过实践的开发规范、工作流程和使用技巧。

## 内容

| 目录 | 用途 | 当前内容 |
| --- | --- | --- |
| `rules/` | 按需要采用的常驻规则 | [代码风格](rules/coding.md) |
| `skills/` | 按任务调用的方法 | [snow-project](skills/snow-project/SKILL.md)、[snow-handoff](skills/snow-handoff/SKILL.md) |
| `playbooks/` | 供人阅读的实践与示例 | [交接示例](playbooks/handoff.md) |
| `evals/` | 判断 Skill 行为的案例 | [项目文档评估](evals/snow-project/cases.md)、[交接评估](evals/snow-handoff/cases.md) |

新增或修改 Skill 时，按 [仓库维护约定](AGENTS.md) 编写方法、验证行为并同步相关文档。`rules/` 中的规则需要明确采用，不因存放在此自动成为其他项目的要求。

## 使用

在 SnowStack 根目录打开会话，按相对路径读取 Skill 即可使用，无需安装。

开启项目时使用 `snow-project`，初始化后也可用它维护和精简长期文档、沉淀重复流程。

```text
请读取 skills/snow-project/SKILL.md，为 /实际项目绝对路径 初始化项目文档。
项目目标是……，首版范围是……。可以维护该项目的文档，先不开始实现。
先核实已有约定，复用现有内容，明确待决定事项和验收方式。
```

后续维护时，将请求改为“检查这次变化是否影响长期文档，仅修订必要内容”或“精简长期文档并识别值得沉淀的重复流程”。Skill 按任务读取，不会仅因存放在本仓库就自动监控其他项目。

工作状态需要交给新会话或协作者时使用 `snow-handoff`。

```text
请读取 skills/snow-handoff/SKILL.md，
按其中的方法为当前任务生成交接文本。先核实当前工作区，已有确切证据的内容给出链接。
```

交接文档保留结论、边界和下一步。有确切证据的内容引用具体位置，避免重复维护原文。
