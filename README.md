# 孙学秋 · 视觉设计师个人作品集

一个基于 HTML / CSS / JavaScript 构建的响应式个人作品集网站，使用 GitHub Pages 免费托管发布。

## 📁 项目结构

```
.
├── index.html          # 网站主页（所有样式与脚本内联，无外部依赖）
├── 404.html            # 自定义 404 页面
├── .nojekyll           # 禁用 Jekyll，确保静态资源正常访问
└── assets/             # 图片与视频素材
    ├── portfolio-*.webp       # 作品大图（灯箱查看）
    ├── chapter-*.webp         # 六大作品分类封面
    ├── hero-character.webp    # 首屏人物形象
    ├── ending-character.webp  # 结尾人物形象
    ├── icons/                 # 软件图标（svg / webp）
    ├── thumbs/                # 随手拍相册入口缩略图
    ├── life/                  # 随手拍相册照片
    ├── crafts/                # 手作时光照片
    └── videos/                # 作品演示视频（mp4 + 封面 webp）
```

> 所有图片均使用**相对路径**引用，因此无论仓库名称是什么，页面都能正确加载资源。
>
> 页面板块：首页 → 关于我 → **工作经验（标签切换式，含 10 个在职项目）** → 精选项目 → 随手拍 → 联系我。

## 🚀 部署到 GitHub Pages（三种方式）

### 方式一：网页上传（最简单，无需命令行）

1. 登录 [GitHub](https://github.com)，点击右上角 **+** → **New repository**。
2. 填写仓库信息：
   - **Repository name**：建议用 `portfolio` 或 `my-website`（若想用 `用户名.github.io` 作为域名，仓库名必须与用户名完全一致）。
   - 勾选 **Public**（公开仓库才能免费使用 Pages）。
   - 可以不勾选 "Add a README file"。
3. 创建后，点击 **uploading an existing file**。
4. 将本项目的**全部文件与文件夹**（`index.html`、`404.html`、`.nojekyll`、`assets/` 整个目录）拖拽上传。
   - 注意：`.nojekyll` 是隐藏文件，上传时需一并包含。
5. 点击 **Commit changes** 提交。
6. 进入仓库 **Settings** → 左侧 **Pages**。
7. 在 **Build and deployment** 中：
   - **Source** 选择 **Deploy from a branch**。
   - **Branch** 选择 `main`，文件夹选择 `/(root)`。
   - 点击 **Save**。
8. 等待 1-2 分钟，页面顶部会显示发布地址：
   - 仓库名不是 `用户名.github.io` 时：`https://用户名.github.io/仓库名/`
   - 仓库名是 `用户名.github.io` 时：`https://用户名.github.io/`

### 方式二：Git 命令行上传

```bash
# 1. 进入项目目录
cd github-pages

# 2. 初始化并关联远程仓库（替换为你的仓库地址）
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/你的用户名/你的仓库名.git
git push -u origin main

# 3. 到仓库 Settings → Pages 开启发布（同方式一的第 6-8 步）
```

### 方式三：自定义域名（可选）

1. 在仓库根目录新建 `CNAME` 文件，内容为你的域名，例如：

   ```
   www.example.com
   ```

2. 到域名服务商处添加一条 **CNAME** 解析记录，指向 `用户名.github.io`。
3. 在仓库 **Settings → Pages → Custom domain** 填入域名并保存。

## ✏️ 修改内容

- **个人信息 / 文案**：用编辑器打开 `index.html`，搜索并修改对应文字（如姓名、简介、邮箱 `sunxueqiu@163.com` 等）。
- **工作经验**：在 `index.html` 中搜索 `<!-- 工作经验 -->`，可修改三家公司的经历、职责，以及江苏迈隆标签下的 10 个代表项目卡片。
- **更换作品图片**：替换 `assets/` 下的图片，保持文件名一致即可；或修改 `index.html` 中对应的 `src` / `data-full` 路径。
- **配色主题**：修改 `index.html` 顶部 `:root` 中的 CSS 变量（如 `--primary`、`--accent`）。

## ✅ 本地预览

直接用浏览器打开 `index.html` 即可查看。若需本地服务器：

```bash
python3 -m http.server 8000
# 浏览器访问 http://localhost:8000
```

## 📄 许可

本项目文件仅供个人作品集展示使用。
