# YouTube Mobile Community Image Viewer

A userscript that turns m.youtube.com community post images into a full-screen mobile gallery with zoom, cross-post browsing and original downloads that YouTube's SPA router cannot hijack.

```mermaid
flowchart LR
  YT[m.youtube.com 页面] -->|document-start 注入| S[油猴脚本]
  S --> OBS[MutationObserver<br/>跨帖增量收集图片]
  OBS --> G[全屏画廊<br/>FLIP 动画 / 手势 / 缩略图条]
  G --> D[长按或 ⬇ Original]
  D --> F[ggpht URL 改 =s0 → octet-stream blob]
  F --> IF[隐藏 iframe 触发下载<br/>绕过 SPA 路由劫持]
  G --> LS[(localStorage 偏好)]
```
