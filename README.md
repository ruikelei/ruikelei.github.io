# KK infra・个人博客

Claude / Anthropic 美术风格的 Hugo 博客：米白纸感底色、赤陶橙点缀、衬线标题，支持自动深色模式。

## 目录说明



```
my-blog/
├── hugo.toml            # 站点配置（标题、作者、标语在这里改）
├── content/
│   ├── posts/           # 所有文章放这里（Markdown）
│   └── about.md         # 关于页
├── layouts/             # 页面模板（Claude 风格主题）
├── assets/css/main.css  # 全部样式（配色变量在文件开头 :root 中）
├── static/              # 静态资源（图片可放这里，文章中用 /图片名.png 引用）
└── archetypes/default.md # 新文章的模板
```

Hugo 程序位置：`D:\blog-tools\hugo\hugo.exe`（建议把 `D:\blog-tools\hugo` 加入系统 PATH，之后可直接用 `hugo` 命令）

## 日常使用

以下命令都在本目录（my-blog）下执行：



```
# 本地预览（含草稿），浏览器打开 http://localhost:1313
& 'D:\blog-tools\hugo\hugo.exe' server -D

# 新建一篇文章
& 'D:\blog-tools\hugo\hugo.exe' new content posts/my-new-post.md

# 正式构建（输出到 public/）
& 'D:\blog-tools\hugo\hugo.exe' --minify
```

写文章：打开 `content/posts/` 下的 Markdown 文件，把 `draft = true` 改为 `false` 即正式发布，`tags` 填标签，`description` 填摘要（显示在首页卡片上）。

## 部署到 GitHub Pages（让外人能访问）

工具已备齐：Git 在 `D:\blog-tools\git\cmd\git.exe`，自动发布工作流已放在 `.github/workflows/hugo.yaml`，仓库已初始化（main 分支）。

建议先把 `D:\blog-tools\git\cmd` 和 `D:\blog-tools\hugo` 加入系统 PATH，之后可直接敲 `git`、`hugo`。以下命令用完整路径，不配 PATH 也能用。

### 第一次上线（只做一次）

1. 设置提交者身份（换成你的名字和 GitHub 注册邮箱）：

```powershell
& 'D:\blog-tools\git\cmd\git.exe' config --global user.name "你的名字"
& 'D:\blog-tools\git\cmd\git.exe' config --global user.email "你的邮箱@example.com"
```

2. 登录 GitHub 网页，新建仓库：仓库名填 `你的用户名.github.io`，选 **Public**，不要勾选任何初始化选项（README/gitignore 都不选）

3. 在本目录（D:\blog-tools\my-blog）执行首次提交和推送（把 URL 里的用户名换成自己的）：

```powershell
& 'D:\blog-tools\git\cmd\git.exe' add .
& 'D:\blog-tools\git\cmd\git.exe' commit -m "首次发布"
& 'D:\blog-tools\git\cmd\git.exe' remote add origin https://github.com/你的用户名/你的用户名.github.io.git
& 'D:\blog-tools\git\cmd\git.exe' push -u origin main
```

首次 push 会弹出浏览器让你登录 GitHub 授权，登录一次后凭据会记住。

4. 在 GitHub 仓库页面：Settings → Pages → Build and deployment → Source 选 **GitHub Actions**

5. 等 1~2 分钟（仓库 Actions 标签页能看到构建进度，变绿即成功），访问 `https://你的用户名.github.io` —— 这就是全世界都能打开的博客地址

### 以后每次发新文章

```powershell
& 'D:\blog-tools\git\cmd\git.exe' add .
& 'D:\blog-tools\git\cmd\git.exe' commit -m "新文章：标题"
& 'D:\blog-tools\git\cmd\git.exe' push
```

push 后 GitHub 自动构建发布，约 1 分钟后线上更新。

说明：工作流构建时会用 GitHub 分配的实际网址覆盖 `baseURL`，所以 `hugo.toml` 里的 baseURL 占位值不影响上线；以后如果绑定自己的域名，再去改它。

## 自定义



* 站点名称 / 标语 / 首页大标题：`hugo.toml` 的 `title`、`[params]`

* 配色：`assets/css/main.css` 开头的 `:root` 变量（`--accent` 是主题橙色）

* 导航栏：`layouts/partials/header.html`