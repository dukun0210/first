# backend-scaffold 实施报告

## 概要

搭建后端四层分包架构，集成 Spring Data JPA + H2 数据持久化，建立统一响应格式（ApiResponse）和全局异常处理机制。前端未做改动。

## 实际实现

- 添加 `spring-boot-starter-data-jpa` + `h2` 依赖
- 配置 H2 文件模式数据源（`jdbc:h2:file:./data/myfirstdb`）+ JPA ddl-auto
- 创建 `JpaConfig`（`@EnableJpaAuditing`）
- 创建 `ApiResponse<T>` 统一响应（code + message + data）
- 创建 `BusinessException` 业务异常基类
- 创建 `GlobalExceptionHandler`（覆盖校验异常 400、业务异常、系统异常 500）
- 修改 `HelloController` 适配 ApiResponse 包装
- `data/` 加入 `.gitignore`

## 与原计划偏差

- `GlobalExceptionHandlerTest` 原计划使用 MockMvc + 内部 TestController 方式测试，但 `@WebMvcTest` 未正确注册内部 Controller，导致请求路由到 `ResourceHttpRequestHandler`。改为直接实例化 Handler 的单元测试方式，测试更简洁可靠。
- 启动验证使用 8081 端口（8080 被旧进程占用，无法终止）。

## 验证结果

- 后端测试：8 个通过（ApiResponseTest 3 + GlobalExceptionHandlerTest 3 + HelloControllerTest 1 + ApplicationTests 1）
- 前端构建：不涉及（本提案无前端改动）
- 联调：`GET /api/hello` 返回 `{"code":200,"message":"success","data":{"message":"Hello from my-first-project backend!","timestamp":"..."}}`

## 遗留问题

- `spring.jpa.open-in-view` 默认开启，控制台有 WARN 日志。后续可在 application.yml 中显式设置为 `false`
- 端口 8080 被旧 Java 进程占用（PID 25612），需手动终止后恢复默认端口启动
- 前端 `npm run build` 未执行验证（不涉及前端，但建议后续提案中补一次全量构建）

## 相关文件

- 提案：`openspec/changes/archive/2026-08-11-backend-scaffold/`
- 计划：`docs/plans/2026-08-11-backend-scaffold.md`
- 规格：`openspec/specs/backend-scaffold.md`
