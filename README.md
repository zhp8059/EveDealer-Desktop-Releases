# EveDealer Desktop Releases

本仓库**仅用于发布 EveDealer Desktop 的 Windows 可执行发布包、校验值和更新说明**，不存放应用程序源码、开发资料、用户数据或授权令牌。

## 当前发布

**[EVE Dealer 3.6.0-preview.70](https://github.com/zhp8059/EveDealer-Desktop-Releases/releases/tag/v3.6.0-preview.70)** · Windows x64 自包含预览版

- [下载运行包](https://github.com/zhp8059/EveDealer-Desktop-Releases/releases/download/v3.6.0-preview.70/EveDealer-3.6.0-preview.70-win-x64.zip) · [SHA-256 校验文件](https://github.com/zhp8059/EveDealer-Desktop-Releases/releases/download/v3.6.0-preview.70/EveDealer-3.6.0-preview.70-SHA256SUMS.txt)
- 运行包的 SHA-256 为 `6C41D1D7EEC42A7B5E1D459C77ECABBA8558C9EB9FCC1C347D42EA8376CCA7A1`。
- 只要一个有效登录角色同时满足军团和联盟条件，其他角色也能使用战况情报。私人数据的授权仍按角色区分。
- 已包含 [preview.69](https://github.com/zhp8059/EveDealer-Desktop-Releases/releases/tag/v3.6.0-preview.69) 的物资估价、联盟图标补取和 3D 动态 XZ 网格。

## 更新方式

旧版用户请先手动升级到 preview.70。核对哈希并解压到可写目录，备份数据，退出旧版后只替换 EveDealer.Desktop.exe，保留 data 目录和配置。

从 preview.70 起，启动时检查本仓库的 Releases。发现新版本后，主窗口在前台且空闲时弹窗询问。确认后会下载并验证附件长度、SHA-256、程序标识和版本，再替换并重启。可在设置中回滚上一版程序，数据库不会随之回滚。程序不再要求正式代码签名，更新依赖本仓库的发布权限和 HTTPS。

## 下载

请前往本仓库的 **Releases** 页面下载对应版本：

<https://github.com/zhp8059/EveDealer-Desktop-Releases/releases>

发布附件以 Releases 页面为准。下载后请核对 SHA-256 校验值，并保留旧版本目录与数据备份。

## 使用提醒

- 仅从本仓库 Releases 页面获取发布包。
- 解压到新的可写目录，不要直接覆盖旧版本。
- 不要公开分享 `data` 目录、`dealer.db`、备份、日志或其中的授权和角色数据。
- 配置、缓存和角色数据应由使用者在本机妥善保管。

## 仓库范围

- 包含：发布用压缩包、UI 预览图、校验文件、发布说明和更新相关附件。
- 不包含：源代码、开发文档、测试数据、用户数据库、令牌或签名私钥。
