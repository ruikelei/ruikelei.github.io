+++
title = '用 Hugo 搭建个人博客：从零到上线'
date = 2026-11-28T10:00:00+08:00
draft = false
tags = ['Hugo', '博客', '教程']
description = '为什么选择静态博客，以及用 Hugo 从安装、写作到部署 GitHub Pages 的完整流程记录。'
+++

折腾了一圈博客方案之后，我最终选择了 Hugo。这篇文章记录完整的搭建过程，也给未来的自己留一份备忘。

## 为什么是静态博客

对比了几种方案之后的结论：

| 方案 | 成本 | 维护 | 适合场景 |
|------|------|------|----------|
| WordPress | 服务器 + 域名 | 需要维护数据库和插件 | 功能复杂的站点 |
| 掘金 / CSDN | 免费 | 无 | 只要曝光，不要"自己的网站" |
| Hugo / Hexo | 免费托管 | 几乎为零 | 技术博客 |

静态博客的本质是：**Markdown 文件 → 构建 → 一堆 HTML**。没有数据库，没有后台，内容用 Git 管理，永远不会丢。

## 安装与初始化

Hugo 是单个可执行文件，从 GitHub Releases 下载解压即可：

```powershell
# 验证安装
hugo version

# 创建站点
hugo new site my-blog
```

## 写第一篇文章

```powershell
hugo new content posts/hello-world.md
```

打开生成的 Markdown 文件，头部是元信息（标题、日期、标签），下面用 Markdown 写正文：

```markdown
+++
title = '你好，世界'
date = 2026-11-28T10:00:00+08:00
tags = ['随笔']
+++

这是我的第一篇文章。
```

本地实时预览：

```powershell
hugo server -D
```

浏览器打开 `http://localhost:1313`，保存文件页面就会自动刷新，写作体验非常顺滑。

## 部署到 GitHub Pages

核心思路：把仓库推到 GitHub，用 Actions 自动构建发布。

1. 在仓库的 `Settings → Pages` 中把 Source 设为 **GitHub Actions**
2. 添加一个工作流文件，push 到主分支时自动执行 `hugo --minify` 并部署
3. 之后每次写完文章，`git push` 即完成发布

> 写作流程被压缩成了三步：新建 Markdown → 写 → push。阻力足够小，才能坚持写下去。

## 小结

- 内容即文件，文件即资产
- 免费托管 + 自动部署，总成本可以是一个域名的钱
- 把精力留给写作本身，而不是维护博客系统