# my-first-project

基于 **harness + OpenSpec + Superpower** 理念初始化的 AI coding 全栈开发项目。

## 技术栈
- 后端：Java 21 + Spring Boot 3.5.x + Maven Wrapper
- 前端：React 18 + TypeScript + Vite

## 目录结构
```
my-first-project/
├── AGENTS.md            # AI Agent 工作入口（先读这个）
├── openspec/            # OpenSpec 规格驱动（specs / changes / project.md）
├── .qoder/rules/        # Agent 工作流规则
├── .qoder/skills/       # Superpower 技能卡（brainstorming / writing-plans / tdd）
├── docs/plans/          # 实现计划存档
├── docs/reports/        # 任务报告与复盘
├── backend/             # Spring Boot 后端
└── frontend/            # React 前端
```

## 快速开始

### 后端（端口 8080）
```bash
cd backend
mvnw.cmd spring-boot:run        # Windows
./mvnw spring-boot:run          # Linux/macOS
```
示例接口：`GET http://localhost:8080/api/hello`

### 前端（端口 5173）
```bash
cd frontend
npm install
npm run dev
```
开发模式下 `/api` 请求自动代理到后端 8080。

### 测试 / 构建
```bash
cd backend && mvnw.cmd test     # 后端测试
cd frontend && npm run build    # 前端构建
```

## AI 协作工作流
1. brainstorming：澄清需求
2. openspec 提案：`openspec/changes/<change-id>/`
3. writing-plans：产出实现计划到 `docs/plans/`
4. TDD 实现：先测试后实现
5. 验证通过后归档变更，并在 `docs/reports/` 留报告

详见 [AGENTS.md](./AGENTS.md) 和 [openspec/project.md](./openspec/project.md)。
