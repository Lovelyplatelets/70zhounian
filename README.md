# 70th Anniversary Transit Mini Program

Repository layout follows the shared architecture and task plan.

## Directories

- `miniprogram/` — WeChat mini program client (pages: home, check-in, redeem, profile).
- `cloud/` — Cloud functions and supporting code for the activity backend.
- `admin/` — Admin web interface used for review, inventory, and redemption tools.

## Runtime

- Node.js 18 LTS (tested with 18.x) and npm 9+.

## Environment Setup

- Create a TCB dev environment and fill credentials in `cloud/.env.dev` (`TCB_ENV_ID`, region, secrets).
- Install the Tencent CloudBase CLI locally (`npm install -g @cloudbase/cli` or use `npx @cloudbase/cli tcb ...`).
- After login via `tcb login`, you should see the dev env listed with `tcb env list`.

## Development

- `npm run dev:cloud`：在 `cloud/functions/api` 内运行 TypeScript watch（需本地已安装 CloudBase CLI，用于调试云函数）。
- `npm run dev:admin`：启动后台 Vite 开发服务器。
- `npm run dev:miniprogram`：文件变更监控，辅助与微信开发者工具协同开发。
- `npm run dev:all`：并行启动上述三个任务，日志带有 `cloud`、`admin`、`miniprogram` 前缀。

## Database Bootstrap

- 在 `cloud/.env.dev` 中配置好 `TCB_ENV_ID`、`TCB_SECRET_ID`、`TCB_SECRET_KEY`。
- 执行 `npm run db:init` 初始化核心集合与索引（已存在会自动跳过）。
- 执行 `npm run seed:lines` 写入 7 条线路样例及 1 个打卡点。
