# Vee

Vee — 第三方微博客户端（非官方）发布与更新仓库，仅提供安装包、校验文件与更新清单；源码为私有仓库。

## 下载

- 进入 [Releases](https://github.com/fantasy467/Vee/releases) 下载最新 `vee-<versionCode>-<versionName>-release.apk`。
- 每个 Release 同时附带 `.sha256` 校验文件与 `latest.json` 更新清单。
- GitHub Actions 每次构建 release 后自动发布到本仓库，最新版本标记为 Latest。

## 签名

- 签名证书 SHA-256：`cccc656ad127edbb7f950f8bc5c419df172d001fbf5647a19e426efd653fbaf6`
- 与历史 Vee 安装包签名一致，可直接覆盖安装；如系统提示签名不一致请勿混装未签名/其他来源的包。

## 更新接口（供后续 App 内更新器使用）

- 最新 Release：`https://api.github.com/repos/fantasy467/Vee/releases/latest`
- 每次 Release 资产：APK、`.sha256`、`latest.json`
