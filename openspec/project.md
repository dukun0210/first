# Project Context

## Purpose
my-first-project 是一个面向 AI coding 协作的全栈开发项目模板，融合 harness（Agent 协作骨架）、OpenSpec（规格驱动开发）、Superpower（技能化工作流）三大理念。

## Tech Stack
- Backend: Java 21 (Temurin), Spring Boot 3.5.x, Maven (Wrapper)
- Frontend: React 18, TypeScript, Vite
- Spec-driven: OpenSpec (openspec/ 目录)
- Agent assets: .qoder/rules + .qoder/skills

## Project Conventions

### Code Style
- Java: 遵循 Spring Boot 官方风格；2 空格缩进；包名全小写；Controller 放 api 包
- TypeScript: ESLint/oxlint 默认规则；组件用函数式 + Hooks；严格模式

### Architecture Patterns
- 前后端分离：前端 dev server 通过 /api 代理到后端 8080
- 后端 REST API 统一挂在 /api/** 前缀下
- 新功能必须先在 openspec/changes/ 提交变更提案，规格批准后才实现

### Testing Strategy
- 后端：JUnit 5 + Spring Boot Test；Controller 层用 @WebMvcTest，优先 TDD
- 前端：构建通过为基线（tsc -b && vite build），后续按需引入 Vitest

### Git Workflow
- 主干开发；提交信息使用 Conventional Commits（feat/fix/docs/refactor/test/chore）

## Domain Context
（待补充：业务领域术语与背景）

## Important Constraints
- 本机未安装全局 Maven，构建一律使用 backend/mvnw(.cmd)
- JDK 固定为 21，不升级不降级

## External Dependencies
（待补充：数据库、第三方服务等）
