# AgileBoot Nx Monorepo

前端 + 后端统一管理的 Nx monorepo 工作区（本段由 init-nx-monorepo 生成）。

## 项目结构

```
apps/
├── web-app/    # 前端：Vue 3 + Vite + TypeScript（原 AgileBoot-Front-End-main，包管理器 pnpm）
└── java-app/   # 后端：Java 8 + Spring Boot 2.7，Maven 多模块（原 AgileBoot-Back-End-main）
                #   模块：agileboot-admin（web 服务入口）/ agileboot-api / agileboot-common
                #         / agileboot-domain / agileboot-infrastructure
```

## 统一命令

| 命令 | 说明 |
|---|---|
| `npx nx graph` | 查看项目依赖图 |
| `npx nx serve web-app` | 启动前端开发服务器（vite） |
| `npx nx build web-app` | 构建前端 |
| `npx nx serve java-app` | 启动后端 admin 模块（`./mvnw -pl agileboot-admin -am spring-boot:run`） |
| `npx nx build java-app` | 后端全模块打包（`./mvnw -q package`） |
| `npx nx test java-app` | 后端测试（`./mvnw test`） |

## 依赖安装与工具链

- **根目录**：`npm install`（安装 Nx 本身）。
- **前端 apps/web-app**：`pnpm install`（项目 `preinstall` 强制 pnpm；现有 `node_modules` 已随项目保留，可跳过）。
- **后端 apps/java-app**：需 JDK 8+ 与 Maven（推荐直接用项目自带 wrapper：git-bash/Linux 用 `./mvnw`，cmd 用 `mvnw.cmd`）。启动前需初始化 MySQL/Redis 并导入 SQL 脚本，详见 `apps/java-app/README.md`。
- 本工作区暂未创建 `engin-app`（未检测到引擎代码）。

## 注意事项

- 前端 `package.json` 脚本混用 cmd 与 bash 语法：`dev` 用 cmd 的 `set` 写法，`build` 用 bash 的 `NODE_OPTIONS=...` 前缀。跨 shell 运行时 NODE_OPTIONS 设置可能不生效或报错，但不影响构建（`nx build web-app` 建议在 git-bash/Linux 下运行）。
- `apps/java-app/project.json` 中的命令按 bash 语法编写（`./mvnw`）；在 cmd/PowerShell 中使用 Nx 时请将 `./mvnw` 换成 `mvnw.cmd`。
- 后端为多模块工程，`serve` 目标固定启动 `agileboot-admin`（web 服务入口）；如需启动 `agileboot-api`，改 `-pl` 参数即可。
