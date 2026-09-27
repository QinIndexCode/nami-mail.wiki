# Nami Mail Wiki

[English](Home.md) | [简体中文](Home.zh-CN.md)

Nami Mail 是一个本地优先的多账户 Windows 桌面邮件客户端，内置 AI 邮件助手。账户、凭据与全部邮件数据都保存在本机：应用直连 IMAP/SMTP 服务商，Agent 层在本地数据之上自动完成分拣、起草与检索。

**功能亮点**：多账户统一收件箱 · AI 邮件助手 · RAG 邮件检索 · MCP Server 与外部 MCP 工具 · 邮件翻译 · 隐私优先的本地存储。

**架构一句话**：Electron 主进程 + 渲染进程、本地 SQLite 存储、Node 服务运行时，三者之间有严格的信任边界——见 [架构与信任边界](ARCHITECTURE.zh-CN.md)（English: [ARCHITECTURE.en.md](ARCHITECTURE.en.md)）。

本 Wiki 由 [docs/](https://github.com/QinIndexCode/nami-mail/tree/main/docs) 目录维护，使用 `scripts/wiki-sync.mjs` 手动同步。

## 使用指南 / Guide

- [架构与信任边界](ARCHITECTURE.zh-CN.md) · [English](ARCHITECTURE.en.md)
- [设计规范（Design System）](DESIGN-SYSTEM.zh-CN.md) · [English](DESIGN-SYSTEM.en.md)
- [开发说明](DEVELOPMENT.zh-CN.md) · [English](DEVELOPMENT.en.md)
- [邮箱接入指南](EMAIL-PROVIDERS.zh-CN.md) · [English](EMAIL-PROVIDERS.en.md)
- [外部 Mail 接口](EXTERNAL-MAIL-INTERFACE.zh-CN.md) · [English](EXTERNAL-MAIL-INTERFACE.en.md)
- [Windows 安装与更新指南](INSTALLING.zh-CN.md) · [English](INSTALLING.en.md)
- [NamiMail 交互约定](INTERACTION.zh-CN.md) · [English](INTERACTION.en.md)
- [本机 Mail API 契约](LOCAL-API.zh-CN.md) · [English](LOCAL-API.en.md)
- [本地化说明](LOCALIZATION.zh-CN.md) · [English](LOCALIZATION.en.md)
- [隐私与本地数据说明](PRIVACY.zh-CN.md) · [English](PRIVACY.en.md)
- [大文件拆分计划](REFACTORING-PLAN.zh-CN.md) · [English](REFACTORING-PLAN.en.md)
- [Windows 发布指南](RELEASING.zh-CN.md) · [English](RELEASING.en.md)
- [路线图（Roadmap）](ROADMAP.zh-CN.md) · [English](ROADMAP.en.md)
- [邮件正文翻译](TRANSLATION.zh-CN.md) · [English](TRANSLATION.en.md)

## Agent / Agent

- [Agent 架构](agent-architecture.zh-CN.md) · [English](agent-architecture.en.md)
- [Agent 会话](agent-conversations.zh-CN.md) · [English](agent-conversations.en.md)
- [接入外部 MCP 服务器（NamiMail Agent）](agent-mcp-servers.zh-CN.md) · [English](agent-mcp-servers.en.md)
- [权限与确认](agent-permissions.zh-CN.md) · [English](agent-permissions.en.md)
- [模型提供商配置（NamiMail Agent）](agent-providers.zh-CN.md) · [English](agent-providers.en.md)
- [Agent 运行时](agent-runtime.zh-CN.md) · [English](agent-runtime.en.md)
- [Agent 安全](agent-security.zh-CN.md) · [English](agent-security.en.md)
- [Agent 工具](agent-tools.zh-CN.md) · [English](agent-tools.en.md)
- [邮件助理使用指南（NamiMail Agent）](agent-usage.zh-CN.md) · [English](agent-usage.en.md)

## 邮件检索 (RAG) / Mail search (RAG)

- [RAG 架构](rag-architecture.zh-CN.md) · [English](rag-architecture.en.md)
- [RAG 分块](rag-chunking.zh-CN.md) · [English](rag-chunking.en.md)
- [RAG 清洗](rag-cleaning.zh-CN.md) · [English](rag-cleaning.en.md)
- [RAG 一致性](rag-consistency.zh-CN.md) · [English](rag-consistency.en.md)
- [RAG 删除同步](rag-deletion-sync.zh-CN.md) · [English](rag-deletion-sync.en.md)
- [RAG 摄取](rag-ingestion.zh-CN.md) · [English](rag-ingestion.en.md)
- [RAG 检索](rag-retrieval.zh-CN.md) · [English](rag-retrieval.en.md)
- [RAG 故障排查](rag-troubleshooting.zh-CN.md) · [English](rag-troubleshooting.en.md)

## MCP Server / MCP Server

- [NamiMail MCP Server](mcp-README.zh-CN.md) · [English](mcp-README.en.md)
- [MCP 客户端配置](mcp-configuration.zh-CN.md) · [English](mcp-configuration.en.md)
- [MCP 协议示例](mcp-examples.zh-CN.md) · [English](mcp-examples.en.md)
- [MCP 安装状态与前提](mcp-installation.zh-CN.md) · [English](mcp-installation.en.md)
- [MCP 输出 Schema](mcp-output-schema.zh-CN.md) · [English](mcp-output-schema.en.md)
- [MCP Resources](mcp-resources.zh-CN.md) · [English](mcp-resources.en.md)
- [MCP 安全与权限](mcp-security.zh-CN.md) · [English](mcp-security.en.md)
- [MCP 工具](mcp-tools.zh-CN.md) · [English](mcp-tools.en.md)
- [MCP 状态与排错](mcp-troubleshooting.zh-CN.md) · [English](mcp-troubleshooting.en.md)

## CLI 命令行 / CLI

- [NamiMail CLI](cli-README.zh-CN.md) · [English](cli-README.en.md)
- [外部 Agent 接入状态与契约](cli-agent-integration.zh-CN.md) · [English](cli-agent-integration.en.md)
- [CLI 命令](cli-commands.zh-CN.md) · [English](cli-commands.en.md)
- [CLI 用法示例](cli-examples.zh-CN.md) · [English](cli-examples.en.md)
- [CLI 退出码](cli-exit-codes.zh-CN.md) · [English](cli-exit-codes.en.md)
- [CLI 安装状态与前提](cli-installation.zh-CN.md) · [English](cli-installation.en.md)
- [CLI 输出 Schema](cli-output-schema.zh-CN.md) · [English](cli-output-schema.en.md)
- [CLI 参数](cli-parameters.zh-CN.md) · [English](cli-parameters.en.md)
- [CLI 权限与安全](cli-permissions.zh-CN.md) · [English](cli-permissions.en.md)
- [CLI 状态与排错](cli-troubleshooting.zh-CN.md) · [English](cli-troubleshooting.en.md)

## 开发 / Development

- [NamiMail Agent 改进问题确认清单](development-agent-improvement.plan.zh-CN.md)
- [Nami Mail — Agent 自动回复 + 长期记忆 实施计划与进度](development-auto-reply-plan-progress.archive.zh-CN.md)
- [NamiMail Agent 实施计划](development-implementation-plan.zh-CN.md) · [English](development-implementation-plan.en.md)
- [macOS 目标评估报告](development-macos-target-assessment.zh-CN.md) · [English](development-macos-target-assessment.en.md)
- [Agent/RAG 迁移计划](development-migration-plan.zh-CN.md) · [English](development-migration-plan.en.md)
- [RAG 词法索引持久化（B-1.1）实施计划与进度](development-rag-index-plan-progress.archive.zh-CN.md)
- [Agent/RAG 发布检查清单](development-release-checklist.zh-CN.md) · [English](development-release-checklist.en.md)
- [Agent/RAG 测试计划](development-testing-plan.zh-CN.md) · [English](development-testing-plan.en.md)

## 版本发布 / Releases

- [Release Notes](releases-README.zh-CN.md) · [English](releases-README.en.md)
- [Nami Mail 0.1.0](releases-v0.1.0.zh-CN.md) · [English](releases-v0.1.0.en.md)
- [Nami Mail 0.1.1 Release Notes Candidate](releases-v0.1.1-candidate.zh-CN.md) · [English](releases-v0.1.1-candidate.en.md)
- [Nami Mail 0.1.1](releases-v0.1.1.zh-CN.md) · [English](releases-v0.1.1.en.md)
- [Nami Mail 0.1.2](releases-v0.1.2.zh-CN.md) · [English](releases-v0.1.2.en.md)
- [Nami Mail 0.2.0（未公开发布的源码标签）](releases-v0.2.0.zh-CN.md) · [English](releases-v0.2.0.en.md)
- [Nami Mail 0.2.1（未公开发布的源码标签）](releases-v0.2.1.zh-CN.md) · [English](releases-v0.2.1.en.md)
- [Nami Mail 0.2.2（未公开发布的源码标签）](releases-v0.2.2.zh-CN.md) · [English](releases-v0.2.2.en.md)
- [Nami Mail 0.2.3](releases-v0.2.3.zh-CN.md) · [English](releases-v0.2.3.en.md)
- [Nami Mail 0.3.0](releases-v0.3.0.zh-CN.md) · [English](releases-v0.3.0.en.md)
- [Nami Mail 0.4.0](releases-v0.4.0.zh-CN.md) · [English](releases-v0.4.0.en.md)
- [Nami Mail 0.4.1](releases-v0.4.1.zh-CN.md) · [English](releases-v0.4.1.en.md)
- [Nami Mail 0.4.2](releases-v0.4.2.zh-CN.md) · [English](releases-v0.4.2.en.md)
