# AGENTS.md — AIWorkSpace（AI Agent 工作入口 / Harness）

本文件是所有 AI 编码代理在本仓库工作的第一入口。阅读顺序：本文件 → openspec/project.md → .qoder/rules/ai-coding-workflow.md。

## 仓库组成

AIWorkSpace 采用**主仓库 + git submodule** 结构：

| 仓库 | 地址 | 路径 | 角色 |
|---|---|---|---|
| 主仓库（AIWorkSpace） | https://github.com/dukun0210/first.git | 根目录 | 规格、计划、报告、Agent 配置 |
| backend 子模块 | https://github.com/dukun0210/first-backend.git | `backend/` | Spring Boot 后端 |
| frontend 子模块 | https://github.com/dukun0210/first-frontend.git | `frontend/` | React 前端 |

首次克隆需带 `--recurse-submodules`；已克隆则执行 `git submodule update --init --recursive`。

## 项目结构
```
AIWorkSpace/（first.git）
├── AGENTS.md            # 本文件：Agent 工作入口
├── openspec/            # OpenSpec 规格驱动（specs / changes / project.md）
├── .qoder/rules/        # Agent 工作流规则（always-on）
├── .qoder/skills/       # Superpower 技能卡（opsx-explore / propose / apply / archive）
├── docs/plans/          # 实现计划存档
├── docs/reports/        # 任务报告与复盘
├── backend/             # [submodule] Spring Boot 3 + JDK 21（Maven Wrapper）
└── frontend/            # [submodule] React 18 + Vite + TypeScript
```

## 子模块说明

### backend/（first-backend.git）
- **技术栈**：Spring Boot 3.5.x + JDK 21 + Spring Data JPA + H2（文件模式）
- **构建**：仅用 Maven Wrapper（`mvnw.cmd`），不依赖全局 mvn
- **包结构**：`com.example.myfirstproject` 下 config / common（dto+exception）/ api / todo（业务模块：entity / repository / service / dto / api）
- **约定**：所有 API 统一 `ApiResponse<T>` 包装；异常由 `GlobalExceptionHandler` 统一处理

### frontend/（first-frontend.git）
- **技术栈**：React 18 + Vite + TypeScript，无额外 UI 框架，fetch API 调用后端
- **目录**：`src/api/`（请求层）、`src/types/`（类型）、`src/components/`（组件）
- **约定**：dev 模式 `/api` 代理至后端 8080；字段命名前后端统一驼峰

## submodule 操作注意
- 在子模块内改代码后，需先在子模块内 commit + push，再回根仓库提交 gitlink 更新
- 不要在根仓库直接修改子模块内文件而不在子模块内提交（会产生游离提交）

## 开发工作流（必须遵守）
1. 需求澄清：使用 `brainstorming` 技能厘清目标与边界
2. 规格提案：在 `openspec/changes/` 创建变更提案（见 openspec/AGENTS.md）
3. 实现计划：使用 `writing-plans` 技能产出计划，存至 `docs/plans/`
4. TDD 实现：使用 `test-driven-development` 技能，先写失败测试再实现
5. 验证与归档：运行验证命令，全部通过后归档 openspec 变更，并在 `docs/reports/` 留报告

## 命令速查
| 操作 | 命令 |
|---|---|
| 后端测试 | `cd backend; .\mvnw.cmd test`（Windows）或 `./mvnw test` |
| 后端启动 | `cd backend; .\mvnw.cmd spring-boot:run`（端口 8080）|
| 前端安装 | `cd frontend; npm install` |
| 前端开发 | `cd frontend; npm run dev`（端口 5173，api 代理至 8080）|
| 前端构建 | `cd frontend; npm run build` |
| 规格校验 | `npx @fission-ai/openspec list / validate` |
| 拉取子模块更新 | `git submodule update --remote --merge` |

## 硬性约束
- JDK 21、Spring Boot 3.x，禁止升级到 Boot 4
- 构建后端只用 Maven Wrapper，不依赖全局 mvn
- 未经提案不得变更业务逻辑（见 openspec/AGENTS.md）
