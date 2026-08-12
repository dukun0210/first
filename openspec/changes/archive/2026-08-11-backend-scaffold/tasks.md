# Tasks: backend-scaffold

## Backend

- [x] T1: 添加 `spring-boot-starter-data-jpa` + `h2` 依赖到 `pom.xml`
- [x] T2: 配置 `application.yml`（H2 文件模式数据源 + JPA ddl-auto + 控制台）
- [x] T3: 创建 `config/JpaConfig.java`（`@EnableJpaAuditing`）
- [x] T4: 创建 `common/dto/ApiResponse.java`（统一响应：code + message + data）
- [x] T5: 创建 `common/exception/BusinessException.java`（业务异常基类）
- [x] T6: 创建 `common/exception/GlobalExceptionHandler.java`（处理校验异常、业务异常、系统异常）
- [x] T7: 修改 `HelloController.java` 适配 `ApiResponse` 包装
- [x] T8: `backend/data/` 加入 `.gitignore`

## 测试

- [x] T9: 编写 `ApiResponseTest.java`（ApiResponse 工具方法测试）
- [x] T10: 编写 `GlobalExceptionHandlerTest.java`（异常处理覆盖测试）
- [x] T11: 运行 `mvnw.cmd test` 全部通过（含原有 HelloControllerTest）

## 验证

- [x] T12: 运行 `mvnw.cmd spring-boot:run` 启动成功
- [x] T13: 验证 Hello API 返回 ApiResponse 格式
