# EveDealer Desktop Releases

本仓库用于发布 EVE Dealer Windows 运行包、校验文件与更新说明。

## 当前发布

**[EVE Dealer 3.6.0-preview.83](https://github.com/zhp8059/EveDealer-Desktop-Releases/releases/tag/v3.6.0-preview.83)** · 2026-12-24 · Windows x64 自包含预览版，无需安装 .NET SDK。

**[下载运行包（ZIP，195.3 MiB）](https://github.com/zhp8059/EveDealer-Desktop-Releases/releases/download/v3.6.0-preview.83/EveDealer-3.6.0-preview.83-win-x64.zip)** · [下载 SHA-256 校验文件](https://github.com/zhp8059/EveDealer-Desktop-Releases/releases/download/v3.6.0-preview.83/EveDealer-3.6.0-preview.83-SHA256SUMS.txt) · [所有版本](https://github.com/zhp8059/EveDealer-Desktop-Releases/releases)

运行包的 SHA-256 为 `F871278325CED5DE36F2C0B5A3A087751A2D1B576DEE231E7AA78D7C4CED9246`。

## 本版更新

本版包含 **preview.82** 和 **preview.83** 的改动。

- **忠诚点商店**　顶部依次选择势力、军团和军团搜索；修复收益刷新后无法切换军团的问题。支持产出与材料价格口径、分类、分页、跨页排序、右侧商品与蓝图明细，以及材料复制。打开商店、切换、筛选或翻页后会自动更新当前页成交历史；相同商品合并请求，最多并行两项。日均成交按最近 30 个完整 UTC 日中有记录的日期计算，缺数据与零成交分别显示。
- **旗舰跳跃**　按船型、技能和路线逐跳估算距离、燃料、冷却与疲劳，显示抵达终点和下次可起跳的累计时间；悬停每一跳可查看到达时间、冷却及跳前跳后疲劳。星图与跳跃的星系联想支持中英文名或 ID，并显示为「星系 · 星域」。
- **启动与更新**　启动时先检查更新；发现新版本会暂停数据同步并询问，确认后下载、校验并重启。暂不更新、检查失败、取消下载或安装准备失败时，按原设置继续启动。
- **角色中心与合同**　个人合同统一放到「角色中心 → 合同」，切页保留当前角色范围的页面状态；支持未决、进行中、已结束、请关注、出价者以及「已逾期」筛选。钱包流水覆盖 163 种 ESI 类型的中文显示，工具栏支持窄屏换行。
- **战斗报表**　打开报表后可同时使用综合驾驶舱；回到同一份报表会激活已有窗口，关闭报表会释放图像请求。

## 安装与更新

- **首次安装**　下载并核对 ZIP 的 SHA-256，解压到可写目录，运行 `EveDealer.Desktop.exe`。
- **程序内更新**　preview.70 及以后的预览版可在启动时检查更新。主窗口在前台且空闲时会询问是否更新，确认后下载、校验并重启。也可在设置中检查更新。
- **手动更新**　从 preview.81 及其他较早版本可直接升级到 preview.83。退出旧程序，备份原程序、配置和 `data` 目录。将新包解压到临时目录，只替换原目录中的 `EveDealer.Desktop.exe`，保留原配置和数据。
- **回滚**　设置中的回滚功能仅还原上一版程序，数据库不会随之回滚。

## 使用提醒

- 仅从本仓库的 [Releases](https://github.com/zhp8059/EveDealer-Desktop-Releases/releases) 下载运行包。可用 PowerShell 核对压缩包摘要。

  ```powershell
  Get-FileHash -Algorithm SHA256 .\EveDealer-3.6.0-preview.83-win-x64.zip
  ```

- 程序更新会检查附件长度、SHA-256、程序标识和版本。更新依赖发布仓库权限与 HTTPS，不要求正式代码签名。
- 请勿公开分享 `data` 目录、`dealer.db`、备份、日志、授权令牌或角色数据。本仓库不存放源码、开发资料或用户数据。
