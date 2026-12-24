# EveDealer Desktop Releases

本仓库用于发布 EVE Dealer Windows 运行包、校验文件与更新说明。

## 当前发布

**[EVE Dealer 3.6.0-preview.81](https://github.com/zhp8059/EveDealer-Desktop-Releases/releases/tag/v3.6.0-preview.81)** · 2026-12-24 · Windows x64 自包含预览版，无需安装 .NET SDK。

**[下载运行包（ZIP，195.2 MiB）](https://github.com/zhp8059/EveDealer-Desktop-Releases/releases/download/v3.6.0-preview.81/EveDealer-3.6.0-preview.81-win-x64.zip)** · [下载 SHA-256 校验文件](https://github.com/zhp8059/EveDealer-Desktop-Releases/releases/download/v3.6.0-preview.81/EveDealer-3.6.0-preview.81-SHA256SUMS.txt) · [所有版本](https://github.com/zhp8059/EveDealer-Desktop-Releases/releases)

运行包的 SHA-256 为 `5889E74D9CB1FFDD8220224852FDF6AABA39AA1003BD547B41E5DB94632E3EB8`。

## 本版更新

- **战斗报表**　左右阵营共用一条纵向滚动条，在任意一侧滚动即可同步浏览。时间线按 UTC 秒对齐。
- **启动同步**　开启启动自动同步后，每次启动按军团刷新一次。优先使用有授权的总监，其他已登录的同军团角色可补读未成功的模块。
- **军团管理**　点击「刷新军团数据」，即可用所选角色更新已授权的建筑、库存、蓝图、工业任务、钱包、月矿、部门、合同、军团项目和自由职业。钱包覆盖七个分区的日志与交易，月矿包括周期与观察者明细。合同物品和出价按选择加载，项目详情按页加载。
- **角色授权**　已移除军团内重复的「扩展授权」页签。需要补充授权时，请在「设置 → 角色授权」重新登录对应角色。军团职位仍需在游戏内分配。

从 preview.71 升级的用户还可查看[完整更新说明](https://github.com/zhp8059/EveDealer-Desktop-Releases/releases/tag/v3.6.0-preview.81)，了解 3D 战场复盘、战区与叛乱观测、萨沙入侵、角色中心和每日净值等变化。

## 安装与更新

- **首次安装**　下载并核对 ZIP 的 SHA-256，解压到可写目录，运行 `EveDealer.Desktop.exe`。
- **程序内更新**　preview.70 及以后的预览版可在启动时检查更新。主窗口在前台且空闲时会询问是否更新，确认后下载、校验并重启。也可在设置中检查更新。
- **手动更新**　更早的版本可直接升级到 preview.81。退出旧程序，备份原程序、配置和 `data` 目录。将新包解压到临时目录，只替换原目录中的 `EveDealer.Desktop.exe`，保留原配置和数据。
- **回滚**　设置中的回滚功能仅还原上一版程序，数据库不会随之回滚。

## 使用提醒

- 仅从本仓库的 [Releases](https://github.com/zhp8059/EveDealer-Desktop-Releases/releases) 下载运行包。可用 PowerShell 核对压缩包摘要。

  ```powershell
  Get-FileHash -Algorithm SHA256 .\EveDealer-3.6.0-preview.81-win-x64.zip
  ```

- 程序更新会检查附件长度、SHA-256、程序标识和版本。更新依赖发布仓库权限与 HTTPS，不要求正式代码签名。
- 请勿公开分享 `data` 目录、`dealer.db`、备份、日志、授权令牌或角色数据。本仓库不存放源码、开发资料或用户数据。
