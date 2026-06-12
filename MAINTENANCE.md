# APIMart 批量出图工具维护记录

## AI 接手先读

这是维护这个工具时最重要的上下文：

- 主文件只有一个：`/mnt/vmshare/apimart_batch.html`。
- 不要移动主文件，用户一直按这个路径使用。
- 当前工具是“提示词窗口”模式，不再有“同一提示词 / 多提示词”双模式。
- 一个窗口即可单 prompt 批量；多个窗口就是并行多 prompt。
- 每个窗口独立配置张数、比例、分辨率、prompt、参考图。
- 参考图支持点击上传、拖拽、复制粘贴；提交时转成 `image_urls`。
- 本地上传/粘贴图片不要持久化到历史或草稿，只能当前页面会话使用。
- 下载状态叫“已处理”，不是严格的“已下载到本地”。
- 跨域图片不能保证强制下载；失败时打开新标签直链并标记已处理。
- 不要再用普通 `<a href="图片URL" download>` 作为跨域下载失败兜底，它会让当前工作页跳转到图片 URL。
- 历史清理只自动清理纯失败，或所有成功图都已处理且没有待查/超时的任务。
- 修改后至少跑本文末尾的 JS 语法检查。

如果只改一个功能，先定位“维护入口”和“常见改动要同步的位置”两节，不要只改单个函数。

## 文件

- 主文件：`/mnt/vmshare/apimart_batch.html`
- 维护说明：`/mnt/vmshare/apimart_batch_README.md`
- 这是一个无依赖单 HTML 工具，直接用 Chrome 打开使用。

## 历史修改依据摘要

之前参考过几份临时截图/记录文件，它们不保证继续存在。结论已经整理在这里：

- APIMart 官网表单在有参考图时，会在提交 JSON 里加入 `image_urls: [...]`；无参考图时不传该字段。
- 官网参考图区域是上传型交互，不是纯 URL 输入；因此当前工具支持点击上传、拖拽上传、复制粘贴图片。
- 参考图限制按官网口径处理：最多 16 张，单张 20MB，总量 256MB，类型 JPEG/PNG/WebP。
- 官网参考图预览是普通缩略图逻辑；当前工具用固定正方形缩略图，`object-fit: cover` 铺满框体。
- APIMart 返回图域名不固定，曾出现 `upload.apib.ai`、`harvest.apib.ai`、`harvest.aishuch.com`。
- `harvest.*` 类域名可能没有 CORS 允许头，导致纯前端无法 `fetch -> blob` 强制下载。
- 不能强制下载时，单张下载打开新标签直链并标记已处理；不要让当前工作页导航到图片 URL。

## 当前交互结构

- 顶部命令栏：生成、继续上次、历史、说明、新建。
- 左侧：提示词窗口列表。一个窗口就是单窗口批量，多个窗口就是并行多窗口。
- 每个提示词窗口独立配置：张数、比例、分辨率、prompt、参考图。
- 右侧：API Key、模型、模型参数、费用估算、余额。
- 底部：结果区、状态、查询待处理任务、下载全部。
- 二级弹窗：历史任务、网页内 README。

## 当前设计决策

- 已取消“同一提示词 / 多提示词”双模式，统一为“提示词窗口”模式。
- 单窗口批量就是以前的同一提示词模式；不要再恢复两套 UI，否则会重新出现参数重复和逻辑分叉。
- 右侧模型参数里的张数、比例、分辨率只保留给旧结构兼容，实际窗口参数以每个提示词窗口为准。
- 结果区只做缩略图预览，点击图片进入大图预览；不要把完整 prompt 直接铺在结果卡片里。
- “已处理”不是严格等同于文件已落盘。它表示用户已经下载成功，或已经打开直链自行保存。历史清理按已处理判断。

## 参考图逻辑

