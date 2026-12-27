# ALQQ 2.1.14 Windows 桌面版

2026 年 12 月 20 日发布，适用于 Windows 10 19041 或更高版本及 Windows 11 x64。

[官网下载](https://www.alqq.cn/download/desktop) · [GitHub Release](https://github.com/zhuixin8/meiti-ai/releases/tag/v2.1.14)

## 本版更新

- 修复 Windows 系统托盘初始化失败可能导致的启动异常，改进启动诊断。
- 改进发布执行器轮询及结果回传在暂时性网络故障后的恢复。回执丢失时优先查询原提交结果，避免重复发布。
- 整合 2.1.13 已发布的正文快照和发布设置修复。

此后，2.1.14 官网版的签名热更新补充了 B 站私密投稿和状态回查修复。已安装的官网版可通过客户端接收对应热更新。

## 安装与升级

先保存稿件并等待运行中的任务结束，再从官网或 GitHub 下载 `ALQQ_2.1.14_x64-setup.exe`。旧版用户可覆盖安装并保留用户数据。启动需要 WebView2 Runtime，缺少时请保持联网以完成安装。

本次正式安装包已验证全新安装、覆盖升级、引擎加载和账号登录。Microsoft Store 用户通过商店更新。

## 文件校验

官网与 GitHub 的安装包及更新器签名对应同一份发行产物。手动安装下载 `.exe` 即可，`.sig` 供 ALQQ 更新器验签。

| 发行文件 | 字节数 | SHA-256 |
| --- | ---: | --- |
| `ALQQ_2.1.14_x64-setup.exe` | 224175543 | `58319aa46b2977314415eec01f9fdbea5912001821fae81724e79a806609d94a` |
| `ALQQ_2.1.14_x64-setup.exe.sig` | 464 | `87baa2d79a68cef68d562aa1026454c4f184bf8bf2d564fb4fb0805ff052cd63` |

```powershell
Get-FileHash .\ALQQ_2.1.14_x64-setup.exe -Algorithm SHA256
```

[历版校验值](SHA256SUMS.txt) · [开发进度](DEVELOPMENT.md)
