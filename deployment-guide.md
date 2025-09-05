# 仁风资源库部署指南 - Cloudflare Pages

## 一、准备工作

### 1. 域名与GitHub
- 确保有域名（如已备案的 .com/.cn 域名）
- 将项目推送到 GitHub 仓库
- 本地测试无误后再部署

### 2. 数据库配置
由于 Cloudflare Pages 是静态托管，我们需要调整为无服务器架构：
- 方案 A：使用 Cloudflare D1（SQLite 云版）
- 方案 B：使用 Cloudflare Workers + D1
- 方案 C：迁移到 Vercel/Railway 等支持 Node.js 的平台

**推荐：** 使用 Cloudflare Workers + D1，因为成本低且与 Pages 集成好

## 二、Cloudflare Workers + D1 部署步骤

### 步骤 1：创建 D1 数据库
```bash
# 安装 Wrangler CLI
npm install -g wrangler

# 登录 Cloudflare
wrangler login

# 创建 D1 数据库
wrangler d1 create resource-portal-db
```

### 步骤 2：配置 wrangler.toml
在项目根目录创建 `wrangler.toml`：
```toml
name = "resource-portal"
main = "worker.js"
compatibility_date = "2024-01-01"

[[d1_databases]]
binding = "DB"
database_name = "resource-portal-db"
database_id = "YOUR_DATABASE_ID_FROM_STEP1"

[env.production]
name = "resource-portal-prod"
```

### 步骤 3：迁移数据库架构
```bash
# 执行数据库初始化
wrangler d1 execute resource-portal-db --file=./init.sql
```

创建 `init.sql`：
```sql
CREATE TABLE IF NOT EXISTS users (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  username TEXT UNIQUE NOT NULL,
  password_hash TEXT NOT NULL,
  role TEXT NOT NULL CHECK(role IN ('admin','editor','viewer')) DEFAULT 'viewer',
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS resources (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  name TEXT NOT NULL,
  description TEXT,
  type TEXT NOT NULL CHECK(type IN ('网盘链接')),
  link TEXT NOT NULL,
  extract_code TEXT,
  file_size TEXT,
  file_format TEXT,
  visibility TEXT NOT NULL CHECK(visibility IN ('public','private')) DEFAULT 'public',
  created_by INTEGER,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY(created_by) REFERENCES users(id)
);

CREATE TABLE IF NOT EXISTS orders (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  order_no TEXT UNIQUE NOT NULL,
  user_id INTEGER,
  resource_id INTEGER,
  action TEXT NOT NULL CHECK(action IN ('create','update','delete','download')),
  status TEXT NOT NULL CHECK(status IN ('pending','completed','failed','refunded')) DEFAULT 'completed',
  amount_cents INTEGER DEFAULT 0,
  currency TEXT DEFAULT 'USD',
  meta TEXT,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY(user_id) REFERENCES users(id),
  FOREIGN KEY(resource_id) REFERENCES resources(id)
);

-- 插入管理员账号
INSERT INTO users (username, password_hash, role) VALUES 
('admin', '$2a$10$hash_your_password_here', 'admin');
```

### 步骤 4：部署 Worker
```bash
# 部署到 Cloudflare Workers
wrangler deploy
```

## 三、Google AdSense 集成准备

### 1. 更新 CSP 策略
在 `server.js` 中添加 AdSense 域名：
```javascript
const scriptSrc = isDev ? 
  `${self} 'unsafe-inline' 'unsafe-eval'` : 
  `${self} 'unsafe-inline' https://pagead2.googlesyndication.com https://www.googletagservices.com`;