- 参考图字段走 APIMart 的 `image_urls`。
- 没有参考图时不要传 `image_urls`，保持纯文生图 payload。
- 支持点击上传、拖拽上传、复制粘贴图片。
- 支持 JPEG、PNG、WebP。
- 限制：最多 16 张，单张 20MB，总量 256MB。
- 上传/粘贴的本地图片会转为 `data:image`，只用于当前页面会话和本次提交。
- 本地上传图不要完整写入 `localStorage` 或历史记录，容易超限。
- 历史里只保留参考图数量和 URL 型参考图；本地上传图刷新后不再显示缩略图。

关键函数：

- `renderPromptGroups()`：渲染提示词窗口和参考图区。
- `addReferenceFiles()`：处理点击、拖拽、粘贴图片。
- `getPromptGroups()`：生成前收集窗口数据并校验参考图。
- `buildTaskPayload()`：把每个任务的 `prompt/size/resolution/image_urls` 合成提交 payload。

## 数据模型

提示词窗口草稿大致结构：

```js
{
  id,
  prompt,
  count,
  size,
  resolution,
  referenceImages: [
    { id, url, name, size, type, transient }
  ]
}
```

生成时会展开成 `promptItems`：

```js
{
  prompt,
  size,
  resolution,
  referenceUrls,
  referenceImages,
  referenceCount,
  groupIndex,
  copyIndex,
  groupCount
}
```

历史任务大致结构：

```js
{
  id,
  startedAt,
  model,
  promptMode,
  promptGroups,
  promptItems,
  count,
  payload,
  taskIds,
  taskIdToIndex,
  completed,
  failed,
  timeouts
}
```

注意：

- `taskIdToIndex` 是把 API 返回的 task id 绑定回结果卡片和 `promptItems[index]` 的关键。
- 大图预览里的 prompt、参考图、参数都来自 `promptItems[index]`，不要从当前输入框读取。
- 保存任务前会通过 `sanitizeJobForStorage()` 瘦身，避免把本地上传图的 base64 写进 `localStorage`。

## 下载逻辑

APIMart 返回图可能来自不同域名，例如：

- `upload.apib.ai`
- `harvest.apib.ai`
- `harvest.aishuch.com`

有些域名不返回 CORS 允许头。浏览器前端无法对这类图片执行 `fetch -> blob -> a.download` 强制下载，即使页面已经拿到了图片 URL。

当前策略：

- 能 `fetch -> blob` 的图：直接下载，并标记为已处理。
- 不能强制下载的图：单张下载时用 `window.open(url, "_blank")` 打开新标签，并标记为已处理。
- 如果新标签被浏览器拦截，尝试复制 URL 到剪贴板。
- 下载全部时不打开一堆新标签，只标记已处理并写日志。
- 不要再用普通 `<a href="图片URL" download>` 做失败兜底；跨域服务器不配合时可能导致当前工作页跳转到图片 URL，丢失工作区。

关键函数：

- `downloadOne()`
- `openImageUrlFallback()`
- `markDownloaded()`

如果以后要真正强制下载所有域名图片，需要后端或 Worker 代理：

- 前端把图片 URL 发给代理。
- 代理拉取图片。
- 代理返回 `Content-Disposition: attachment`。

纯单 HTML 不能绕过目标图片服务器的 CORS 限制。

## 历史和清理逻辑

历史状态关注四类：

- 成功出图
- 失败
- 查询超时
- 待查询

额外有“已处理”状态：

- 正常下载成功会标记已处理。
- 跨域无法强制下载但已打开直链保存，也标记已处理。
- 历史清理按“已处理/未处理”判断，不再强依赖真实文件下载是否可被 JS 确认。

可清理规则：

- 纯失败任务可清理。
- 所有成功图片都已处理，且没有待查询/超时任务，可清理。
- 存在未处理成功图、待查询、超时任务，不自动清理。

关键函数：

- `getHistorySummary()`
- `renderHistory()`
- `deleteHistoryJobs()`
- `restoreLastDeletedHistory()`

## API 和任务解析

- 提交任务：`POST /images/generations`
- 批量查询：`POST /tasks/batch`
- 单任务查询：`GET /tasks/{task_id}`
- 余额查询：`GET /user/balance`

