# Momo · Blog source

**English** · [简体中文](README_zh.md)

Source for [Momo](https://zhaoyiming.github.io/), a personal blog built with Hexo. Edit posts, themes and configuration in [zhaoyiming/blog](https://github.com/zhaoyiming/zhaoyiming/tree/main/blog). The [Pages repository](https://github.com/zhaoyiming/zhaoyiming.github.io) hosts the published blog.

[Read the blog](https://zhaoyiming.github.io/)　·　[Posts](source/_posts/)　·　[Themes](themes/)　·　[Site settings](_config.yml)

## Preview locally

With Node.js and npm installed, run these commands from the directory containing this README.

```bash
npm ci --ignore-scripts
npx hexo server
```

Open `http://localhost:4000/`. To generate a static copy without publishing, run `npx hexo generate`. The project pins its dependencies in [package-lock.json](package-lock.json).
