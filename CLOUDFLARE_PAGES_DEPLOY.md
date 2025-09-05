# Cloudflare Pages 一键部署（静态站点）

本项目的 `public/` 目录即为可直接部署到 Cloudflare Pages 的静态网站根目录。

## 一、准备
1) 登录 Cloudflare，进入 Pages
2) 连接 GitHub 仓库，选择 `resource_portal/public` 作为构建目录
3) 构建设置：
- Build command: 无（留空）
- Output directory: `.`
- Environment: Production

## 二、可选配置文件（已内置）
- `_redirects`：友好路由（/about -> /about.html 等）
- `_headers`：缓存与安全头（CSS/JS 缓存、HSTS、Referrer Policy 等）
- `assets/`：站点图标集合（favicon、apple-touch-icon）

## 三、部署步骤
1) 将仓库推送到 GitHub
2) 在 Cloudflare Pages 新建项目 -> 选择本仓库
3) 构建目录选择 `resource_portal/public`
4) 首次部署完成后，绑定你的域名（可选开启 HTTPS、强制重定向）

## 四、常见问题
- 如果有服务端功能（如 server.js、数据库），建议分离：
  - 前端静态页面继续部署在 Pages
  - 后端 API 迁移至 Cloudflare Workers/D1 或其它平台
- 如果某些路径 404，请检查 `_redirects` 是否生效

## 五、回滚与预览
- 每次推送都会生成预览环境
- 遇到问题可一键回滚到任意历史版本

—— 到此即可完成一键部署。