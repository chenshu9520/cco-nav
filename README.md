# cco-nav

CCO 快捷导航站 — Cloudflare Worker + D1，复刻 NamesLink AI 设计，挂在 **https://cco.cc.cd/**（根域名，不加前缀）。

## 功能

- 打开直接显示分组卡片（常用工具 / AI 工具 / 学习资源 / 影音娱乐 / 开发资源，示例站点可在后台删除）
- 所有人未登录可看、可搜索筛选、点卡片直达（卡片图标为网站 favicon）
- 右上角深色模式切换 +「登录」按钮
- 登录后进后台 `/admin`，添加 / 修改 / 删除分组和网站，保存后前台立即同步
- 未登录不能修改：`/admin` 跳登录页，写接口返回 401

## 部署

- Worker：`cco-nav`，代码 `src/index.js`，配置 `wrangler.toml`
- D1：`cco-nav-db`，绑定名 `DB`；首次访问自动建表并写入示例分组
- 管理员变量 `AUTH_USERNAME` / `AUTH_PASSWORD` / `AUTH_SECRET` 在 Cloudflare Worker 设置中配置，**不写进仓库**
- 部署方式：`wrangler deploy`，或在 Cloudflare 控制台把 Worker 与本仓库连接自动部署
- 已连接 Cloudflare Workers Builds，推送 main 自动部署到 cco.cc.cd。
- 仓库已授权 Cloudflare Workers and Pages App，自动部署已启用。
