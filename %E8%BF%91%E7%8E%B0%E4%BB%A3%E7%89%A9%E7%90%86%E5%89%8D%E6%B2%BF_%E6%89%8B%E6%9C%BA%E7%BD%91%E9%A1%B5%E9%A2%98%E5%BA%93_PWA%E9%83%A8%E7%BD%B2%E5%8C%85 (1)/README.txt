# 近现代物理前沿交互式题库（PWA）

## 文件说明
- `index.html`：题库网页（80题）
- `manifest.webmanifest`：安装到主屏幕所需配置
- `sw.js`：缓存网页资源，首次联网打开后支持离线访问
- `icon.svg`：网页图标

## 发布为在线网页
将本文件夹内的全部文件上传到任意支持 HTTPS 的静态网站托管服务（例如 GitHub Pages、Netlify 或 Cloudflare Pages）。
发布后使用 HTTPS 网址访问即可。

## iPhone / iPad 添加到主屏幕
1. 用 Safari 打开发布后的 HTTPS 网址。
2. 点击“分享”按钮。
3. 选择“添加到主屏幕”。
4. 之后可从主屏幕像 App 一样打开。

## 数据说明
答题记录保存在当前设备、当前浏览器的本地存储中。不同设备之间不会自动同步；清理 Safari 网站数据也可能清除记录。
