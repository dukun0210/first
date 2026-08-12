# 后端开发框架搭建

## Motivation

当前项目仅有 `HelloController` 示例代码，无分层架构、无数据持久化、无统一响应格式、无全局异常处理。在开发实际业务功能（如 Todo、用户认证）之前，需要先搭建好基础设施，避免后续每个模块重复造轮子。

## 变更概述

搭建后端四层分包架构，集成 Spring Data JPA + H2 数据持久化，建立统一响应格式和全局异常处理机制。前端不做改动。

## 技术方案

### 后端组件选型

| 组件 | 选型 | 说明 |
|---|---|---|
| 架构分层 | 四层分包 | config / common / api + 业务模块按需创建 |
| 统一响应 | `ApiResponse<T>` | 包装所有 API 返回值，含 code、message、data |
| 全局异常 | `@RestControllerAdvice` | 统一捕获异常，返回标准错误格式 |
| 数据持久化 | Spring Data JPA + H2 File Mode | `jdbc:h2:file:./data/myfirstdb` |
| 审计字段 | JPA Auditing | `@CreatedDate` / `@LastModifiedDate` 自动填充 |

### 包结构

```
com.example.myfirstproject
├── config/
│   └── JpaConfig.java              ← @EnableJpaAuditing
├── common/
│   ├── dto/
│   │   └── ApiResponse.java        ← 统一响应 {code, message, data}
│   └── exception/
│       ├── BusinessException.java   ← 业务异常基类（含 errorCode + message）
│       └── GlobalExceptionHandler.java  ← @RestControllerAdvice
├── api/
│   └── HelloController.java        ← 适配 ApiResponse 包装
└── MyFirstProjectApplication.java  ← 保持不变
```

> 业务模块（entity / repository / service / controller）在后续功能提案中按需创建。

### 统一响应格式

**成功响应**：
```json
{
  "code": 200,
  "message": "success",
  "data": { ... }
}
```

**错误响应**：
```json
{
  "code": 400,
  "message": "参数校验失败",
  "data": null
}
```

### 异常处理覆盖

| 异常类型 | HTTP 状态码 | 场景 |
|---|---|---|
| `MethodArgumentNotValidException` | 400 | 请求参数校验失败 |
| `BusinessException` | 自定义 | 业务逻辑异常 |
| `Exception` | 500 | 未预期的系统异常 |

## 影响范围

### 新增依赖
- `spring-boot-starter-data-jpa`
- `com.h2database:h2`（runtime scope）

### 修改文件
- `backend/pom.xml`：添加依赖
- `backend/src/main/resources/application.yml`：数据源 + JPA 配置
- `backend/src/main/java/.../api/HelloController.java`：适配 ApiResponse

### 新增文件
- `config/JpaConfig.java`
- `common/dto/ApiResponse.java`
- `common/exception/BusinessException.java`
- `common/exception/GlobalExceptionHandler.java`
- `common/dto/ApiResponseTest.java`（测试）
- `common/exception/GlobalExceptionHandlerTest.java`（测试）

### .gitignore 补充
- `backend/data/`（H2 文件模式数据目录）

## 不在范围内

- 具体业务模块（Todo、用户认证等）
- 前端任何改动
- Swagger / OpenAPI 文档
- Spring Security 认证授权
- 跨域配置（Vite proxy 已够用）
- 日志框架额外配置（Spring Boot 默认 Logback 已够用）
