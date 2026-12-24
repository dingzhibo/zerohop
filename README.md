# ZeroHop

**全平台无服务器 P2P 流式大文件传输 · 跨端剪贴板 · 阅后即焚临时协作室**

> 本仓库仅用于托管 ZeroHop **官方在线应用发布说明、版本校验摘要与问题反馈**，不包含源代码。

---

## 官方入口

| 平台 | 访问方式 |
| :--- | :--- |
| **Web / PWA 网页版** | https://dingzhibo.github.io/zerohop/ |
| **问题反馈与建议** | https://github.com/dingzhibo/zerohop/issues |

---

## 核心特性（v1.0）

- **零中转真直连，不经网盘限速**：免注册登录，文件数据 100% 走 WebRTC DataChannel 点对点直传，0 字节经过服务器中转。同 Wi-Fi 自动走千兆局域网直连，跨城异地发 6 位口令或邀请链接即可公网 P2P 直连。
- **纯离线 / 零服务器二维码建连**：基于自研 Compact SDP + Deflate + Base45 编解码，局域网内可压缩至单张二维码，彻底断外网也能双机互扫直连。
- **突破浏览器内存上限的 10GB+ 流式传输**：发送端采用 `File.slice()` + `bufferedAmountLowThreshold` 严格背压流控；接收端在桌面 Chrome/Edge 直写本地磁盘（支持整个文件夹目录树），在 Safari / iOS / Firefox 自动切入 OPFS Worker 磁盘随机写，低内存稳定传输。
- **断点续传与双层完整性校验**：多 DataChannel 并发消除队头阻塞，支持接收位图持久化与断线精准续传、每帧 CRC32 与 4 MB 块级坏块定点修复，以及与 `sha256sum` 一致的流式 SHA-256 校验。
- **端到端防中间人安全核验（DTLS + SAS）**：直接基于活跃 DTLS 证书指纹派生 4 位 Emoji + 6 位数字安全短码，默认丝滑直传并支持按需开启严格门禁模式。
- **跨端实时剪贴板 & 2~6 人阅后即焚协作室**：支持文本、代码片段、截图一键互推；支持 2~6 人扫码进同一房间，基于 Yjs CRDT 实现无中心共享便签多人协同编辑，关闭页面即刻销毁。
- **极客连接诊断 & BYO TURN**：随时展开实时网络拓扑（LAN / 公网 P2P / Relay / 对称 NAT 提示）、实时吞吐曲线、RTT、多通道背压水位与分块位图矩阵，支持配置自有 TURN 服务器并一键测试连通性。

---

Copyright © 2026 dingzhibo. All Rights Reserved.
