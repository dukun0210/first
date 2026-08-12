---
name: opsx-archive
description: SDD 第四步：归档变更。将完成的提案从 openspec/changes/ 移至 archive/，更新规格文档，在 docs/reports/ 留报告。适用于实施完成并验证通过后。
---

# OPSX Archive（归档变更）

## 何时使用
- 实施完成且全部验证通过后（SDD 第四步）
- 调用 `/opsx-archive` 时
- 前置条件：`/opsx-apply` 已完成，tasks.md 全部勾选

## 执行步骤

1. **确认验证通过**：
   - 后端测试：`mvnw.cmd test` 全部通过
   - 前端构建：`npm run build` 通过
   - 联调验证：核心流程可正常运行

2. **归档提案**：
   - 将 `openspec/changes/YYYY-MM-DD-<change-id>/` 整个目录移动到 `openspec/changes/archive/`（保持原名）
   - 保留 proposal.md、tasks.md 和 specs/ 作为历史记录

3. **更新规格文档**（如适用）：
   - 将新增的 API、数据模型等规格合并到 `openspec/specs/` 目录
   - 格式：`openspec/specs/<domain>.md`

4. **生成报告**：
   - 在 `docs/reports/YYYY-MM-DD-<change-id>.md` 中记录：
     - 实际实现与原计划的偏差
     - 验证结果（测试/构建输出摘要）
     - 遗留问题与后续建议

## 报告模板

```markdown
# [change-id] 实施报告

## 概要
[一句话总结完成的工作]

## 实际实现
- [列出实际完成的功能]

## 与原计划偏差
- [如有偏差，说明原因]

## 验证结果
- 后端测试：[X] 个通过
- 前端构建：成功/失败
- 联调：[核心流程描述]

## 遗留问题
- [未解决的问题或优化建议]

## 相关文件
- 提案：`openspec/changes/archive/YYYY-MM-DD-<change-id>/`
- 计划：`docs/plans/YYYY-MM-DD-<change-id>.md`
```

## 完成标准
- 提案已归档到 archive 目录
- 报告已生成到 docs/reports/
- 规格文档已更新（如适用）
- SDD 流程完整闭环
