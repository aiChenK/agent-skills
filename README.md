# Agent Skills

**让编程助手梳理依赖、审查代码、验收修复，并将方案和结论整理成可追溯的文档。**

## 技能

| 技能 | 什么时候使用 |
| --- | --- |
| [codebase-review-report](skills/codebase-review-report/SKILL.md) | 想了解整个代码库或某个模块有哪些问题、应该先修哪些 |
| [codebase-review-followup](skills/codebase-review-followup/SKILL.md) | 已有报告或问题清单，需要排除误报、制定修复计划或验收修复结果 |
| [codebase-review-workflow](skills/codebase-review-workflow/SKILL.md) | 希望在同一会话中完成审查和复核，确认计划后再修复并独立验收 |
| [agent-docs](skills/agent-docs/SKILL.md) | 需要查找、保存、更新或归档方案草案、实施计划、交接记录和审查材料 |
| [graphify-code](skills/graphify-code/SKILL.md) | 需要追踪跨文件调用链、梳理模块依赖或评估改动影响 |

## 审查工作流

独立审查 → 逐项复核 → 制定计划 → 用户授权 → 实施修复 → 独立验收

**工作流默认在制定计划后停止。** 主会话只修改你明确授权修复的部分。
初审和每轮验收都由新的子代理执行。子代理需要独立的上下文，并能读取同一工作区的未提交改动。

审查结果默认在对话中交付。可选装 `agent-docs`，将报告和修复计划保存到项目根目录下的 `.agent-docs/` 或指定路径。满足[验收后归档条件](skills/agent-docs/references/code-review.md#验收后归档)时，`agent-docs` 会自动将相应文件移入归档目录。

## 安装

使用 [Skills CLI](https://github.com/vercel-labs/skills) 时，选择下列一条命令运行。

```sh
# 按提示选择技能和编程助手
npx skills add aiChenK/agent-skills

# 单独安装指定技能
npx skills add aiChenK/agent-skills --skill graphify-code

# 完整工作流需要同时安装三个审查技能
npx skills add aiChenK/agent-skills \
  --skill codebase-review-report \
  --skill codebase-review-followup \
  --skill codebase-review-workflow
```

手动安装时，将所需的 `skills/<名称>/` 整个目录复制到编程助手的技能目录。

仅 `graphify-code` 需要 [Graphify CLI](https://github.com/Graphify-Labs/graphify)。可用 `uv tool install graphifyy` 安装，用 `graphify --version` 验证。分析会写入目标项目的 `graphify-out/` 目录。

## 使用示例

以下示例使用 Codex 的 `$技能名` 写法。Claude Code 使用 `/技能名`。

### 从审查到验收

> `$codebase-review-workflow` 审查订单模块，重点检查重复提交和库存一致性。

假设复核后的计划列出 H1、M1 和 M2 三项问题。你可以在同一会话中指定修复范围。

> 只修复 H1 和 M2，暂缓 M1。修复后请独立验收原报告中的全部问题。

| 编号 | 验收状态 | 核对结果（模拟输出） | 可关闭 |
| --- | --- | --- | --- |
| H1 | 已修复 | 同一订单重复提交时，库存只扣减一次 | 是 |
| M1 | 未修复 | 本轮暂缓，取消订单后仍未释放预留库存 | 否 |
| M2 | 部分修复 | 正常下单只发送一次通知，超时重试仍会重复发送 | 否 |

### 单独调用

- `$codebase-review-report` 只审查订单模块，按优先级列出问题和代码依据。
- `$codebase-review-followup` 逐项复核上面的报告，说明排除误报的依据。
- `$agent-docs` 保存订单模块的审查报告和修复计划，保留问题编号，并在计划中注明报告版本。
- `$graphify-code` 从订单提交入口追踪到库存扣减，列出关键调用点和源码位置。
