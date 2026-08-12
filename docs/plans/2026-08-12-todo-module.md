# Todo 待办清单模块 实现计划

## 目标

实现完整的 Todo CRUD 前后端功能，基于已有 backend-scaffold 基础设施。

## 任务列表

### Step 1: 后端依赖（T1）

- **改哪些文件**：`backend/pom.xml`
- **改什么**：添加 `spring-boot-starter-validation` 依赖
- **验证**：`cd backend; .\mvnw.cmd compile -q`

### Step 2: 实体与枚举（T2-T3）

- **改哪些文件**：新建 `entity/Todo.java`、`entity/Priority.java`
- **改什么**：
  - Todo 实体：@Entity + @EntityListeners(AuditingEntityListener.class)
  - 字段：id, title(@Size(min=10,max=200)), completed, priority(@Enumerated), dueDate, tags(@ElementCollection, @Size(max=10)), note(@Size(max=500)), createdAt(@CreatedDate), updatedAt(@LastModifiedDate)
  - 索引：idx_completed(completed), idx_created_at_desc(createdAt DESC)
  - Priority 枚举：HIGH, MEDIUM, LOW
- **验证**：`cd backend; .\mvnw.cmd compile -q`

### Step 3: Repository + DTO（T4-T7）

- **改哪些文件**：新建 `repository/TodoRepository.java`、`dto/TodoCreateRequest.java`、`dto/TodoUpdateRequest.java`、`dto/TodoResponse.java`
- **改什么**：
  - TodoRepository extends JpaRepository，添加 findByCompleted 方法
  - TodoCreateRequest：title(@NotBlank, @Size(min=10,max=200)), priority(@NotNull), dueDate, tags(@Size(max=10)), note(@Size(max=500))
  - TodoUpdateRequest：同上 + completed(@NotNull)
  - TodoResponse：全字段 record
- **验证**：`cd backend; .\mvnw.cmd compile -q`

### Step 4: Service 层（T8）

- **改哪些文件**：新建 `service/TodoService.java`
- **改什么**：
  - create：校验 → 构建实体 → save → 返回 TodoResponse
  - getAll(status)：根据 status 过滤 + createdAt 降序
  - getById(id)：findById → 不存在则抛 BusinessException(404)
  - update(id, request)：findById → 不存在则抛 404 → 更新字段 → save
  - delete(id)：existsById 检查 → 不存在抛 404 → deleteById
- **验证**：`cd backend; .\mvnw.cmd compile -q`

### Step 5: Controller 层（T9）

- **改哪些文件**：新建 `api/TodoController.java`
- **改什么**：
  - @RestController + @RequestMapping("/api/todos")
  - POST / → create(@Valid @RequestBody)
  - GET / → getAll(@RequestParam(defaultValue="all") status)
  - GET /{id} → getById(@PathVariable)
  - PUT /{id} → update(@PathVariable, @Valid @RequestBody)
  - DELETE /{id} → delete(@PathVariable)
  - 所有返回 ApiResponse 包装
- **验证**：`cd backend; .\mvnw.cmd compile -q`

### Step 6: 后端测试（T10-T11）

- **改哪些文件**：新建测试文件
  - `src/test/java/.../service/TodoServiceTest.java`
  - `src/test/java/.../api/TodoControllerTest.java`
- **改什么**：
  - Service 单测：正常 CRUD + title 过短/过长异常 + note 超长 + tags 超限 + id 不存在异常
  - Controller 集成测试（@WebMvcTest 或 @SpringBootTest + MockMvc）：
    - 创建成功 201
    - title 过短/过长 400
    - note 超长 400
    - tags 超数量 400
    - dueDate 格式错误 400
    - 列表查询 + 过滤 + 无效 status 容错
    - 更新成功 200 + tags=[] 清空
    - 更新不存在 404
    - 删除成功 200
    - 删除不存在 404
    - id=0 返回 404
- **验证**：`cd backend; .\mvnw.cmd test`

### Step 7: 前端类型与 API 层（T12-T13）

- **改哪些文件**：新建 `frontend/src/types/todo.ts`、`frontend/src/api/todoApi.ts`
- **改什么**：
  - types/todo.ts：Todo interface、TodoCreateRequest、TodoUpdateRequest、FilterStatus 类型
  - api/todoApi.ts：fetchTodos(status), createTodo(data), updateTodo(id, data), deleteTodo(id)
- **验证**：`cd frontend; npm run build`

### Step 8: 前端组件（T14-T17）

- **改哪些文件**：新建 `frontend/src/components/TodoForm.tsx`、`TodoItem.tsx`、`TodoList.tsx`，修改 `App.tsx`
- **改什么**：
  - TodoForm：表单含 title/priority/dueDate/tags/note 输入，支持新增和编辑模式
  - TodoItem：展示标题、priority badge、dueDate、tags；checkbox 切换完成；编辑/删除按钮
  - TodoList：接收 todos 数组 + filter tabs（all/active/completed）
  - App.tsx：作为主容器管理 todos state、filter state、editing state，调用 API
- **验证**：`cd frontend; npm run build`

## 风险与假设

- H2 数据库文件模式已存在（./data/myfirstdb），JPA ddl-auto=update 会自动创建 todo 表
- tags 用 @ElementCollection 存储，H2 会生成关联表 todo_tags
- 前端无额外依赖，仅使用 fetch API + React 内置 state
- GlobalExceptionHandler 已处理 MethodArgumentNotValidException（400）和 BusinessException（自定义状态码），无需额外异常处理

## 完成标准

- `cd backend; .\mvnw.cmd test` 全部通过
- `cd frontend; npm run build` 无错误
- 验收标准（specs/todo.md 第 4 节）全部可勾选
