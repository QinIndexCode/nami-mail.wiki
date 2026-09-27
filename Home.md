# Nami Mail Wiki

[English](Home.md) | [简体中文](Home.zh-CN.md)

Nami Mail is a local-first, multi-account desktop email client for Windows with a built-in AI mail assistant. Accounts, credentials, and every message stay on the machine: the app talks to IMAP/SMTP providers directly, and an Agent layer automates triage, drafting, and lookup on top of the local store.

**Highlights**: multi-account unified inbox · AI mail assistant · RAG mail search · MCP Server and external MCP tools · message translation · privacy-first local storage.

**Architecture in one line**: an Electron main process plus renderer, a local SQLite store, and a Node server runtime with strict trust boundaries between them — see [Architecture and Trust Boundaries](ARCHITECTURE.en.md) (简体中文: [ARCHITECTURE.zh-CN.md](ARCHITECTURE.zh-CN.md)).

This wiki is maintained in the [docs/](https://github.com/QinIndexCode/nami-mail/tree/main/docs) directory; sync it manually with `scripts/wiki-sync.mjs`.

## Guide / 使用指南

- [Architecture and Trust Boundaries](ARCHITECTURE.en.md) · [简体中文](ARCHITECTURE.zh-CN.md)
- [Design System](DESIGN-SYSTEM.en.md) · [简体中文](DESIGN-SYSTEM.zh-CN.md)
- [Development Guide](DEVELOPMENT.en.md) · [简体中文](DEVELOPMENT.zh-CN.md)
- [Email Provider Setup](EMAIL-PROVIDERS.en.md) · [简体中文](EMAIL-PROVIDERS.zh-CN.md)
- [External Mail Interface](EXTERNAL-MAIL-INTERFACE.en.md) · [简体中文](EXTERNAL-MAIL-INTERFACE.zh-CN.md)
- [Windows Installation and Updates](INSTALLING.en.md) · [简体中文](INSTALLING.zh-CN.md)
- [NamiMail Interaction Conventions](INTERACTION.en.md) · [简体中文](INTERACTION.zh-CN.md)
- [Local Mail API Contract](LOCAL-API.en.md) · [简体中文](LOCAL-API.zh-CN.md)
- [Localization Guide](LOCALIZATION.en.md) · [简体中文](LOCALIZATION.zh-CN.md)
- [Privacy and Local Data](PRIVACY.en.md) · [简体中文](PRIVACY.zh-CN.md)
- [Large-file refactoring plan](REFACTORING-PLAN.en.md) · [简体中文](REFACTORING-PLAN.zh-CN.md)
- [Windows Release Guide](RELEASING.en.md) · [简体中文](RELEASING.zh-CN.md)
- [Roadmap](ROADMAP.en.md) · [简体中文](ROADMAP.zh-CN.md)
- [Message Body Translation](TRANSLATION.en.md) · [简体中文](TRANSLATION.zh-CN.md)

## Agent / Agent

- [Agent Architecture](agent-architecture.en.md) · [简体中文](agent-architecture.zh-CN.md)
- [Agent Conversations](agent-conversations.en.md) · [简体中文](agent-conversations.zh-CN.md)
- [Connecting External MCP Servers (NamiMail Agent)](agent-mcp-servers.en.md) · [简体中文](agent-mcp-servers.zh-CN.md)
- [Permissions and Confirmations](agent-permissions.en.md) · [简体中文](agent-permissions.zh-CN.md)
- [Model Provider Configuration (NamiMail Agent)](agent-providers.en.md) · [简体中文](agent-providers.zh-CN.md)
- [Agent Runtime](agent-runtime.en.md) · [简体中文](agent-runtime.zh-CN.md)
- [Agent Security](agent-security.en.md) · [简体中文](agent-security.zh-CN.md)
- [Agent Tools](agent-tools.en.md) · [简体中文](agent-tools.zh-CN.md)
- [Mail Assistant Usage Guide (NamiMail Agent)](agent-usage.en.md) · [简体中文](agent-usage.zh-CN.md)

## Mail search (RAG) / 邮件检索 (RAG)

- [RAG Architecture](rag-architecture.en.md) · [简体中文](rag-architecture.zh-CN.md)
- [RAG Chunking](rag-chunking.en.md) · [简体中文](rag-chunking.zh-CN.md)
- [RAG Cleaning](rag-cleaning.en.md) · [简体中文](rag-cleaning.zh-CN.md)
- [RAG Consistency](rag-consistency.en.md) · [简体中文](rag-consistency.zh-CN.md)
- [RAG Deletion Sync](rag-deletion-sync.en.md) · [简体中文](rag-deletion-sync.zh-CN.md)
- [RAG Ingestion](rag-ingestion.en.md) · [简体中文](rag-ingestion.zh-CN.md)
- [RAG Retrieval](rag-retrieval.en.md) · [简体中文](rag-retrieval.zh-CN.md)
- [RAG Troubleshooting](rag-troubleshooting.en.md) · [简体中文](rag-troubleshooting.zh-CN.md)

## MCP Server / MCP Server

- [NamiMail MCP Server](mcp-README.en.md) · [简体中文](mcp-README.zh-CN.md)
- [MCP Client Configuration](mcp-configuration.en.md) · [简体中文](mcp-configuration.zh-CN.md)
- [MCP Protocol Examples](mcp-examples.en.md) · [简体中文](mcp-examples.zh-CN.md)
- [MCP Installation Status and Prerequisites](mcp-installation.en.md) · [简体中文](mcp-installation.zh-CN.md)
- [MCP Output Schema](mcp-output-schema.en.md) · [简体中文](mcp-output-schema.zh-CN.md)
- [MCP Resources](mcp-resources.en.md) · [简体中文](mcp-resources.zh-CN.md)
- [MCP Security And Permissions](mcp-security.en.md) · [简体中文](mcp-security.zh-CN.md)
- [MCP Tools](mcp-tools.en.md) · [简体中文](mcp-tools.zh-CN.md)
- [MCP Status and Troubleshooting](mcp-troubleshooting.en.md) · [简体中文](mcp-troubleshooting.zh-CN.md)

## CLI / CLI 命令行

- [NamiMail CLI](cli-README.en.md) · [简体中文](cli-README.zh-CN.md)
- [External Agent Integration Status and Contract](cli-agent-integration.en.md) · [简体中文](cli-agent-integration.zh-CN.md)
- [CLI Commands](cli-commands.en.md) · [简体中文](cli-commands.zh-CN.md)
- [CLI Usage Examples](cli-examples.en.md) · [简体中文](cli-examples.zh-CN.md)
- [CLI Exit Codes](cli-exit-codes.en.md) · [简体中文](cli-exit-codes.zh-CN.md)
- [CLI Installation Status and Prerequisites](cli-installation.en.md) · [简体中文](cli-installation.zh-CN.md)
- [CLI Output Schema](cli-output-schema.en.md) · [简体中文](cli-output-schema.zh-CN.md)
- [CLI Parameters](cli-parameters.en.md) · [简体中文](cli-parameters.zh-CN.md)
- [CLI Permissions And Security](cli-permissions.en.md) · [简体中文](cli-permissions.zh-CN.md)
- [CLI Status and Troubleshooting](cli-troubleshooting.en.md) · [简体中文](cli-troubleshooting.zh-CN.md)

## Development / 开发

- [NamiMail Agent Implementation Plan](development-implementation-plan.en.md) · [简体中文](development-implementation-plan.zh-CN.md)
- [macOS Target Assessment](development-macos-target-assessment.en.md) · [简体中文](development-macos-target-assessment.zh-CN.md)
- [Agent/RAG Migration Plan](development-migration-plan.en.md) · [简体中文](development-migration-plan.zh-CN.md)
- [Agent/RAG Release Checklist](development-release-checklist.en.md) · [简体中文](development-release-checklist.zh-CN.md)
- [Agent/RAG Testing Plan](development-testing-plan.en.md) · [简体中文](development-testing-plan.zh-CN.md)

## Releases / 版本发布

- [Release Notes](releases-README.en.md) · [简体中文](releases-README.zh-CN.md)
- [Nami Mail 0.1.0](releases-v0.1.0.en.md) · [简体中文](releases-v0.1.0.zh-CN.md)
- [Nami Mail 0.1.1 Release Notes Candidate](releases-v0.1.1-candidate.en.md) · [简体中文](releases-v0.1.1-candidate.zh-CN.md)
- [Nami Mail 0.1.1](releases-v0.1.1.en.md) · [简体中文](releases-v0.1.1.zh-CN.md)
- [Nami Mail 0.1.2](releases-v0.1.2.en.md) · [简体中文](releases-v0.1.2.zh-CN.md)
- [Nami Mail 0.2.0 (unpublished source tag)](releases-v0.2.0.en.md) · [简体中文](releases-v0.2.0.zh-CN.md)
- [Nami Mail 0.2.1 (unpublished source tag)](releases-v0.2.1.en.md) · [简体中文](releases-v0.2.1.zh-CN.md)
- [Nami Mail 0.2.2 (unpublished source tag)](releases-v0.2.2.en.md) · [简体中文](releases-v0.2.2.zh-CN.md)
- [Nami Mail 0.2.3](releases-v0.2.3.en.md) · [简体中文](releases-v0.2.3.zh-CN.md)
- [Nami Mail 0.3.0](releases-v0.3.0.en.md) · [简体中文](releases-v0.3.0.zh-CN.md)
- [Nami Mail 0.4.0](releases-v0.4.0.en.md) · [简体中文](releases-v0.4.0.zh-CN.md)
- [Nami Mail 0.4.1](releases-v0.4.1.en.md) · [简体中文](releases-v0.4.1.zh-CN.md)
- [Nami Mail 0.4.2](releases-v0.4.2.en.md) · [简体中文](releases-v0.4.2.zh-CN.md)
