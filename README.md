# cco-nav — 快捷导航

> 好站，直达。常用网站按分组收藏，点击直达。

在线站点：<https://cco.cc.cd/>

一个简洁的中文网址导航站，基于 Cloudflare Worker + D1 构建，单文件实现、无需构建步骤。打开即显示分组卡片，所有人可看、可搜索、点卡片直达；管理员从右上角登录后台，增删改分组与网站。

## 功能

- **打开直接显示**：首页即分组卡片，无落地页遮挡；分组锚点快速跳转
- **搜索筛选**：按名称、简介或网址实时搜索，显示匹配数量
- **卡片直达**：卡片含网站 favicon、名称与一句话简介，点击新窗口打开官网
- **深色模式**：右上角一键切换浅色 / 深色，选择会记住
- **响应式布局**：桌面多列、手机单列，登录按钮始终在右上角
- **管理员后台**：右上角「登录」进入 `/admin`，添加 / 修改 / 删除分组和网站，保存后前台立即同步
- **未登录只读**：未登录访问 `/admin` 自动跳登录页，写接口返回 401，不能修改任何数据
- **自动初始化**：首次访问自动建表并写入示例分组与站点，可在后台删除或改成自己的

## 技术栈

| 部分 | 技术 |
| --- | --- |
| 运行环境 | Cloudflare Workers |
| 数据库 | Cloudflare D1（SQLite） |
| 前端 | Worker 内嵌 HTML / CSS / JS，无框架、无构建 |
| 部署 | Wrangler，或连接 GitHub 推送 `main` 自动部署 |

## 项目结构

```text
cco-nav/
├── src/
│   └── index.js     # 全部代码：前台、登录、后台、API、建表与示例数据
├── wrangler.toml    # Worker 配置：名称、自定义域、D1 绑定、管理员用户名
└── README.md
```

## 部署

### 前置条件

- Cloudflare 账号
- Node.js 与 Wrangler（`npm install -g wrangler`，或用 `npx wrangler`）

### 步骤

1. 克隆仓库并登录 Cloudflare：

   ```bash
   git clone https://github.com/chenshu9520/cco-nav.git
   cd cco-nav
   npx wrangler login
   ```

2. 创建 D1 数据库：

   ```bash
   npx wrangler d1 create cco-nav-db
   ```

   把输出的 `database_id` 填入 `wrangler.toml` 的 `[[d1_databases]]`（绑定名保持 `DB`）。

   > 注意：仓库里的 `wrangler.toml` 是生产配置（含域名 `cco.cc.cd` 与现有数据库 ID）。自己部署时请改成你的域名与数据库 ID。

3. 配置管理员账号：

   - 用户名：`wrangler.toml` 的 `[vars]` 中 `AUTH_USERNAME`（默认 `admin`，可改）
   - 密码与会话密钥只存为 Worker 密钥，不要写进仓库：

   ```bash
   npx wrangler secret put AUTH_PASSWORD
   npx wrangler secret put AUTH_SECRET
   ```

4. 部署：

   ```bash
   npx wrangler deploy
   ```

5. 绑定域名（可选）：在 `wrangler.toml` 的 `routes` 中设置你的自定义域，或在 Cloudflare 控制台 Worker 的「设置 → 域和路由」里添加。域名需先接入同一 Cloudflare 账号。

6. 首次访问站点会自动建表并写入示例数据；点右上角「登录」，用上面配置的管理员账号进后台整理分组与站点。

### 自动部署（本仓库现状）

生产 Worker `cco-nav` 已在 Cloudflare 控制台连接本仓库（Workers Builds），推送到 `main` 会自动部署到 <https://cco.cc.cd/>。Fork 后可在自己账号的 Worker 设置里同样连接仓库启用。

### 本地开发

```bash
npx wrangler dev
```

本地调试需在 `.dev.vars` 中提供 `AUTH_PASSWORD`、`AUTH_SECRET`（该文件不要提交到仓库）。

## 使用说明

- **访客**：打开首页浏览分组卡片，用搜索框找站，点卡片直达。
- **管理员**：右上角「登录」→ 后台管理。
  - 分组字段：名称、图标（emoji）、简介、排序（数字小在前）
  - 站点字段：所属分组、网站名称、网址、简介、图标网址（留空自动用网站 favicon）、排序
  - 删除分组会一并删除组内站点，操作前有确认提示
  - 后台右上角可退出登录

## 数据与安全

- 分组与站点存放在 D1 的 `groups`、`sites` 两张表，改动即时生效。
- 管理员密码与会话密钥只存在 Cloudflare Worker 密钥中，不进代码仓库。
- 登录会话为 HttpOnly Cookie，有效期 7 天；未登录的写请求一律拒绝。
- 示例数据只在数据库为空时写入一次，删掉后不会自动恢复。

## 版本

- **v1.0.0**：首个正式版本。分组卡片导航、搜索、深色模式、管理员后台增删改，部署于 cco.cc.cd。
