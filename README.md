# ZeroHop

**全平台无服务器 P2P 流式大文件传输 · 跨端剪贴板 · 零中转投屏 · 阅后即焚协作室（Windows / macOS / Linux 原生桌面 · Web / PWA · Chrome / Edge / Firefox 扩展 · Android）**

> 本仓库仅用于托管 ZeroHop **全平台官方编译客户端、浏览器扩展安装包、版本校验摘要（SHA-256）及问题反馈**，不包含源代码。

---

## 官方下载与入口

| 平台 / 页面 | 下载 / 访问方式 |
| :--- | :--- |
| **官网介绍页（中英双语）** | https://dingzhibo.github.io/zerohop/home.html |
| **Web / PWA 网页版** | https://dingzhibo.github.io/zerohop/ |
| **Windows 原生桌面客户端（NSIS 安装包）** | [直接下载最新版 ZeroHop-windows-x64-setup.exe](https://github.com/dingzhibo/zerohop/releases/latest/download/ZeroHop-windows-x64-setup.exe) |
| **macOS 原生桌面客户端（Apple Silicon）** | [直接下载最新版 ZeroHop-macos-aarch64.dmg](https://github.com/dingzhibo/zerohop/releases/latest/download/ZeroHop-macos-aarch64.dmg) |
| **Linux 原生桌面客户端（AppImage）** | [直接下载最新版 ZeroHop-linux-x64.AppImage](https://github.com/dingzhibo/zerohop/releases/latest/download/ZeroHop-linux-x64.AppImage) |
| **Android 原生客户端（正式签名 APK）** | [直接下载最新版 ZeroHop-android.apk](https://github.com/dingzhibo/zerohop/releases/latest/download/ZeroHop-android.apk) |
| **Chrome / Edge 浏览器扩展（MV3 ZIP）** | [直接下载最新版 ZeroHop-chrome-edge-extension.zip](https://github.com/dingzhibo/zerohop/releases/latest/download/ZeroHop-chrome-edge-extension.zip) |
| **Firefox 火狐浏览器扩展（MV3 XPI）** | [直接下载最新版 ZeroHop-firefox-extension.xpi](https://github.com/dingzhibo/zerohop/releases/latest/download/ZeroHop-firefox-extension.xpi) |
| **全部历史版本与 SHA-256 摘要** | https://github.com/dingzhibo/zerohop/releases |
| **隐私政策 / 用户协议** | [隐私政策](https://dingzhibo.github.io/zerohop/privacy.html) · [用户协议](https://dingzhibo.github.io/zerohop/terms.html) · [Privacy (EN)](https://dingzhibo.github.io/zerohop/privacy-en.html) · [Terms (EN)](https://dingzhibo.github.io/zerohop/terms-en.html) |

---

## 核心特性（v4.1.0 全 6 端矩阵：桌面三端 + Android + Chrome/Edge/Firefox 扩展）

- **Tauri v2 超轻原生桌面客户端（Windows / macOS / Linux · 仅 ~8 MB，v4.0 旗舰压轴）**：
  - **系统托盘静默常驻**：关闭窗口自动最小化驻留托盘保持同网雷达与常用设备在线，随时接听手机直发的文件。
  - **零保存弹窗 10GB+ 随机流写磁盘**：原生 Rust 随机写引擎直落 `Downloads/ZeroHop/`（保留目录树与自动重名去重），接收完支持一键打开文件或定位目录。
  - **Windows 右键「发送到 → ZeroHop」& 单实例唤起**：设置内免管理员一键安装右键发送快捷方式，资源管理器选中大文件右键直发（Rust 懒切片零内存溢出）。
- **P2P 零中转高清屏幕投屏 · 房间二次口令锁 · 剪贴板 2.0（v3.2 旗舰升级）**：
  - **1v1 / 多人零中转高清屏幕共享与无线投屏**：复用当前 DTLS-SRTP 加密 P2P 链路直推电脑屏幕/窗口（支持 720p 60fps / 1080p / 2K 与系统音频），观看端支持全屏、画中画（PiP）与一键截屏保存，手机/iPad 秒变无线副屏或临时演示屏。
  - **房间端到端二次口令锁（PBKDF2-SHA256 + HMAC）**：创建房间可选设密码（绝不写入二维码、绝不发往信令服务器），对端接入后走 100,000 轮 PBKDF2 挑战应答门禁，未通过前拦截全部文件/剪贴板/白板通道，连续输错 5 次自动断开防爆破。
  - **跨端剪贴板 2.0**：支持关键字实时搜索与类型筛选（全部 / 文本 / 代码 / 截图）、**双向即焚清空**（一键同时销毁双方内存记录）以及 **单条文本一键转二维码** 给第三台设备扫码带走。
- **商业级 UI/UX · 批次折叠 · 富媒体预览 · `⌘K` 全局命令面板（v3.1 重塑升级）**：
  - **标准 / 极客双视图分层**：默认极简清爽商业卡片（展示速率、进度、ETA 与一键核验徽章），随时一键切换极客详情视图查看 64 格分块位图、分块计数与完整 SHA-256 摘要。
  - **多文件 / 文件夹批次折叠卡片**：单次发送多张照片或整个目录自动聚合成 1 张总进度卡（含批量暂停/继续与一键流式打包 ZIP），点击展开单文件明细，告别刷屏。
  - **内置富媒体 Quick Look 预览器**：收到的多张图片支持 **左右方向键/按钮画廊灯箱浏览**，视频（MP4/WebM/MOV）与音频（MP3/M4A/WAV）支持 **原地流式播放**，JSON/Markdown/代码支持 **自动格式化速览与复制**。
  - **`Cmd / Ctrl + K` 全局命令面板 & 可视化断点续传管理器**：键盘秒搜在线附近/常用设备一键直连、快速切换主题/语言/隐身/极客视图、清理 OPFS 缓存；支持在传输页直接查看与逐条管理本机未完成的断点续传记录。
- **同 Wi-Fi 自动附近雷达 · 文件优先直传 · 我的常用设备跨网免扫码（v3.0 旗舰升级）**：
  - **零扫码附近雷达（Nearby Radar）**：打开网页、Android 客户端或浏览器扩展 0.3 秒内，同一局域网设备自动浮现在动态脉冲雷达上（IPv4 精确 + IPv6 `/64` 前缀单向 SHA-256 匿名哈希，零明文 IP 留存），支持**直接把文件拖到设备头像上秒发**、AirDrop 风格接收弹窗、一键隐身模式与自定义群组暗语。
  - **「先拖文件，再给码」文件优先首页**：无需先建房，直接把文件或整个文件夹拖到首页即刻自动生成微信安全二维码（`?room=`）与 6 位口令，对端扫完或点头像接通瞬间自动开始流式发送。
  - **「我的常用设备」跨网免扫码直连**：在 DTLS 加密通道内交换随机 256-bit 密钥并仅存于双方本机（零注册账号、零云端数据库），下次即使手机 5G + 电脑公司网也能直接看见对方 **🟢 在线**，发起直连采用 `HMAC-SHA256` 验签并支持按设备开启免确认秒连。
- **全端生态与 AirDrop 级丝滑交互（0 字节云端文件流量中转）**：
  - **Web / PWA（微信扫一扫全面优化）**：邀请二维码采用微信安全的 `?room=` 参数，微信扫一扫后按顶部右上角引导在系统默认浏览器打开 **100% 保留房间码不丢失**；微信内置浏览器收到图片时自动内联预览，支持 **长按图片直接保存到手机相册**；同时支持原生硬件加速摄像头扫码、**从相册选图识别二维码**、完整中英双语切换、首屏动态拆包秒开与纯离线 / 局域网 Base45 压缩二维码免服务器建连；支持全屏任意处拖放直传、全局 `Ctrl+V` 粘贴截图/文件极速推送、跨端截图一键复制进系统剪贴板、2~6 人房间定向单发/广播、受信任设备自动接收、图片灯箱预览及 OPFS 续传缓存一键清理；内置双语官网介绍页（`home.html`）与零 JS 严格 CSP 隐私政策/用户协议页。
  - **Chrome / Edge / Firefox MV3 扩展**：内置持久化 P2P 侧边栏（Chrome/Edge `sidePanel` + Firefox `sidebar_action` 原生双适配，切标签不断连），接入 `/nearby` 同网雷达（手机打开雷达可直接秒连电脑浏览器），侧边栏二维码同样采用 `?room=` 微信安全链接，支持任意网页右键推送选中文字、链接与图片，以及 **一键截屏当前可见网页直推手机（`Alt + Shift + C`）**。
  - **Android 原生客户端（正式签名 + Deep Link）**：支持 `zerohop://room/XXXXXX` **Deep Link 一键唤起进房**；专属品牌图标、全面屏 Safe-Area 适配与启动屏；接入系统分享菜单流式分片直发，大文件传输期间启用 **前台服务通知栏保活进度条**；内置 **SHA-256 强制校验的应用内覆盖更新**；接收文件及整个文件夹按子目录树原生直落 `Downloads/ZeroHop/`，并支持接收完成 **一键调用系统应用打开文件**。
- **突破浏览器内存上限的 10GB+ 流式传输与文件夹直传**：发送端 `File.slice()` + `bufferedAmountLowThreshold` 严格背压流控；接收端在桌面 Chrome/Edge 直写磁盘目录树，Safari / Firefox 自动走 OPFS Dedicated Worker 随机直写，移动端原生直写下载目录。
- **自研二进制协议 + 断点续传 + 双层完整性校验**：28B 8 字节对齐二进制帧、多 DataChannel 无序并发消除队头阻塞、BitSet 位图 RLE 断点续传、CRC32 + 4 MiB 块哈希坏块定点修复与 `sha256sum` 一致的流式 SHA-256 校验。
- **DTLS + SAS 防中间人核验 & 受信任设备簿**：基于双方 DTLS 证书指纹派生 4 位 Emoji + 6 位数字短码，支持严格门禁模式与本地记住已核验设备。
- **2~6 人阅后即焚 CRDT 协作室（v2.4 白板进阶）**：基于 Yjs Full-Mesh 纯 P2P 同步，支持 **Markdown 实时分栏预览**、**带行号代码协同模式**、**多人实时光标感知**、**P2P 协同矢量白板（画笔 / 荧光笔 / 直线 / 箭头 / 矩形、个人独立撤回/重做、拖拽贴入截图底图多人实时圈画、一键复制合成标注图或导出 PNG）** 以及**房主一键锁房**，关页即焚。
- **极客连接诊断、纯内存满速测速 & 自动 ICE 重连（v2.3 进阶）**：支持 2~6 人房间按设备切换诊断视图，实时查看网络拓扑（LAN / 公网 P2P / Relay / 对称 NAT 提示）、吞吐曲线、RTT、SCTP 缓冲区水位、64 格位图与 DTLS 加密套件；内置 **Wi-Fi / 5G 切网自动 ICE Restart 重协商** 与 **32 MB 纯内存零落盘多通道 P2P 满速压测**，支持配置自有 TURN 并一键导出脱敏 JSON 诊断报告。

---

## 浏览器扩展快捷键与安装指引

| 快捷键 | 功能 |
| :--- | :--- |
| `Alt + Shift + Z` | 打开 / 唤起 ZeroHop 持久 P2P 侧边栏 |
| `Alt + Shift + S` | 一键推送当前网页链接到已直连设备 |
| `Alt + Shift + C` | 一键截屏当前可见网页并直推到已直连设备 |

**Chrome / Edge 安装步骤**：
1. 下载最新 [ZeroHop-chrome-edge-extension.zip](https://github.com/dingzhibo/zerohop/releases/latest/download/ZeroHop-chrome-edge-extension.zip) 并解压到本地文件夹；
2. 打开 `chrome://extensions` 或 `edge://extensions`，开启右上角 **「开发者模式」**；
3. 点击 **「加载已解压的扩展程序」**，选择刚刚解压的文件夹即可完成安装。

**Firefox 火狐安装步骤**：
1. 下载最新 [ZeroHop-firefox-extension.xpi](https://github.com/dingzhibo/zerohop/releases/latest/download/ZeroHop-firefox-extension.xpi)；
2. 打开 `about:debugging#/runtime/this-firefox` → 点击 **「临时载入附加组件」** 选中 `.xpi` 即可立即体验（或在 Firefox Developer Edition 中永久安装；若配置 Mozilla AMO 签名后普通版 Firefox 可直接拖入永久安装）。

> 提示：可在 [Releases](https://github.com/dingzhibo/zerohop/releases) 页面核对全部 `.sha256` 校验安装包完整性。

---

Copyright © 2026 dingzhibo. All Rights Reserved.
