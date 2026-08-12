# Todo 待办清单模块

## Motivation

项目后端框架已搭建完毕（JPA + H2 + ApiResponse + GlobalExceptionHandler），需要一个实际业务模块来验证架构可用性。Todo 待办清单是最常见的 CRUD 场景，覆盖创建、查询（含过滤排序）、更新、删除全流程。

## 变更概述

实现单用户私有的 Todo 待办清单，包含后端 CRUD API（含校验与异常处理）和前端 React UI。

## 技术方案

### 后端

| 组件 | 选型 | 说明 |
|---|---|---|
| 持久化 | Spring Data JPA + H2 | 复用已有配置 |
| 校验 | Spring Validation（jakarta） | @NotBlank, @Size(min=10,max=200) |
| 异常处理 | BusinessException + GlobalExceptionHandler | 复用已有体系 |
| JSON 序列化 | Jackson（默认） | tags 用 List\<String\>，JPA 中用 @ElementCollection |

### API 设计

| 方法 | 路径 | 说明 |
|---|---|---|
| POST | `/api/todos` | 创建 Todo |
| GET | `/api/todos` | 列表查询（支持 status 过滤 + 排序） |
| GET | `/api/todos/{id}` | 获取单条 |
| PUT | `/api/todos/{id}` | 全量更新 |
| DELETE | `/api/todos/{id}` | 删除 |

**查询参数**：
- `status`: `all`（默认） | `active` | `completed`
- 排序：固定按 `createdAt` 降序（最新在前）

### 前端

| 组件 | 功能 |
|---|---|
| TodoApp | 主容器，管理状态与 API 调用 |
| TodoForm | 创建/编辑表单（title、priority、dueDate、tags、note） |
| TodoList | 列表渲染 + 过滤 tabs |
| TodoItem | 单条展示（勾选完成、编辑、删除） |

前端技术：React 18 + TypeScript，无额外依赖，使用 fetch API。

## 影响范围

- 新增依赖：`spring-boot-starter-validation`（后端）
- 新增文件：Todo 实体、Repository、Service、Controller、DTO、前端组件
- 修改文件：`pom.xml`（添加 validation starter）、`App.tsx`（替换为 Todo UI）

## 不在范围内

- 用户认证 / 多用户隔离
- 协作 / 分享功能
- 分页（当前数据量小）
- 拖拽排序
- 文件附件
- API 限流（单用户本地场景）
- 幂等控制（不做重复提交防护）
