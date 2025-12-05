# no-slop

[![en](https://img.shields.io/badge/lang-en-red.svg)](https://github.com/junduck/no-slop/blob/main/README.md)
[![zh-cn](https://img.shields.io/badge/lang-zh--cn-red.svg)](https://github.com/junduck/no-slop/blob/main/README.zh-cn.md)

一个旨在减少 AI 编程代理马虎行为并提高项目代码质量的编码标准。

## 概述

本仓库提供了 `agent.md` - 一套专门为帮助 AI 编程代理生成更清洁、更可维护、更专业的代码而设计的全面编码标准和指南。这些规则强调简单性、清晰性和最佳实践，同时避免导致"马虎"代码的常见陷阱。

## 文件

- `agent.md` - 编码标准的英文版本
- `agent.zh-cn.md` - 编码标准的中文（简体）翻译
- `README.md` - 本文件（英文）
- `README.zh-cn.md` - 本文件的中文翻译

## 核心原则

这些指南建立在以下核心原则之上：

1. **YAGNI** (You Ain't Gonna Need It) - 避免实现当前不需要的功能
2. **KISS** (Keep It Simple, Stupid) - 优先选择简单、直接的解决方案
3. **明确所有权** - 始终定义谁拥有逻辑、资源和信息
4. **清洁数据流** - 明确映射数据提供者、消费者和潜在泄露

## 如何应用这些标准

### Cursor

1. 在项目根目录中创建名为 `.cursor/rules` 的文件夹。
2. 将 `agent.md` 复制到该文件夹中。
3. 或者，创建 `AGENTS.md` 并将 `agent.md` 内容复制到该文件中。

### GitHub Copilot

1. 在项目中创建 `.github/copilot-instructions.md` 文件。
2. 将 `agent.zh-cn.md` 的内容复制到该文件中。

### Claude Code

1. 在项目根目录中创建 `CLAUDE.md`。
2. 将 `agent.zh-cn.md` 的内容复制到该文件中。

### 其他工具

1. 遵循提供商的手册。
2. 或者直接要求AI助手遵循 `agent.zh-cn.md`。

## 许可证

本项目致力于减少各地的代码马虎行为。欢迎在你的项目中使用这些标准，并与你的 AI 编程助手分享。

## 支持

如有问题或改进建议：

- 提交 issue 进行讨论
- 提交 pull request 更新标准
- 分享你在不同 AI 工具中应用这些标准的经验
