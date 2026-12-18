# Agent Skills

这里收录可以单独安装的编程助手技能。

## 安装

使用 [Skills CLI](https://github.com/vercel-labs/skills) 按提示选择技能和编程助手（Codex、Claude Code、Cursor 等）。

```sh
npx skills add aiChenK/agent-skills
```

或直接指定 `graphify-code`。

```sh
npx skills add aiChenK/agent-skills --skill graphify-code
```

手动安装时，将 `skills/<名称>/` 整个目录复制到编程助手的技能目录。

## 技能列表

### [graphify-code](skills/graphify-code/SKILL.md)

用 [Graphify CLI](https://github.com/Graphify-Labs/graphify) 追踪跨文件调用链、梳理复杂模块依赖，或评估改动会影响哪些文件和入口。技能在查询前同步代码图谱，再回到当前源码核实关键结论。

#### 前置依赖

需要单独安装 Graphify CLI。它的 Python 包名是 [`graphifyy`](https://pypi.org/project/graphifyy/)，提供的命令是 `graphify`。使用 [uv](https://docs.astral.sh/uv/) 时，运行以下命令安装并验证。

```sh
uv tool install graphifyy
graphify --version
```

确保编程助手能在 `PATH` 中找到 `graphify`。无需执行 `graphify install` 注册官方技能。缺少命令或依赖时，技能会提示错误并停止，不会自动安装或升级。

#### 使用示例

可直接提问，编程助手会根据任务判断是否调用该技能。简单的符号查找、局部代码阅读和单文件修改通常无需调用。

```text
从订单提交入口追到库存扣减，列出关键调用点和源码位置。
```

如需显式调用，在问题前加上 `$graphify-code`（Codex）或 `/graphify-code`（Claude Code）。

#### 注意事项

**分析会写入目标项目的 `graphify-out/`。** 若不打算提交图谱，可在目标项目的 `.gitignore` 中加入 `graphify-out/`。

首次建图时运行 `graphify extract . --code-only`，已有纯代码图谱时运行 `graphify update .`。同一任务中工作区未变化时复用图谱。遇到混合图谱、扫描范围不明或同步失败时，改用源码检索。

`graphify update .` 只更新代码图谱。更新技能时按原安装方式获取最新的技能目录，升级 Graphify CLI 时使用安装它的包管理器。
