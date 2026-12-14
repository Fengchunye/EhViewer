<p align="right">
  <strong>English</strong>
  <span> | </span>
  <a href="/docs/README/zh-cn.md">
  简体中文
  </a>
  <span> | </span>
  <a href="/docs/README/zh-tw.md">
  正體中文
  </a>
  <span> | </span>
  <a href="/docs/README/ja.md">
  日本語
  </a>
</p>

<h1 align="center">
  <img src="https://github.com/FooIbar/EhViewer-art/blob/master/launcher_icon-web.svg" width="200" alt="EhViewer">
  <br>EhViewer<br>
</h1>

<p align="center">
  <a href="https://github.com/Fengchunye/EhViewer/actions/workflows/direct-release.yml">
    <img src="https://github.com/Fengchunye/EhViewer/actions/workflows/direct-release.yml/badge.svg" alt="Direct build">
  </a>
  <a href="https://github.com/ZhanZiyuan/EhViewer/blob/main/LICENSE">
    <img src="https://img.shields.io/github/license/ZhanZiyuan/EhViewer" alt="LICENSE">
  </a>
  <a href="https://www.codefactor.io/repository/github/FooIbar/EhViewer">
    <img src="https://www.codefactor.io/repository/github/FooIbar/EhViewer/badge" alt="CodeFactor">
  </a>
  <a href="https://github.com/Fengchunye/EhViewer/releases">
    <img src="https://img.shields.io/github/v/release/Fengchunye/EhViewer" alt="Release">
  </a>
  <a href="https://github.com/Fengchunye/EhViewer/issues">
    <img src="https://img.shields.io/github/issues/Fengchunye/EhViewer" alt="Issues">
  </a>
</p>

