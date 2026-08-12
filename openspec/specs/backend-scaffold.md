# 后端框架规格

## 统一响应格式

### ApiResponse\<T\>

| 字段 | 类型 | 说明 |
|---|---|---|
| code | int | 状态码（200=成功，4xx/5xx=错误） |
| message | String | 描述信息 |
| data | T (nullable) | 响应数据，错误时为 null |

### 静态工厂方法

- `ApiResponse.success(T data)` → code=200, message="success"
- `ApiResponse.success()` → code=200, message="success", data=null
- `ApiResponse.error(int code, String message)` → data=null

## 异常体系

### BusinessException

| 字段 | 类型 | 说明 |
|---|---|---|
| code | int | 错误码 |
| message | String | 错误描述 |

### GlobalExceptionHandler 映射

| 异常类型 | HTTP 状态码 | 响应 code |
|---|---|---|
| `MethodArgumentNotValidException` | 400 | 400 |
| `BusinessException` | 异常中指定 | 异常中指定 |
| `Exception`（兜底） | 500 | 500 |

## 数据持久化配置

| 配置项 | 值 | 说明 |
|---|---|---|
| datasource.url | `jdbc:h2:file:./data/myfirstdb` | H2 文件模式 |
| jpa.hibernate.ddl-auto | `update` | 自动建表/更新 |
| jpa.show-sql | `false` | 生产不输出 SQL |
| h2.console.enabled | `true` | 开发阶段可访问控制台 |

## JPA Auditing

- 通过 `JpaConfig` 类启用 `@EnableJpaAuditing`
- 实体类使用 `@EntityListeners(AuditingEntityListener.class)` + `@CreatedDate` / `@LastModifiedDate`

## 包结构

```
com.example.myfirstproject
├── config/          ← 全局配置（JpaConfig 等）
├── common/
│   ├── dto/         ← 通用 DTO（ApiResponse 等）
│   └── exception/   ← 全局异常处理
├── api/             ← REST 控制器
└── MyFirstProjectApplication.java
```
