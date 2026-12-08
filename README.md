# lili123-CPU.dev

一个手搓的深色霓虹科技风个人博客，纯静态、零依赖、零构建步骤，托管在 GitHub Pages。

## 结构

```
.
├── index.html               # 首页：Hero / 文章 / 技术栈 / 项目
├── posts/
│   ├── css-theme-system.html
│   ├── scroll-animation.html
│   └── web-performance.html
├── assets/
│   ├── css/style.css        # 全部样式（含文章排版）
│   └── js/main.js           # 滚动进度 / 入场动画 / 打字机 / 移动端菜单
├── .nojekyll                # 让 Pages 原样输出静态文件
└── README.md
```

## 本地预览

任选其一：

```bash
# Python
python -m http.server 8080

# Node
npx serve .
```

然后打开 <http://localhost:8080>。

## 改成自己的内容

1. **作者名**：全局搜索 `lili123-CPU` 并替换成你的用户名。
2. **文章**：复制 `posts/` 下任意一个文件，改标题和正文，再在 `index.html`
   的「最新文章」区块加一张卡片即可。
3. **配色**：所有颜色都在 `assets/css/style.css` 顶部的 `:root` 里，
   改 `--cyan` / `--violet` 就能换掉整套霓虹色。
4. **技术栈与项目**：直接改 `index.html` 里 `#stack` 和 `#work` 两节。

## 部署

本站已通过 GitHub Pages 从 `main` 分支根目录发布。
推送新的提交后，Pages 会自动重新构建，通常 30 秒内生效。

```bash
git add .
git commit -m "update content"
git push
```

## License

MIT