当前代码用 `extractAllUrls()` 从返回对象里递归找图片 URL，因为 APIMart 不同模型/通道的返回结构不完全一致。

任务结果处理：

- `completed` 且能提取 URL：成功出图，写入 `job.completed`。
- `completed` 但没有 URL：按失败处理。
- 查询超过本轮超时时间：写入 `job.timeouts`，后续可继续查询。
- API 返回失败或未知状态：写入 `job.failed`。

不要把 timeout 当成 API 失败。timeout 表示本轮没有查到终态，任务可能仍在生成。

## 本地存储

数据保存在当前浏览器、当前页面来源下的 `localStorage`。

- `apimart_key`：API Key。
- `apimart_last_image_job`：最近一次任务，用于继续上次。
- `apimart_image_job_history`：历史任务，最多 30 条。
- `apimart_prompt_groups`：提示词窗口草稿。
- `apimart_reference_image_urls`：旧版全局参考图兼容 key。
- `apimart_downloaded_image_urls`：已处理图片 URL 集合。
- `apimart_last_model`、`apimart_prompt_mode`：模型和旧模式兼容。

不要轻易改 key 名，否则旧历史和草稿会丢兼容。

## 不要重复踩的坑

- 不要用普通 `<a href="图片URL" download>` 作为跨域下载失败兜底；它可能把当前工作页导航到图片 URL。
- 不要把上传/粘贴图片的 base64 持久化到历史或草稿；很容易超过浏览器 `localStorage` 限额。
- 不要重新引入“同一提示词模式”作为独立 UI；单窗口已经覆盖这个用法。
- 不要在结果卡片中展示完整 prompt；prompt 可能 1000-2000 字，会破坏结果区。
- 不要让历史自动删除“未处理成功图”或“待查询/超时任务”。
- 不要假设返回图域名固定，已经出现过 `upload.apib.ai`、`harvest.apib.ai`、`harvest.aishuch.com`。
- 不要假设 APIMart 返回结构固定，URL 提取仍需要保留递归策略。

## 维护入口

- 样式：`<style>`，优先看 `:root`、`.prompt-group`、`.reference-*`、`.gallery`、`.history-*`。
- 窗口 UI：`renderPromptGroups()`。
- 模型参数：`buildBasePayload()`。
- 任务提交：`runGeneration()`、`submitTask()`、`buildTaskPayload()`。
- 任务查询：`pollBatch()`、`handleTaskResult()`、`resumeJob()`。
- 图片预览：`openImageModal()`、`copyModalPrompt()`。
- 下载处理：`downloadOne()`。
- 历史清理：`getHistorySummary()`、`renderHistory()`。

## 常见改动要同步的位置

- 改窗口字段：同步 `makePromptGroup()`、`renderPromptGroups()`、`syncPromptGroupFromEvent()`、`getPromptGroups()`、`savePromptGroupDrafts()`。
- 改提交 payload：同步 `buildBasePayload()`、`buildTaskPayload()`、README 的 API 说明。
- 改参考图：同步 `addReferenceFiles()`、`validateReferenceImages()`、`sanitizeJobForStorage()`、大图预览。
- 改下载状态：同步 `markDownloaded()`、`getJobDownloadStats()`、历史标签和清理规则文案。
- 改历史状态：同步 `getJobCounts()`、`getHistorySummary()`、`syncMetricsFromJob()`、`renderHistory()`。

## 修改后检查

至少做一次 JS 语法检查：

```bash
node - <<'NODE'
const fs = require('fs');
const html = fs.readFileSync('/mnt/vmshare/apimart_batch.html', 'utf8');
const scripts = [...html.matchAll(/<script>([\s\S]*?)<\/script>/g)].map(m => m[1]);
for (const script of scripts) new Function(script);
console.log(`parsed ${scripts.length} inline script(s)`);
NODE
```

如果改了 UI，最好再用 Chrome 打开页面手动检查：

- 新建窗口
- 上传/拖拽/粘贴参考图
- 生成
- 查看大图 prompt 和参考图
- 单张下载
- 下载全部
- 历史查看、筛选、删除可清理、撤销删除