const csp = [
  `default-src ${self}`,
  `script-src ${scriptSrc}`,
  `style-src ${self} 'unsafe-inline'`,
  `img-src ${self} data: https://www.google.com https://googleads.g.doubleclick.net`,
  `font-src ${self} data:`,
  `connect-src ${self} https://www.google-analytics.com`,
  `frame-src https://googleads.g.doubleclick.net`,
  `frame-ancestors 'none'`,
  `base-uri ${self}`,
  `form-action ${self}`
].join('; ');
```

### 2. 创建 ads.txt
在 `public/ads.txt` 文件：
```
google.com, pub-YOUR_PUBLISHER_ID, DIRECT, f08c47fec0942fa0
```

### 3. 添加 AdSense 代码位置
在 `views/home.ejs` 中的推荐位置：
```html
<!-- 头部横幅广告 (728x90 或响应式) -->
<div class="ad-banner" style="text-align:center; margin:16px 0;">
  <script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-YOUR_ID"></script>
  <ins class="adsbygoogle" style="display:block" data-ad-client="ca-pub-YOUR_ID" data-ad-slot="YOUR_SLOT_ID"></ins>
  <script>(adsbygoogle = window.adsbygoogle || []).push({});</script>
</div>

<!-- 侧边栏广告 (在筛选器下方) -->
<div class="ad-sidebar" style="margin-top:16px;">
  <!-- 300x250 或 300x600 广告 -->
</div>

<!-- 文章内广告 (在资源列表中间) -->
<% if (resources.length > 6) { %>
  <div class="ad-native" style="grid-column:1/-1; text-align:center; margin:16px 0;">
    <!-- 原生广告位 -->
  </div>
<% } %>
```

## 四、部署脚本

### 自动部署脚本 `deploy.sh`：
```bash
#!/bin/bash
echo "开始部署 仁风资源库..."

# 1. 构建检查
echo "检查本地构建..."
npm test

# 2. 推送到 GitHub
echo "推送代码到 GitHub..."
git add .
git commit -m "Deploy: $(date)"
git push origin main

# 3. 部署 Worker
echo "部署 Cloudflare Worker..."
wrangler deploy

# 4. 更新 D1 数据库（如有 schema 变更）
echo "更新数据库..."
wrangler d1 execute resource-portal-db --file=./migrations/latest.sql

echo "部署完成！"
echo "访问地址：https://your-worker.your-subdomain.workers.dev"
```

## 五、环境变量配置

在 Cloudflare Workers 控制台设置：
```
SESSION_SECRET=your_production_secret_here_32_chars_min
NODE_ENV=production
GOOGLE_ADSENSE_CLIENT=ca-pub-YOUR_PUBLISHER_ID
```

## 六、上线检查清单

### 部署前检查：
- [ ] 本地 localhost:3001 访问正常
- [ ] 管理员登录测试通过
- [ ] 资源创建/编辑/删除功能正常
- [ ] 筛选和快速预览功能正常
- [ ] 多语言切换正常
- [ ] 所有页面 SEO meta 标签完整

### 部署后检查：
- [ ] 生产环境访问正常
- [ ] HTTPS 证书自动配置
- [ ] 自定义域名解析正确
- [ ] 数据库连接正常
- [ ] 管理员账号可登录
- [ ] Google Search Console 提交 sitemap
- [ ] Google AdSense 账号验证网站所有权
- [ ] ads.txt 文件可访问
- [ ] 页面加载速度测试（目标 < 3秒）

## 七、AdSense 申请流程

1. **网站准备期（1-2周）**
   - 确保网站有实质内容（至少 10+ 资源）
   - 添加关于我们、隐私政策、用户协议页面
   - 确保网站访问速度快、移动端友好

2. **申请 AdSense**
   - 访问 https://www.google.com/adsense/
   - 添加网站并验证所有权
   - 等待审核（通常 1-14天）

3. **获得批准后**
   - 创建广告单元
   - 获取广告代码
   - 在网站中集成广告代码
   - 监控收入和性能

## 八、优化建议

### 性能优化：
- 启用 Cloudflare CDN 缓存
- 压缩 CSS/JS 文件
- 优化图片格式（使用 WebP）
- 启用 Gzip 压缩

### SEO 优化：
- 定期更新 sitemap.xml
- 优化页面加载速度
- 添加结构化数据（JSON-LD）
- 提交到 Google Search Console

---

**重要提醒：** 由于当前代码基于 Express.js + SQLite，如果选择 Cloudflare Pages 静态部署，需要重构为无服务器架构。建议先在 Vercel 或 Railway 部署测试，确保 AdSense 批准后再考虑架构迁移。