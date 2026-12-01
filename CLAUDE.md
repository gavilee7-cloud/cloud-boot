# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 仓库结构

Nx monorepo，包含两个互相独立的 app（两者之间无代码级依赖；Nx 只是统一命令入口，不是任一 app 的构建系统）：

- `apps/web-app/` —— Vue 3 + TypeScript + Vite 管理后台前端（基于 vue-pure-admin）。包管理器：**pnpm**（`preinstall: only-allow pnpm` 强制，`npm install` 会被拦截）。
- `apps/java-app/` —— Java 8 / Spring Boot 2.7 / Maven 多模块后端（AgileBoot 脚手架）：`agileboot-admin`（web 入口）、`agileboot-api`（外部 API 入口，Undertow）、`agileboot-domain`（业务逻辑）、`agileboot-infrastructure`（框架核心）、`agileboot-common`（工具/枚举/异常）。
- 根 `package.json` 只装 Nx 本身。各 app 保留原生构建工具（vite/pnpm、Maven）；`apps/*/project.json` 通过 `nx:run-commands` + `cwd` 包装原生命令。

本工作区是 git 仓库（默认分支 `main`），远程为私有 GitHub 仓库 `https://github.com/gavilee7-cloud/cloud-boot.git`。提交信息遵循 Conventional Commits（`apps/web-app` 内有 commitlint 校验）。环境：Windows，shell 为 git-bash。

## 常用命令

### 根目录（Nx）

| 命令 | 作用 |
|---|---|
| `npx nx graph` | 查看项目依赖图 |
| `npx nx serve web-app` / `npx nx build web-app` | 前端开发服务器 / 生产构建 |
| `npx nx serve java-app` | `./mvnw -pl agileboot-admin -am spring-boot:run` |
| `npx nx build java-app` / `npx nx test java-app` | `./mvnw -q package` / `./mvnw test` |

首次先在根目录执行 `npm install` 安装 Nx。

### 前端 —— apps/web-app

- `pnpm install` —— 必须用 pnpm（npm 被 `only-allow pnpm` 拦截）。
- `pnpm run dev` —— 开发服务器；端口取自 `.env.development` 的 `VITE_PORT`；代理 `/dev-api` → `http://localhost:8080`（去掉前缀）。
- `pnpm run build` / `pnpm run build:staging` —— 生产 / staging 构建。
- `pnpm run typecheck` —— `tsc --noEmit && vue-tsc --noEmit`。
- `pnpm run lint` —— eslint + prettier + stylelint（均带自动修复）。单文件：`npx eslint <file> --fix`、`npx prettier --write <file>`、`npx stylelint <file> --fix`。
- husky + lint-staged + commitlint 会在提交时对暂存文件跑 eslint。
- 注意：`dev` 脚本用的是 cmd 的 `set` 语法，`build` 用的是 bash 的 `NODE_OPTIONS=...` 前缀——dev 在 cmd 下跑、build 在 git-bash/WSL 下跑（或自行去掉前缀）。

### 后端 —— apps/java-app

- 需要 JDK 8+；Maven wrapper 位于 `apps/java-app/mvnw`（cmd 用户用 `mvnw.cmd`）。
- `./mvnw -q package` —— 构建全部模块。`./mvnw install` —— 安装到本地仓库（项目 README 的首次启动步骤）。
- `./mvnw test` —— 只有覆盖了根 pom `skipTests=true` surefire 配置的模块才会跑测试（如 `agileboot-admin` 设为 `false`）。单测：`./mvnw -pl agileboot-admin test -Dtest=ClassName`。
- 启动：`./mvnw -pl agileboot-admin -am spring-boot:run`（端口 8080，context `/`）。`agileboot-api` 是另一个可独立启动的应用（`AgileBooApiApplication`）。
- 首次运行：把 `sql/` 目录中最新 SQL 导入 MySQL，然后在 `agileboot-admin/src/main/resources/application-dev.yml` 配置数据库/Redis 地址（dev profile 默认连接 MySQL `localhost:33067`、Redis `localhost:36379`）。
- 免 MySQL/Redis 启动：把 `spring.profiles.active` 从 `dev` 改为 `test`，并把 `agileboot.embedded.mysql` / `agileboot.embedded.redis` 置为 `true`（`application.yml` 注释中有说明）。

## 架构

### 前端

- Vue 3 Composition API + Pinia + Vue Router + Element Plus，pureadmin 模板风格。别名：`@` → `src`、`@build` → `build`（`vite.config.ts` 中定义）。
- HTTP 层：`src/api/` 下的 axios 封装；后端 API 前缀为 `/dev-api`（后端 `agileboot.api-prefix` 配置），vite 开发代理会去掉该前缀。
- Mock：开发环境由 vite-plugin-mock 提供 `mock/` 数据；`mockProdServer.ts` 支持生产构建下使用演示数据。
- `src/views/system/*` 页面与后端 `sys_*` 控制器一一对应（user/role/menu/dept/post/config/notice/log/monitor）。

### 后端

- 模块单向依赖：`admin` → `domain` → `infrastructure` → `common`；`api` → `domain` + `infrastructure`。业务逻辑刻意集中在 `domain`（项目 README 声明的设计）；`admin` 放控制器、Spring Security 配置，以及 `customize/` 包中基于注解的 AOP（访问日志、数据权限、限流、重复请求拦截）。
- 持久化：MyBatis-Plus + dynamic-datasource（主库 `master`，可选注解切换 `slave`），Druid 连接池（控制台在 `/druid/*`）。
- 认证：Spring Security + JWT，支持多终端。
- 约定：统一 `ResponseDTO` 返回模型、集中错误码（`agileboot-common` 的 `exception/error`）、枚举代替魔法值（`agileboot-common` 的 `enums/`）、Google Java Style（java-app 根目录 `GoogleStyle.xml`）、Lombok。
- 缓存：Redis + Guava 多级缓存抽象；IP 归属地用离线 ip2region。
- 配置分层：`infrastructure` 提供 `application-basic.yml`（框架核心）；`admin` 提供 `application.yml` / `-dev` / `-test`（激活 profile 为 `basic,dev`）。
- 测试：各模块 JUnit 5 + Mockito（`src/test`）；`agileboot-domain` 自带测试资源（`application-test.yml`）。
