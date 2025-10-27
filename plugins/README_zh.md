# Claude Code 插件

该目录包含一些官方的 Claude Code 插件，这些插件通过自定义命令、代理和工作流来扩展功能。这些只是 Claude Code 插件系统强大功能的示例——社区市场中还有更多插件可供选择。

## 什么是 Claude Code 插件？

Claude Code 插件是用于增强 Claude Code 功能的扩展，可以添加自定义斜杠命令、专用代理、钩子和 MCP 服务器。插件可以在项目和团队之间共享，以提供一致的工具和工作流。

在[官方插件文档](https://docs.claude.com/en/docs/claude-code/plugins)中了解更多信息。

## 此目录中的插件

### [agent-sdk-dev](./agent-sdk-dev/)

**Claude Agent SDK 开发插件**

通过脚手架命令和验证代理简化 Claude Agent SDK 应用程序的开发。

- **命令**：`/new-sdk-app` - 用于新 Agent SDK 项目的交互式设置
- **代理**：`agent-sdk-verifier-py` 和 `agent-sdk-verifier-ts` - 根据最佳实践验证 SDK 应用程序
- **用例**：在 Python 或 TypeScript 中创建和验证 Claude Agent SDK 应用程序

### [commit-commands](./commit-commands/)

**Git 工作流自动化插件**

通过简化的命令来简化常见的 git 操作，例如提交、推送和创建拉取请求。

- **命令**：
  - `/commit` - 创建一个带有适当消息的 git commit
  - `/commit-push-pr` - 在一个命令中完成提交、推送和创建 PR
  - `/clean_gone` - 清理标记为 [gone] 的过时本地分支
- **用例**：通过减少上下文切换来加快 git 工作流

### [code-review](./code-review/)

**自动化拉取请求代码审查插件**

使用多个具有基于置信度评分的专用代理，为拉取请求提供自动化的代码审查，以过滤掉误报。

- **命令**：
  - `/code-review` - 自动化的 PR 审查工作流
- **用例**：在拉取请求上进行自动代码审查，并具有高置信度的问题检测（阈值 ≥80）

### [feature-dev](./feature-dev/)

**全面的功能开发工作流插件**

为功能开发提供了一个结构化的 7 阶段方法，并配有专门用于探索、架构和审查的代理。

- **命令**：`/feature-dev` - 引导式功能开发工作流
- **代理**：
  - `code-explorer` - 深入分析现有代码库的功能
  - `code-architect` - 设计功能架构和实现蓝图
  - `code-reviewer` - 审查代码中的错误、质量问题和项目约定
- **用例**：通过系统的代码库理解和质量保证来构建新功能

## 安装

这些插件已包含在 Claude Code 存储库中。要在您自己的项目中使用它们：

1. 全局安装 Claude Code：
```bash
npm install -g @anthropic-ai/claude-code
```

2. 导航到您的项目并运行 Claude Code：
```bash
claude
```

3. 使用 `/plugin` 命令从市场安装插件，或在项目的 `.claude/settings.json` 中进行配置。

有关详细的插件安装和配置，请参阅[官方文档](https://docs.claude.com/en/docs/claude-code/plugins)。

## 插件结构

每个插件都遵循标准的 Claude Code 插件结构：

```
plugin-name/
├── .claude-plugin/
│   └── plugin.json          # 插件元数据
├── commands/                 # 斜杠命令（可选）
├── agents/                   # 专用代理（可选）
└── README.md                # 插件文档
```

## 贡献

向此目录添加新插件时：

1. 遵循标准的插件结构
2. 包含一个全面的 README.md
3. 在 `.claude-plugin/plugin.json` 中添加插件元数据
4. 记录所有命令和代理
5. 提供使用示例

## 了解更多

- [Claude Code 文档](https://docs.claude.com/en/docs/claude-code/overview)
- [插件系统文档](https://docs.claude.com/en/docs/claude-code/plugins)
- [Agent SDK 文档](https://docs.claude.com/en/api/agent-sdk/overview)
