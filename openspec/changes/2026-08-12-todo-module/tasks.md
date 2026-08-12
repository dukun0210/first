# Tasks: todo-module

## Backend

- [x] T1: pom.xml 添加 spring-boot-starter-validation 依赖（已存在，无需变更）
- [x] T2: 创建 Todo 实体（entity/Todo.java），含 JPA Auditing + tags @ElementCollection + 索引定义
- [x] T3: 创建 Priority 枚举（entity/Priority.java: HIGH/MEDIUM/LOW）
- [x] T4: 创建 TodoRepository（repository/TodoRepository.java），含按 completed 过滤查询
- [x] T5: 创建 TodoCreateRequest DTO（dto/TodoCreateRequest.java），title @Size(min=10,max=200)，tags @Size(max=10)，note @Size(max=500)
- [x] T6: 创建 TodoUpdateRequest DTO（dto/TodoUpdateRequest.java），同上校验规则
- [x] T7: 创建 TodoResponse DTO（dto/TodoResponse.java），全字段映射
- [x] T8: 创建 TodoService（service/TodoService.java），CRUD + 过滤查询逻辑
- [x] T9: 创建 TodoController（api/TodoController.java），5 个端点 + @Valid 校验
- [x] T10: 单元测试 TodoService（校验异常路径：title 过短/过长、note 超长、tags 超限、id 不存在）
- [x] T11: 集成测试 TodoController（MockMvc 验证 CRUD + 400/404 响应 + 无效 status 容错 + dueDate 格式错误）

## Frontend

- [x] T12: 创建 Todo 类型定义（types/todo.ts）
- [x] T13: 创建 API 请求层（api/todoApi.ts），封装 fetch 调用
- [x] T14: 创建 TodoForm 组件（新增/编辑表单）
- [x] T15: 创建 TodoItem 组件（展示 + 勾选 + 编辑/删除操作）
- [x] T16: 创建 TodoList 组件（列表 + 过滤 tabs）
- [x] T17: 改造 App.tsx 为 TodoApp 主容器

## 验证

- [x] T18: 后端全量测试通过（mvnw test，40 个测试全部通过）
- [x] T19: 前端构建通过（npm run build）
