# JC Workspace (Gemini + Antigravity 双额度接力仓库)

本仓库用于通过 GitHub 打通 **Gemini** 与 **Antigravity** 的双额度协作工作流。

## 协作分工建议

- **Gemini 端（通过 GitHub Custom MCP）**：长上下文全仓阅读、需求拆解、架构评审、方案撰写、代码审查、提交 Issue 或草稿分支（建议统一使用 `gemini-draft` 等非主分支）。
- **Antigravity 端（本地 `d:\JC`）**：本地代码编写与重构、终端命令执行、测试与构建验证、合并与推送到 `main`。

## 切换接力习惯

1. 在 Antigravity 完成一阶段改动后：`git add .` → `git commit` → `git push`，再切到 Gemini 继续分析或接力。
2. 在 Gemini 通过 MCP 改动过远程分支后，回到 Antigravity 先执行 `git fetch` / `git pull` 拉取最新变更。

## 连通性测试标记

- Workspace: `d:\JC`
- Relay Status: `READY_FOR_GITHUB_SYNC`
