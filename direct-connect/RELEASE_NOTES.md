# EhViewer 直连改版

在 [ZhanZiyuan/EhViewer](https://github.com/ZhanZiyuan/EhViewer) v1.15.17（`3f57a4c`）基础上加入直连：内置 Hosts、Cloudflare 域前置、去掉 TLS SNI，并由 `direct-connect/` 里的补丁在构建时应用。

## 直连做了什么

- **内置 Hosts**：ExHentai 源站、GitHub 更新接口等走内置地址表，绕开被污染的公共 DNS。
- **Cloudflare 域前置**：E-Hentai 系域名改用 `<域名>.cdn.cloudflare.net` 解析，站点名被污染时仍能连上 Cloudflare 边缘节点。
- **去 SNI**：对域前置域名把 TLS 对端名换成解析出的 IP，握手不再发送 SNI；证书仍按 URL 主机名校验，HTTPS 不受影响。
- **忽略系统代理并跳过 Cronet**：DNS 覆盖与 SNI 替换只在 OkHttp 引擎生效，所以开启后使用 `Proxy.NO_PROXY`、不启用 Cronet/QUIC。

开关在 **设置 → 高级 → 直连**（默认开启），切换后需要重启应用生效。

## 下载

| APK | 包名 | 说明 |
| --- | --- | --- |
| `EhViewer-<version>-arm64-v8a-debug.apk` | `moe.tarsin.ehviewer.debug` | 可与官方版共存，首次试用选这个 |
| `EhViewer-<version>-arm64-v8a-release.apk` | `moe.tarsin.ehviewer` | 混淆后的release，**需先卸载官方版**（签名不同，无法覆盖安装） |

两个包都用 debug 签名，不能与官方版互相升级。

## 直连怎么用

安装后打开 **设置 → 高级 → 直连**（默认已开启），改动需要重启应用生效。开启后会跳过 Cronet，并忽略系统代理。

## 已知限制

- WebView 页面（登录、标签/站点设置）不走 OkHttp，直连覆盖不到，仍需代理或系统级 DoT。
- 内置 ExHentai 源站 IP 会随站点迁移失效；失效时更新 `EhHosts.kt` 的地址表。
- 构建机的 Windows 需要可用的 WSL（nettle）和 MSVC（Rust host 链接）；本发布由 Ubuntu Actions 构建。

改动细节与复现方式见 [`direct-connect/README.md`](https://github.com/Fengchunye/EhViewer/blob/main/direct-connect/README.md)。
