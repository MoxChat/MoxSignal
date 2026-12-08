# MoxSignal 构建信息

| 项目 | 内容 |
| --- | --- |
| 包版本 | `1.3.1` |
| 服务源码修订 | [992f1cb6](https://github.com/ponzS/MoxSignal/commit/992f1cb60f9cc02d280595bb83fbb5a6bf1fbe9c) |
| 构建开始时间（UTC） | `2026-12-08T16:05:38Z` |
| 工作区构建入口 | [scripts/github-build.sh](https://github.com/ponzS/MoxWorkSpace/blob/ff2cce1ab6b9caee98c7cc015bfb5382f71d2d0d/scripts/github-build.sh) |
| 工具链 | Go `1.26.5`、LazyCat CLI `2.0.9` |
| 二进制构建参数 | `CGO_ENABLED=0`、`-trimpath`、`-ldflags='-s -w'` |
| 目标平台 | Linux、macOS、Windows，均提供 amd64 和 arm64 |
| 懒猫 LPK v2 | `moxsignal.lpk`，内含同批次的 Linux amd64 和 arm64 二进制 |
| LPK 端口 | HTTP 和 WebSocket 使用 `8982/TCP`，SFU 媒体使用 `8982/UDP` |

更新 SFU 发送队列的并发处理，并在参与者离开时停止向其转发媒体。

本次构建更新服务状态页和 LPK 的纯黑底图标。同时包含 Party 网页的键盘与消息滚动修正。

为固定下载版本，请使用本发布仓库的提交 SHA。服务源码修订用于追踪构建来源。校验摘要见 [SHA256SUMS](./SHA256SUMS)。
