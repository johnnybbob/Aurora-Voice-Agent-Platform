# 🔊 Aurora - Voice Agent Platform UI Mockup

这是一个使用 **Tailwind CSS** 和纯 JavaScript 创建的 **Aurora 语音代理平台** 用户界面原型。

该代码是一个完整的、单页的、响应式 UI 模拟，设计灵感来源于现代移动社交和内容平台（如 Notion 嵌入预览，Instagram/TikTok 等的 UI 元素）。

## ✨ 主要功能模拟 (Pure HTML/CSS/JS)

* **响应式布局:** 适配桌面端和移动端。
* **多层级 Overlay/Modal:** 模拟应用内的不同视图（详情页、Call Interface、Reels 播放器、创建向导）。
* **CSS 动画:** 模拟 Call Pulsing、Slide-up Modal Transitions 等效果。
* **玻璃拟态 (Glassmorphism):** 使用 `backdrop-filter: blur()` 实现。
* **模拟数据:** 使用 JavaScript 对象模拟后台数据，实现动态内容填充。

## 🛠️ 技术栈

* HTML5
* Tailwind CSS (通过 CDN 引入)
* JavaScript (纯原生 JS，用于控制 Overlay 视图和模拟数据)
* Google Material Symbols (图标库)

## 🚀 如何运行

1.  将 `index.html` 文件下载到本地。
2.  使用任何现代浏览器（如 Chrome, Firefox, Edge）打开 `index.html`。
3.  由于所有资源（Tailwind, Google Fonts, Tone.js）都通过 CDN 引入，因此无需本地构建步骤。

**注意:** 由于此代码是为 Notion 嵌入预览设计的，所有功能都是前端模拟。