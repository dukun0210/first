---
name: test-driven-development
description: 用测试驱动开发节奏实现功能：先写失败测试，再写最小实现，最后重构。适用于所有业务逻辑代码的新增与修改。
---

# Test-Driven Development

## 何时使用
- 实现任何新的业务逻辑、接口、组件行为
- 修复 bug（先写能复现 bug 的失败测试）

## 循环（Red-Green-Refactor）
1. **Red**：写一个描述期望行为的失败测试
   - 后端：`backend/src/test/java/...`，运行 `mvnw.cmd test`
   - 前端：必要时引入 Vitest；至少保证 `npm run build` 通过
2. **Green**：写最少的代码让测试通过，不追求完美
3. **Refactor**：在测试保护下重构，每次重构后重跑测试

## 原则
- 一次只写一个失败测试，避免大爆炸式实现
- 测试命名描述行为：`helloReturnsMessage`，而非 `test1`
- 禁止为了通过测试而弱化断言
