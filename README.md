# APIMart Batch Image Tool

一个单文件 APIMart 批量出图工具。直接在浏览器中使用，支持多提示词窗口、参考图、批量提交、任务轮询、历史记录和图片处理标记。

## 在线使用

部署到 GitHub Pages 后，打开仓库 Pages 地址即可使用。

## 功能

- 支持 `gpt-image-2` 和 `gpt-image-2-official`
- 单窗口批量出图，多窗口并行出图
- 每个窗口独立配置张数、比例、分辨率、prompt 和参考图
- 参考图支持点击上传、拖拽和复制粘贴
- 支持批量轮询、超时后继续查询、历史复查
- 支持余额查询、费用估算、单张处理和批量处理标记

## 隐私和安全

- 本项目是纯静态前端，没有后端服务。
- API Key 保存在当前浏览器的 `localStorage`，不会提交到本仓库，也不会由本项目上传到第三方服务器。
- 请求会从你的浏览器直接发送到 `https://api.apimart.ai/v1`。
- 不要在公开截图、Issue 或提交记录中暴露自己的 API Key。

## 本地使用

直接用浏览器打开 `index.html`。

## 维护

维护说明见 [MAINTENANCE.md](MAINTENANCE.md)。

