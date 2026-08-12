# OpenSpec Instructions

本目录采用 OpenSpec 规格驱动开发流程。AI Agent 在本仓库工作时必须遵守：

## Workflow
1. **Explore**: 与用户澄清需求、技术选型、边界约束，输出需求摘要
2. **Propose**: 新功能/变更先在 `openspec/changes/YYYY-MM-DD-<change-id>/` 创建提案
   - `proposal.md`: 变更动机与方案
   - `tasks.md`: 实施任务清单
   - `specs/`: 该变更影响的规格 delta
   - 命名示例：`2026-08-11-todo-module`（日期 + 短横线 change-id）
   - 同一模块多轮提案按日期自然区分
3. **Implement**: 提案评审通过后按 tasks.md 逐项实现，遵循 `.qoder/rules/ai-coding-workflow.md`
4. **Archive**: 实现并验证完成后，将整个 `YYYY-MM-DD-<change-id>/` 目录移动到 `openspec/changes/archive/`（保持原名），并将最终规格合并进 `openspec/specs/`，同时在 `docs/reports/` 生成实施报告

## Commands
- `openspec list`: 查看进行中的变更（需 `npx @fission-ai/openspec` 或全局安装）
- `openspec validate <change-id>`: 校验提案结构

## Rules
- 没有对应提案，不修改业务代码（纯重构/文档除外）
- 规格冲突时以 `openspec/specs/` 已归档内容为准
