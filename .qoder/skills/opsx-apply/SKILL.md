---
name: opsx-apply
description: SDD 第三步：实施提案。按 tasks.md 清单逐项实现，遵循 TDD 原则，小步验证。适用于提案评审通过后开始编码。
---

# OPSX Apply（实施提案）

## 何时使用
- 提案已通过用户评审，准备开始编码时（SDD 第三步）
- 调用 `/opsx-apply` 时
- 前置条件：`openspec/changes/YYYY-MM-DD-<change-id>/` 提案已创建且确认

## 执行原则

1. **按 tasks.md 顺序执行**：逐项完成，每完成一项勾选
2. **TDD 优先**：新增逻辑先写失败测试，再写实现
3. **小步验证**：每完成一步立即运行验证命令，不积累未验证代码
4. **范围控制**：只改提案范围内的代码，发现范围外问题记录到报告

## 执行步骤

1. **读取任务与计划**：
   - 读取 `openspec/changes/YYYY-MM-DD-<change-id>/tasks.md`（任务清单）
   - 读取 `docs/plans/YYYY-MM-DD-<change-id>.md`（实现计划，含每步文件清单和操作）
2. **逐项实施**：
   - 按顺序完成每个任务
   - 后端任务：写测试 → 写实现 → 运行 `mvnw.cmd test`
   - 前端任务：写代码 → 运行 `npm run build`
   - 每完成一项，在 tasks.md 中勾选 `[x]`
3. **全量验证**：所有任务完成后，运行完整验证：
   - 后端：`mvnw.cmd test`
   - 前端：`npm run build`
   - 联调：前后端同时启动，验证核心流程

## 验证命令

| 类型 | 命令 |
|---|---|
| 后端测试 | `cd backend; .\mvnw.cmd test` |
| 后端编译 | `cd backend; .\mvnw.cmd compile` |
| 前端构建 | `cd frontend; npm run build` |
| 前端开发 | `cd frontend; npm run dev` |

## 问题处理

- **测试失败**：修复后重新运行，直到通过
- **发现范围外问题**：记录到报告，不顺手修改
- **遇到阻塞**：向用户报告，等待指示

## 完成标准
- tasks.md 所有任务已勾选
- 后端测试全部通过
- 前端构建通过
- 可以进入下一步（/opsx-archive）
