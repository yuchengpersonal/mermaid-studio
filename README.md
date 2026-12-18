# Mermaid Studio

一个轻量的 Mermaid 图表编辑与渲染工作台。整个应用是一个 HTML 文件：左侧编辑 Mermaid 源码，右侧实时预览，可导出 SVG、2× PNG 或 `.mmd` 源文件。

> Mermaid Studio is a single-file, browser-based Mermaid diagram editor with live preview, zoom/pan, local history and SVG/PNG/MMD export.

![Mermaid Studio 编辑界面](screenshot.png)

## 使用

直接双击打开 `index.html`，或在本目录启动一个本地静态服务器：

```bash
python3 -m http.server 8000
# 然后访问 http://127.0.0.1:8000/
```

Mermaid 引擎固定为 **11.16.1**，页面首次打开时会从 jsDelivr 加载，失败时回退到 unpkg。**渲染 Mermaid 需要网络连接**；加载后可正常编辑和导出。如果需要完全离线使用，可以把 Mermaid 的脚本保存到仓库并通过相对路径引用（同时保留其 MIT 许可证）。

## 功能

- 实时 Mermaid 预览，可切换自动渲染、手动渲染
- 流程图、时序图、类图、状态图、ER 图、甘特图等常用模板
- 画布缩放、平移、居中适配和全屏预览
- 解析错误定位、错误信息和错误内容复制
- 导出 SVG（矢量）、PNG（2× 清晰度）和 `.mmd` 源文件，也可打开已有 `.mmd` 文件
- 浅色 / 深色界面，跟随系统
- 本地历史版本：停止编辑约 4.5 秒后自动保存快照
- 清理空白、Tab 缩进、复制文本等编辑辅助

## 隐私

编辑内容、图表和本地历史都保存在当前浏览器的 localStorage 中，不会发送到应用自己的服务器。页面加载 Mermaid 时浏览器会连接 jsDelivr / unpkg CDN。处理敏感图表时请考虑这一点。

## 目录

```text
index.html                 应用本体（HTML + CSS + JavaScript）
screenshot.png             README 截图
THIRD_PARTY_NOTICES.md     第三方组件许可说明
licenses/                  第三方许可证文本
```

无构建步骤、无服务端依赖。

## 许可证

[MIT](LICENSE) © 2026 yuchengpersonal。Mermaid 由其作者以 MIT 许可证发布，详见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
