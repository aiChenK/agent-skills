---
name: graphify-code
description: 需要追踪跨文件调用链、梳理复杂模块依赖或评估改动的跨文件影响时，使用 Graphify CLI 分析并用当前源码核实结论。简单的符号查找、局部代码阅读和单文件修改无需使用。
compatibility: 需要 Graphify CLI（可用 uv tool install graphifyy 安装），且 graphify 命令在 PATH 中可用。
---

# Graphify Code

直接运行 `graphify`，不加载官方技能，不预先检查安装状态。若找不到 `graphify` 命令，提示用户执行 `uv tool install graphifyy` 或检查 `PATH`，然后停止。其他依赖缺失时如实报错并停止。不得自动安装或升级。

## 查图前同步

在目标项目的建图目录执行。分析时仅允许写入该项目的 `graphify-out/`。每个运行 CLI 的 shell 先设置以下临时变量，避免刷新官方技能或写入外部日志。

```sh
export GRAPHIFY_OUT=graphify-out GRAPHIFY_NO_AUTO_REFRESH=1 GRAPHIFY_QUERY_LOG_DISABLE=1 PYTHONDONTWRITEBYTECODE=1
```

首次查图前执行一条命令。工作区未变时复用结果，改动代码、切换分支或修改忽略规则后，下次查图前重新同步。

- 首次建图，或已知是纯代码图但缺少模式标记时，执行 `graphify extract . --code-only`。
- 已有图且 `graphify-out/.graphify_build.json` 中 `code_only` 为 `true` 时，执行 `graphify update .`，由 CLI 判断增量。
- 遇到混合图、扫描范围不明或同步失败时，说明原因并改查源码，不强制重建或依赖旧图。

## 查询

以下命令均以 `graphify` 开头。重名用 `Class.method` 或 `FILE:NAME` 消歧，语法不符再查 `graphify --help`。

- 定义与文件结构用 `def NAME`、`outline FILE`。
- 调用关系用 `callers NAME --depth 2`、`callees NAME`、`chain FROM TO`。
- 依赖和影响用 `importers FILE_OR_MODULE`、`cycles`、`affected NAME`、`tests NAME`。
- 跨模块背景用 `query "关键词"`、`path FROM TO`、`explain NAME`。

用图谱定位，核对当前源码并引用文件和行号。冲突以源码为准，空结果用 `rg` 复核。
