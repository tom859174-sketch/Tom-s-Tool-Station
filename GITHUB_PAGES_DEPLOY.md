# GitHub Pages 部署指南（静态站点）

本项目已添加自动化部署工作流：当你把代码推送到 `main` 分支时，会自动把 `resource_portal/public` 目录发布到 GitHub Pages。

## 一、前置准备

1. 创建（或选择）一个 GitHub 仓库，并把当前项目推送到远程：
   - 例如仓库名为 `yourname/resource_portal`。
2. 确保分支名称为 `main`（或在工作流中自行修改触发分支）。

## 二、启用 GitHub Pages

1. 打开 GitHub 仓库页面 → Settings → Pages。
2. 在 “Source” 选择 “GitHub Actions”。

## 三、自动部署流程

当你 push 到 `main` 分支，GitHub Actions 会：
- 打包上传 `resource_portal/public` 目录为 Pages Artifact；
- 自动发布到 GitHub Pages；
- 完成后在 Actions 的日志和仓库 Pages 页面显示访问链接，如：`https://<yourname>.github.io/<repo>/`。

## 四、自定义域名（可选）

1. 如果你有自定义域名，在仓库 `Settings → Pages` 中填入域名。
2. 在 DNS 服务商处添加 CNAME 记录指向 `<yourname>.github.io`。
3. 在 `resource_portal/public` 目录可添加 `CNAME` 文件写入你的域名（例如 `www.example.com`），便于版本更新后保持绑定。

## 五、功能说明与差异

- 本站点为纯静态，无需构建。部署路径固定为 `resource_portal/public`。
- GitHub Pages 不支持 Cloudflare Pages 那种 `_headers`、`_redirects` 文件：
  - `_headers`：无法直接生效。若需要严格的安全响应头与强缓存策略，建议后续在自有域名接入第三方 CDN（如 Cloudflare CDN）来添加。
  - `_redirects`：也不会生效。当前我们的页面路径均为具体的 HTML 文件（index.html/about.html/privacy.html/terms.html），通过导航点击即可，不依赖重写规则。
  - 如果你需要把 `/about` 这样的无后缀路径指向 `/about.html`，可以在 `public` 中放置一个 `about/index.html` 的副本，或者用 404.html 做兜底跳转（我可以按需添加）。

## 六、常见问题

- 404 或空白页：检查上传的目录是否为 `resource_portal/public`，以及主页文件 `index.html` 是否存在。
- 访问路径：默认 Pages 链接为 `https://<yourname>.github.io/<repo>/`，注意带仓库名前缀。
- 静态资源路径：我们当前所有链接均为相对路径（如 `css/styles.css`），对 GitHub Pages 子路径友好。
- 更新不生效：GitHub Pages 有缓存，可尝试 hard refresh 或稍等几分钟；或在资源路径后加版本参数（例如 `styles.css?v=20250815`）。

## 七、手动发布（无需）

已经配置了 Actions 自动发布。若想手动发布，也可以把 `resource_portal/public` 的内容复制到仓库根的 `docs/` 并在 Pages 中选择 docs 源，但推荐继续使用 Actions。

---

如果你愿意，我可以：
- 为 `/about`、`/privacy`、`/terms` 增加无后缀访问的静态映射（子目录 index.html 方案），保证 GitHub Pages 无需重写也能访问；
- 或为 GitHub Pages 添加 404.html 的兜底路由逻辑（自动跳转到相应的 .html）。