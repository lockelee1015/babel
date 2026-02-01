## AGENTS.md

本文件用于指导自动化代码代理在本仓库中高效、可重复地完成开发/测试/提交。

## 仓库概览

- **构建系统**：`gulp`（见 `Makefile` 里的 `build`/`watch`）
- **多包管理**：`lerna`（见 `Makefile` 的 `bootstrap`/`publish`）
- **测试**：`mocha`（入口脚本 `scripts/test.sh`，读取 `test/mocha.opts`）
- **Lint**：`eslint`（目标路径为 `packages/*/src`）
- **Flow**：`flow check`（在 `make test-ci` 中执行）

## 快速开始（推荐）

  ```bash
  # 安装依赖、初始化各 packages、构建产物
  make bootstrap
  ```

## 常用命令

- **完整测试（含 lint）**

  ```bash
  make test
  ```

- **仅运行测试（不跑 lint）**

  ```bash
  make test-only
  ```

- **仅 lint**

  ```bash
  make lint
  ```

- **CI 近似流程（lint + bootstrap + flow + 覆盖率）**

  ```bash
  make test-ci
  ```

- **清理测试临时文件/覆盖率/部分产物**

  ```bash
  make clean
  ```

## 运行/筛选测试

`scripts/test.sh` 支持通过环境变量 `TEST_GREP` 透传给 mocha 的 `--grep`，用于筛选用例：

  ```bash
  # 仅运行匹配到关键字的测试
  TEST_GREP="some pattern" make test-only
  ```

如果你在排查某个 package 的测试，建议先用 `TEST_GREP` 缩小范围，再逐步放开。

## 构建与监听

  ```bash
  # 全量构建
  make build

  # 清理后监听构建
  make watch
  ```

> 注意：`make watch` 适合本地交互式开发。自动化代理在 CI/批处理环境中通常不应启动常驻监听任务。

## 目录与改动习惯

- **核心代码**：主要在 `packages/*/src`；构建输出通常在 `packages/*/lib`（依据 gulp 产物而定）。
- **脚本**：`scripts/` 下包含测试、覆盖率、文档生成等辅助脚本。
- **根目录 `lib/`**：包含部分工具/解析相关实现（如 `lib/parser.js`），修改前请先确认其是否为对外入口或被 packages 复用。

## 代理工作约定（建议遵循）

- **最小化改动面**：优先局部修复，避免无关格式化/重排。
- **先跑最小验证，再跑全量**：先用 `TEST_GREP` 或最相关命令验证，再视情况跑 `make test`/`make test-ci`。
- **提交粒度**：一个逻辑改动一个提交；提交信息要能从标题理解意图（例如 `docs: add AGENTS.md`、`fix: ...`）。
- **避免常驻进程**：不要在自动化环境中运行 `make watch`、`gulp watch` 等不会退出的命令。
