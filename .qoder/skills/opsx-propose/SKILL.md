---
name: opsx-propose
description: SDD 第二步：创建规格提案。在 openspec/changes/ 目录创建变更提案（proposal.md + tasks.md），并在 docs/plans/ 生成实现计划。适用于需求探索完成后、开始编码前。
---

# OPSX Propose（规格提案）

## 何时使用
- 需求探索完成，准备创建正式提案时（SDD 第二步）
- 调用 `/opsx-propose` 时
- 前置条件：已完成 `/opsx-explore` 并确认需求

## 执行步骤

1. **生成 change-id**：使用简洁的英文短横线命名（如 `user-auth`、`chat-stream`、`todo-module`）
2. **创建提案目录**：在 `openspec/changes/YYYY-MM-DD-<change-id>/` 下创建（日期为当天）：
   - `proposal.md`：变更动机、技术方案、影响范围
   - `tasks.md`：实施任务清单（带复选框）
   - `specs/`：规格 delta 文件（归档时合并至 openspec/specs/）
3. **创建实现计划**：在 `docs/plans/YYYY-MM-DD-<change-id>.md` 中记录（日期与提案目录一致）：
   - 目标、任务步骤、验证命令、风险与假设、完成标准
4. **等待用户评审**：提案需用户确认后才能进入实施阶段

## proposal.md 模板

```markdown
# [变更标题]

## Motivation
[为什么需要这个变更，解决什么问题]

## 变更概述
[一句话描述变更内容]

## 技术方案
### 后端
[组件选型表格]

### API 设计
[端点列表]

### 前端
[页面/组件描述]

## 影响范围
- 新增依赖：[列出]
- 修改文件：[列出]
- 新增文件：[列出]

## 不在范围内
- [明确排除的内容]
```

## tasks.md 模板

```markdown
# Tasks: [change-id]

## Backend
- [ ] T1: [任务描述]
- [ ] T2: [任务描述]

## Frontend
- [ ] T3: [任务描述]

## 验证
- [ ] T4: [验证任务]
```

## 实现计划模板

```markdown
# [变更标题] 实现计划

## 目标
[一句话说明]

## 任务列表
### Step 1: [步骤名]
- **改哪些文件**：[文件列表]
- **改什么**：[具体变更]
- **验证**：[验证命令]

## 风险与假设
[外部依赖、可能的坑]

## 完成标准
[验证命令全部通过]
```

## 完成标准
- 提案文件已创建
- 实现计划已创建
- 用户已确认提案
- 可以进入下一步（/opsx-apply）
