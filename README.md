# Agent Union · touch_anywhere

在手机端聚合多个桌面端 AI agent：扫码配对后，像用 QQ 一样把 Agent 当好友、把项目当群聊，
任务由电脑端真实执行，进度、审批、diff、产物实时回传到手机。

> **本仓只放构建产物，源码不在本仓**（源码在私有仓库）。
> 产物在 **`dist`** 分支；本 `main` 分支只保留这份说明，方便访客找到下载。`main` 不放任何 apk/zip。

## 最新版本

| 产物 | 版本 | 大小 | sha256（前 8） | 下载（`dist` 分支 raw） |
| --- | --- | --- | --- | --- |
| 手机端 APK | 1.9.102 / 138 | 4,165,249 B | `4C3AB788` | [agent-union-mobile-1.9.102.apk](https://raw.githubusercontent.com/zyxkkx/touch_anywhere/dist/dist-mobile/agent-union-mobile-1.9.102.apk) |
| 手机端 APK（稳定别名） | 1.9.102 | 4,165,249 B | `4C3AB788` | [agent-union-mobile-latest.apk](https://raw.githubusercontent.com/zyxkkx/touch_anywhere/dist/dist-mobile/agent-union-mobile-latest.apk) |
| 桥接插件 | 1.3.43 | 384,269 B | `5EE90E4C` | [agent-union-bridge-1.3.43.zip](https://raw.githubusercontent.com/zyxkkx/touch_anywhere/dist/dist-plugins/agent-union-bridge-1.3.43.zip) |
| DSH 插件 | 1.0.6 | 66,394 B | `15A0CCCC` | [agent-union-dsh-1.0.6.zip](https://raw.githubusercontent.com/zyxkkx/touch_anywhere/dist/dist-plugins/agent-union-dsh-1.0.6.zip) |
| 插件市场包 | 1.0.21 | 454,035 B | `3B07BF25` | [agent-union-marketplace.zip](https://raw.githubusercontent.com/zyxkkx/touch_anywhere/dist/dist-plugins/agent-union-marketplace.zip) |

版本与校验和的机器可读副本：`meta/app-version.json`、`meta/releases.json`（同样在 `dist` 分支）。

## 网络提示

**中国大陆网络访问 `raw.githubusercontent.com` 常常不可达**；手机端「检查更新」仍以 Gitea 直链为准：

```
https://git.mainvector.cn/unionadmin/touch-anywhere-dist/raw/branch/main/dist-mobile/agent-union-mobile-1.9.102.apk
```

GitHub 镜像仅供外网 / 开源取用。

## 产物维护方式

`dist` 分支由 `publish-github-dist.mjs` 在每次发版时**滚动覆盖**：只推当前版本的 4 个产物
（+ `latest` 别名 + 元数据 + README），重建成**单个 commit** 强制推送，因此本仓不保留历史版本。
需要旧版本请到 Gitea 产物仓 `unionadmin/touch-anywhere-dist`（保留全部历史归档）。

## 许可

见 [LICENSE](LICENSE)。
