# 金陵四日 · 南京旅行手册

这是一个可直接离线打开的单文件旅行手册。页面不加载外部字体、脚本、样式或图片；Google 地图只在点击地点或导航按钮时联网打开。

## 文件结构

```text
nanjing-travel-handbook/
├─ public/
│  └─ index.html      # 唯一网页文件，上线与离线阅读都用它
├─ wrangler.jsonc     # Cloudflare Workers 静态资源部署配置
└─ README.md
```

## 一次性上线步骤

下面第 1—5 步需要在一台电脑上完成；之后两个人用手机打开网址、分享或离线保存即可。

### 1. 在电脑上准备文件（必须用电脑）

1. 下载并解压 GitHub 上架包。
2. 确认解压后的目录里直接有 `public` 文件夹和 `wrangler.jsonc`。

### 2. 建 GitHub 仓库并上传（必须用电脑）

1. 登录 GitHub，新建一个公开仓库，例如 `nanjing-travel-handbook`。
2. 在仓库首页选择 **Add file → Upload files**。
3. 把解压目录中的 `public` 文件夹和 `wrangler.jsonc` 一起拖进去；确认 `public/index.html` 的层级没有被压平。
4. 提交到 `main` 分支。

如果浏览器不接受文件夹拖拽，可在已安装 Git 的电脑上执行：

```powershell
git clone https://github.com/<你的GitHub用户名>/nanjing-travel-handbook.git
# 把 public 文件夹与 wrangler.jsonc 复制进克隆后的目录
cd nanjing-travel-handbook
git add .
git commit -m "Publish Nanjing travel handbook"
git push
```

### 3. 在 Cloudflare 连接 GitHub（必须用电脑）

1. 登录 Cloudflare Dashboard，进入 **Workers & Pages**（新版界面在 **Compute / Workers Builds** 下）。
2. 选择 **Create / Create application → Workers → Import a repository / Connect to Git**。
3. 授权 Cloudflare 访问 GitHub，并选择刚创建的 `nanjing-travel-handbook` 仓库。
4. 项目名称填 `nanjing-travel-handbook`，生产分支选 `main`，根目录留 `/`。
5. **Build command** 留空；**Deploy command** 保持默认的 `npx wrangler deploy`。
6. 保存并首次部署。

Cloudflare 会读取仓库根目录的 `wrangler.jsonc`，把 `public/index.html` 作为静态资源发布。成功后控制台会给出一个 `https://nanjing-travel-handbook.<你的子域>.workers.dev` 网址。

### 4. 验证自动发布（首次必须用电脑）

1. 点开生成的 `*.workers.dev` 网址，确认无需登录即可查看。
2. 回到 GitHub 修改任意文件并提交到 `main`。
3. Cloudflare 的 Workers Build 应自动开始并完成；刷新网址即可看到更新。

## 手机与离线使用

- 公开网址无需登录、无需安装 App。
- 想确保完全离线可看，可在电脑或手机浏览器中把 `public/index.html` 单独保存到本地，之后直接打开该文件。
- Google 地图按钮、地点胶囊和全天多点导航会在点击时打开外部地图，需要联网。

## 后续更新方式

把新截图或要删除的待办发给维护者更新 `public/index.html`，提交并推送到 `main` 后，Cloudflare 会自动上线。公开页面不得写入确认号、证件号、房间号、手机号等敏感信息。