> [!NOTE]
> **Direct-connection fork.** This repository is [ZhanZiyuan/EhViewer](https://github.com/ZhanZiyuan/EhViewer)
> `3f57a4c` (v1.15.17) plus a direct-connection mode ported from
> [UjuiUjuMandan/EhViewer](https://github.com/UjuiUjuMandan/EhViewer)'s anti-DPI patch: built-in host
> addresses, Cloudflare-fronted resolution and no TLS SNI, so E-Hentai / ExHentai (and the GitHub
> update check) work without a system proxy. The upstream sources stay untouched — every change lives
> in [`direct-connect/`](direct-connect/README.md) and is applied by the
> [`Direct build`](.github/workflows/direct-release.yml) workflow at build time.
>
> **直连版。** 本仓库在上游 v1.15.17（`3f57a4c`）基础上加入直连：内置 Hosts、Cloudflare 域前置、去掉
> TLS SNI，E-Hentai / ExHentai 与 GitHub 更新检查无需系统代理。上游源码保持原样，改动都在
> [`direct-connect/`](direct-connect/README.md) 里，由 `Direct build` 工作流在构建时应用。

<div align="center">
  <h3>
    <a href="#description">
    Description
    </a>
    <span> | </span>
    <a href="#download">
    Download
    </a>
    <span> | </span>
    <a href="#direct-connection">
    Direct connection
    </a>
    <span> | </span>
    <a href="#documentation">
    Documentation
    </a>
    <span> | </span>
    <a href="#screenshot">
    Screenshot
    </a>
    <span> | </span>
    <a href="#thanks">
    Thanks
    </a>
    <span> | </span>
    <a href="#license">
    License
    </a>
  </h3>
</div>

# Description

A modern EhViewer fork dedicated to high-performance

with [Material Design 3](https://m3.material.io/)
and [Dynamic Color](https://m3.material.io/styles/color/dynamic-color/overview) Support

This fork adds a **direct-connection** mode: E-Hentai / ExHentai are resolved through built-in
addresses and Cloudflare fronting, and the TLS handshake to those hosts carries no SNI, so the app
works without a system proxy. The switch lives in **Settings → Advanced → Direct connection** and is
on by default; see [Direct connection](#direct-connection) for the mechanism and its limits.

**直连功能**：内置 Hosts + Cloudflare 域前置解析，对这些域名去掉 TLS SNI，E-Hentai / ExHentai 与 GitHub
更新检查无需系统代理；开关在 **设置 → 高级 → 直连**，默认开启。机制与限制见
[Direct connection](#direct-connection)。

# Download

APKs are built and published by the [`Direct build`](https://github.com/Fengchunye/EhViewer/actions/workflows/direct-release.yml)
workflow; every run also attaches `SHA256SUMS-<variant>.txt`.

| APK | Package | Notes |
| --- | --- | --- |
| `EhViewer-<version>-arm64-v8a-debug.apk` | `moe.tarsin.ehviewer.debug` | installs alongside the upstream app — try this one first |
| `EhViewer-<version>-arm64-v8a-release.apk` | `moe.tarsin.ehviewer` | R8-minified; same package as upstream, so uninstall the upstream app first |

Both are signed with a throwaway debug key and cannot upgrade an upstream installation in place.
Only `arm64-v8a` is built.

<a href="https://github.com/Fengchunye/EhViewer/releases">
<img alt="Get it on GitHub" src="https://github.com/FooIbar/EhViewer-art/blob/master/get-it-on-github.svg" width="200px"/>
</a>

# Direct connection

Turn it on in **Settings → Advanced → Direct connection** (enabled by default); changing it needs an
app restart. When it is on:

- E-Hentai / ExHentai / `ehgt.org` thumbnail hosts are resolved through a built-in address table and
  `<zone>.cdn.cloudflare.net`, instead of the poisoned public DNS;
- TLS SNI is dropped for the fronted domains (the certificate is still verified against the request
  URL), which defeats SNI-based blocking;
- the system proxy is ignored and Cronet is skipped, because the DNS hook and SNI replacement only
  exist on the OkHttp engine.

Known limits: WebView pages (sign-in, tag/site settings) still use the system DNS and are not
covered; the built-in addresses expire when the sites move (update `EhHosts.kt`); enabling direct
connection gives up Cronet/QUIC acceleration and the system proxy. See
[`direct-connect/README.md`](direct-connect/README.md) for the patch layout and the measured
DNS/TLS behaviour.

**直连开关**：**设置 → 高级 → 直连**（默认开启），切换后需重启应用。开启后 E-Hentai / ExHentai 走内置
地址表与 Cloudflare 域前置解析，域前置域名不再发送 TLS SNI（证书仍按 URL 主机名校验），同时忽略系统代理
且不启用 Cronet。WebView 页面（登录、标签/站点设置）不走 OkHttp，直连覆盖不到。

# Documentation

- [User guide and developer documentation](docs/README.md)
- [Changelog in Simplified Chinese](docs/CHANGELOG_zh-CN.md)

# Screenshot

![screenshots-01](https://github.com/FooIbar/EhViewer-art/blob/master/screenshots-01.webp)
![screenshots-02](https://github.com/FooIbar/EhViewer-art/blob/master/screenshots-02.webp)

# Thanks

Here is the libraries

- [Arrow](https://arrow-kt.io/)
- [AOSP & AndroidX](https://source.android.com/)
- [Kotlin & KotlinX](https://kotlinlang.org/)
- [Material Icons](https://github.com/google/material-design-icons)
- [Ktor](https://ktor.io/)
- [Coil](https://coil-kt.github.io/coil/)
- [Compose Destinations](https://composedestinations.rafaelcosta.xyz/)
- [libarchive](https://www.libarchive.org/)

# License

```text
Copyright 2014-2019 Hippo Seven
Copyright 2020-2022 NekoInverter
Copyright 2022-2023 Tarsin Norbin
Copyright 2023-2026 Foolbar
Copyright 2026-2027 ZhanZiyuan

EhViewer is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version.

EhViewer is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU General Public License for more details.

You should have received a copy of the GNU General Public License along with EhViewer. If not, see <https://www.gnu.org/licenses/>.
```
