# Agent Union · 构建产物（GitHub 镜像）

本仓 `dist` 分支只存放 **当前发布版本** 的构建产物，作为 [Gitea 主链](https://git.mainvector.cn/unionadmin/touch-anywhere-dist) 之外的第二个公开分发点。

**源码不在这里**：源码在私有仓库，本分支仅含 apk / zip / 元数据 / 本说明。

> ⚠️ **中国大陆网络访问 `raw.githubusercontent.com` 常常不可达。** 手机端「检查更新」仍以 Gitea 直链为准
> （`https://git.mainvector.cn/unionadmin/touch-anywhere-dist/raw/branch/main/...`），GitHub 仅供外网 / 开源取用。

当前版本：APK **1.9.111 / 147** · 市场包 **1.0.30**

## 下载

| 文件 | 版本 | 大小 | sha256（前 8） | 直链 |
| --- | --- | --- | --- | --- |
| `agent-union-mobile-1.9.111.apk` | 1.9.111/147 | 5,178,279 B | `5C671530` | [raw](https://raw.githubusercontent.com/zyxkkx/touch_anywhere/dist/dist-mobile/agent-union-mobile-1.9.111.apk) |
| `agent-union-bridge-1.4.3.zip` | 1.4.3 | 428,127 B | `5E072244` | [raw](https://raw.githubusercontent.com/zyxkkx/touch_anywhere/dist/dist-plugins/agent-union-bridge-1.4.3.zip) |
| `agent-union-dsh-1.0.7.zip` | 1.0.7 | 66,672 B | `DF34CC0B` | [raw](https://raw.githubusercontent.com/zyxkkx/touch_anywhere/dist/dist-plugins/agent-union-dsh-1.0.7.zip) |
| `agent-union-marketplace.zip` | 1.0.30 | 498,250 B | `776F3F52` | [raw](https://raw.githubusercontent.com/zyxkkx/touch_anywhere/dist/dist-plugins/agent-union-marketplace.zip) |
| `agent-union-mobile-latest.apk` | 1.9.111（稳定别名） | 5,178,279 B | `5C671530` | [raw](https://raw.githubusercontent.com/zyxkkx/touch_anywhere/dist/dist-mobile/agent-union-mobile-latest.apk) |

`meta/` 下是 `app-version.json` 与 `releases.json` 的原样副本，便于第三方解析版本与校验和。

完整 sha256：

```
5C6715305BE1CD92C378A8B62D9788163A1B79B5B072C6ABEA3A5AE2B51BC6C4  dist-mobile/agent-union-mobile-1.9.111.apk
5E07224466DD40DD0D699ACD83901E1C35B1C3835BBF454BF3F11579B3533F66  dist-plugins/agent-union-bridge-1.4.3.zip
DF34CC0B2673AB63507947B46FA5E0D9791B10B87436933DEE54D710F2D5233D  dist-plugins/agent-union-dsh-1.0.7.zip
776F3F5206818DE1281EFC261C0BD45268A73B26953D4C21ADEEE56D1226AAA3  dist-plugins/agent-union-marketplace.zip
5C6715305BE1CD92C378A8B62D9788163A1B79B5B072C6ABEA3A5AE2B51BC6C4  dist-mobile/agent-union-mobile-latest.apk
```
