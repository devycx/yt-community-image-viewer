# YouTube 移动端社区图片查看器

一个油猴脚本，把 m.youtube.com 社区帖子的图片变成支持缩放、跨帖浏览和原图安全下载的全屏画廊，且下载不会被 YouTube 的 SPA 路由劫持。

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
