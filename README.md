# Portfolio (作品集站)

纯 HTML + Markdown 的硕士申请作品集站，可一键部署到 GitHub Pages。

## 结构

```
portfolio/
├── index.html        # 站点外壳：左侧大纲导航 + 右侧内容区 + 自动目录（锚点跳转）
├── posts/
│   ├── about.md      # 关于我
│   ├── papers.md     # 论文（链到 assets/ 下的 PDF）
│   ├── videos.md     # 视频（嵌入 YouTube）
│   └── projects.md   # 交互项目（iframe 嵌入 Render 面板）
└── assets/           # 放 PDF、图片（自建）
```

## 本地预览

```bash
cd portfolio
python -m http.server 8080
# 打开 http://127.0.0.1:8080/
```

## 部署到 GitHub Pages

1. 在 GitHub 新建仓库，把 `portfolio/` 里的内容推到仓库（`index.html` 在根目录）。
2. 仓库 Settings → Pages → Source 选 **Deploy from a branch**，分支 `main`，目录 `/ (root)`。
3. 等一两分钟，访问 `https://<你的用户名>.github.io/<仓库名>/`。

国内 push 到 GitHub 慢时，可先在 Gitee 建镜像仓库再同步 GitHub，或用 `gh` CLI 直推。

## 上线前要改的地方（搜索 TODO / YOURNAME）

- `index.html`：标题、`Your Name`、侧边栏署名。
- `posts/*.md`：所有 `TODO` 占位；`projects.md` 里的 `negotiation-lab.onrender.com` 换成你的真实 Render 地址。
- 论文 PDF 放进 `assets/`，改 `papers.md` 里的 `href`。
