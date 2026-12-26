# Momo · 博客源码

[English](README.md) · **简体中文**

[Momo](https://zhaoyiming.github.io/) 个人博客的 Hexo 源码。文章、主题和配置统一在 [zhaoyiming/blog](https://github.com/zhaoyiming/zhaoyiming/tree/main/blog) 维护。[Pages 仓库](https://github.com/zhaoyiming/zhaoyiming.github.io) 用于发布博客。

[访问博客](https://zhaoyiming.github.io/)　·　[文章](source/_posts/)　·　[主题](themes/)　·　[站点设置](_config.yml)

## 本地预览

安装 Node.js 和 npm 后，在本文件所在目录运行以下命令。

```bash
npm ci --ignore-scripts
npx hexo server
```

在浏览器打开 `http://localhost:4000/`。如需生成本地静态页面，可运行 `npx hexo generate`。项目依赖版本见 [package-lock.json](package-lock.json)。
