# 后端开发框架搭建 实现计划

## 目标

搭建后端四层分包架构 + JPA 数据持久化 + 统一响应/异常处理，为后续业务模块提供基础设施。

## 任务列表

### Step 1: 依赖与配置（T1-T2）
- **改哪些文件**：`backend/pom.xml`、`backend/src/main/resources/application.yml`
- **改什么**：
  - pom.xml 添加 `spring-boot-starter-data-jpa`、`h2`（runtime scope）
  - application.yml 添加 H2 文件模式数据源、JPA ddl-auto=update、H2 控制台
- **验证**：`cd backend; .\mvnw.cmd compile -q`

### Step 2: JPA 审计配置（T3）
- **改哪些文件**：新建 `config/JpaConfig.java`
- **改什么**：`@Configuration` + `@EnableJpaAuditing`
- **验证**：`cd backend; .\mvnw.cmd compile -q`

### Step 3: 统一响应与异常体系（T4-T6）
- **改哪些文件**：
  - 新建 `common/dto/ApiResponse.java`
  - 新建 `common/exception/BusinessException.java`
  - 新建 `common/exception/GlobalExceptionHandler.java`
- **改什么**：
  - ApiResponse：record 类 + success/error 静态工厂
  - BusinessException：RuntimeException 子类，含 code 字段
  - GlobalExceptionHandler：`@RestControllerAdvice`，处理 3 类异常
- **验证**：`cd backend; .\mvnw.cmd compile -q`

### Step 4: HelloController 适配（T7-T8）
- **改哪些文件**：`api/HelloController.java`、`backend/.gitignore`
- **改什么**：
  - HelloController 返回值改为 `ApiResponse<String>`
  - .gitignore 添加 `data/`
- **验证**：`cd backend; .\mvnw.cmd compile -q`

### Step 5: 测试（T9-T11）
- **改哪些文件**：
  - 新建 `common/dto/ApiResponseTest.java`
  - 新建 `common/exception/GlobalExceptionHandlerTest.java`
- **改什么**：
  - ApiResponseTest：验证 success/error 工厂方法
  - GlobalExceptionHandlerTest：验证 3 类异常返回正确状态码
- **验证**：`cd backend; .\mvnw.cmd test`

### Step 6: 启动验证（T12-T13）
- **做什么**：启动服务，验证 API 返回格式
- **验证**：
  - `cd backend; .\mvnw.cmd spring-boot:run`
  - 访问 `http://localhost:8080/api/hello` 确认返回 ApiResponse 格式

## 风险与假设

| 风险 | 应对 |
|---|---|
| H2 文件模式数据残留 | `data/` 加入 .gitignore，测试使用 `@AutoConfigureTestDatabase` |
| HelloController 适配后原有测试失败 | 同步更新 HelloControllerTest |
| JPA Auditing 与现有启动类冲突 | 独立 JpaConfig 类，不修改 Application 类 |

## 完成标准

- `mvnw.cmd test` 全部通过（含新增测试 + 原有测试）
- `mvnw.cmd spring-boot:run` 启动成功
- Hello API 返回 `{code, message, data}` 格式
- H2 控制台 `http://localhost:8080/h2-console` 可访问
