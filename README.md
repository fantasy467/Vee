# Vee

Vee 是一个**非官方的第三方微博 Android 客户端**，使用 Kotlin + Jetpack Compose 原生开发，界面遵循 Material 3 Expressive 设计。项目为个人自用与小范围交流，非微博官方产品，与新浪/微博无任何关联。

## 软件特色与优势

- **原生 Material 3 Expressive**：纯 Jetpack Compose 单 Activity 架构，支持系统动态取色（Material You）、浅色/深色主题与独立字号调节。
- **清爽的信息流浏览**：关注/推荐/热榜分组，长文全文展开、多图与长图查看、实况照片查看器、视频播放、搜索与热搜。
- **完整互动体验**：评论与楼中楼、点赞、转发、通知中心（评论/赞/@我，按收到/发出筛选）、私信。
- **个人主页与内容管理**：个人主页、相册分类、收藏、历史、草稿箱与编辑资料。
- **细腻的转场与手势**：预测返回 + 统一手势动画；图片查看器/视频与源缩略图共享元素过渡，长图、实况返回原位不跳动。
- **轻量、无广告**：release 包体积约 9MB，无第三方广告 SDK；不收集账号密码以外的个人信息。
- **可自检的诊断能力**：端内诊断日志默认关闭，开启后可查看/导出启动、查看器、性能等诊断信息，崩溃日志始终保留。
- **GitHub 自动构建更新**：每次 release 由 GitHub Actions 自动构建、校验签名并发布；支持 SHA-256 校验与 `latest.json` 更新清单。

## 下载与安装

1. 打开 [Releases](https://github.com/fantasy467/Vee/releases)，下载最新 `vee-<versionCode>-<versionName>-release.apk`。
2. 每个 Release 附带 `.sha256` 校验文件与 `latest.json` 更新清单；支持覆盖安装旧版本并保留登录状态。
3. 如果系统提示签名不一致，请先卸载其他来源的 Vee 包再安装，不要混装。

## 签名校验

- 签名证书 SHA-256：`cccc656ad127edbb7f950f8bc5c419df172d001fbf5647a19e426efd653fbaf6`
- 与历史 Vee 安装包签名一致，可直接覆盖安装；每个 Release 的 SHA-256 见资产 `.sha256` 文件。

## 版本更新

- 每个 Release 页面都包含该版本的实际更新内容与已知问题，下载前可先查看。
- `latest.json` 提供当前版本号、APK 文件名、SHA-256、大小与下载地址。

## 反馈与交流

- Telegram 群：<https://t.me/App_Vee_Group>
- GitHub Issues：<https://github.com/fantasy467/Vee/issues>

## 免责声明

Vee 为非官方第三方客户端，仅供个人学习与交流使用，不得用于商业分发；使用本软件产生的任何后果由使用者自行承担。微博相关名称、接口与内容归其权利人所有。
