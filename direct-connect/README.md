# 直连改版

本复刻在 [ZhanZiyuan/EhViewer](https://github.com/ZhanZiyuan/EhViewer)（v1.15.17，`3f57a4c`）基础上加入直连能力。所有改动以补丁形式放在本目录，由 `.github/workflows/direct-release.yml` 在构建时应用，因此上游代码保持原样，便于以后 `git merge upstream/main`。

## 补丁

| 文件 | 内容 |
| --- | --- |
| `0001-direct-connect.patch` | 直连功能（9 个文件，+283/−2）：新增 `EhHosts` / `EhDns` / `EhSSLSocketFactory`，在 Ktor 的 OkHttp 引擎上挂 DNS 覆盖与去 SNI，直连时跳过 Cronet，并在「设置 → 高级」加入开关 |
| `0002-native-build-fixes.patch` | 原生构建修复（`native/third-party/CMakeLists.txt`）：libarchive 的 FetchContent 目录名改用 12 位短前缀，避免 Windows `MAX_PATH` 触发 Ninja 的 `build.ninja still dirty` 死循环；WSL 探测改为实际执行一次探针，无可用发行版时自动跳过 nettle（加密压缩包不可用）而不是直接失败 |

两个补丁在 `3f57a4c` 上可用 `git apply` 干净应用。

## 直连原理

1. `EhDns` 先查内置地址表（ExHentai 源站、GitHub 更新接口），E-Hentai 系域名改用 `<域名>.cdn.cloudflare.net` 解析，绕开被污染的公共 DNS。
2. `EhSSLSocketFactory` 对域前置域名把 TLS 对端名换成解析出的 IP，JSSE 因此不发送 SNI；证书校验仍按 URL 主机名进行，不受影响。
3. `EhApplication` 在直连开启时跳过 Cronet——SNI 替换只在 OkHttp 引擎生效。

实测（见仓库 issue/讨论记录）：`SNI=e-hentai.org` 会被连接重置，`SNI=IP` 能完成 TLS 1.3 且证书仍是 `e-hentai.org`。

## 已知限制

- WebView 走系统 DNS：登录页、标签/站点设置页不在直连覆盖范围内。
- 内置 IP 会过期：站点迁移后更新 `EhHosts.kt` 里的地址表。
- 直连开启时忽略系统代理，且不使用 Cronet/QUIC 加速；切换开关需要重启应用。
- 构建机的 Windows 路径需要有可用的 WSL（nettle）与 MSVC（Rust host 链接），否则会出现 `link.exe not found`；CI 在 Ubuntu 上构建，没有这个问题。

## 发布

`Actions → Direct build → Run workflow`，填入 tag（如 `v1.15.17-direct.1`），会构建并发布两个 arm64 APK：

- `EhViewer-<version>-arm64-v8a-debug.apk`：包名 `moe.tarsin.ehviewer.debug`，可与官方版共存；
- `EhViewer-<version>-arm64-v8a-release.apk`：包名 `moe.tarsin.ehviewer`，debug 密钥签名，安装前需卸载官方版。

两者都不使用上游签名密钥，无法与官方版互相覆盖升级。
