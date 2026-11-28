# The Last Boring Slide

从 Claude Web Artifact 导出的交互式 3D 演示文稿（Three.js r187，零后端、零构建依赖，内嵌字体与程序化 3D 场景）。以一张看似平淡无奇的默认幻灯片开场，随后自我重写并展开关于 AI 未来与智能爆炸（Intelligence Explosion）的沉浸式 3D 演示。

- **原始作者**：Nikita（X: `@fluxxrider`）
- **原始帖子**：https://x.com/fluxxrider/status/2125622238481371372
- **Claude Artifact**：https://claude.ai/artifact/Cy2d8Vn63CnzCtonA1LSah
- **原始提示词**：见 [prompt.md](prompt.md)

## 文件结构

- `index.html`：干净的页面骨架
- `style.css`：全屏画布、演讲者备注（`.notes`）、概览网格（`.over`）与帮助层样式
- `fonts.js`：内嵌的 `window.__FONTS`（Geist / GeistMono woff2 base64 数据）
- `app.js`：Three.js r187 引擎与完整演示逻辑
- `prompt.md`：原始提示词与原帖归档

## 交互快捷键

- `ArrowLeft` / `ArrowRight`（或方向键）：切换幻灯片 / 步进动画
- `A`：自动播放
- `F`：全屏切换

## 本地运行

直接用现代浏览器打开 `index.html`，或通过任意静态文件服务器访问（如 `npx serve .` / `python -m http.server`）。

## 导出整理说明

从 Claude Artifact 导出的原始单文件 HTML 已按仓库规范拆分为物理独立的 `index.html`、`style.css`、`fonts.js` 与 `app.js`，并移除了 Claude Artifact 外壳样式头与冗余内联包装。
