# EveDealer Desktop Releases

本仓库用于发布 EVE Dealer Windows 运行包、校验文件与更新说明。

## 当前发布

**[EVE Dealer 3.6.0-preview.84](https://github.com/zhp8059/EveDealer-Desktop-Releases/releases/tag/v3.6.0-preview.84)** · 2026-12-25 · Windows x64 自包含预览版，无需安装 .NET SDK。

**[下载运行包（ZIP，195.3 MiB）](https://github.com/zhp8059/EveDealer-Desktop-Releases/releases/download/v3.6.0-preview.84/EveDealer-3.6.0-preview.84-win-x64.zip)** · [下载 SHA-256 校验文件](https://github.com/zhp8059/EveDealer-Desktop-Releases/releases/download/v3.6.0-preview.84/EveDealer-3.6.0-preview.84-SHA256SUMS.txt) · [所有版本](https://github.com/zhp8059/EveDealer-Desktop-Releases/releases)

运行包的 SHA-256 为 `67D3EBCCDA9D929AB46358D49D1E56C0D2C89303E0D76106F9BDA47A6BCF581A`。

## 本版更新

忠诚点商店自动更新成交历史时，如果 ESI 返回 HTTP 400 并明确指出某件商品不可交易，程序会在该行显示「不可交易」，其余商品继续更新。此错误不再触发弹窗。

- 蓝图按制造成品判断能否交易。已知不可交易的商品会跳过查询，也不参与最高收益推荐。
- 其他查询失败时保留已有成交记录，后续可以重试。缺少记录时不会把成交量写成零。

## 安装与更新

- **首次安装**　下载并核对 ZIP 的 SHA-256，解压到可写目录，运行 `EveDealer.Desktop.exe`。
- **程序内更新**　preview.70 及以后的预览版可在启动时检查更新。主窗口在前台且空闲时会询问是否更新，确认后下载、校验并重启。也可在设置中检查更新。
- **手动更新**　从 preview.83 及其他较早版本可直接升级到 preview.84。退出旧程序，备份原程序、配置和 `data` 目录。将新包解压到临时目录，只替换原目录中的 `EveDealer.Desktop.exe`，保留原配置和数据。
- **回滚**　设置中的回滚功能仅还原上一版程序，数据库不会随之回滚。

## 使用提醒

- 仅从本仓库的 [Releases](https://github.com/zhp8059/EveDealer-Desktop-Releases/releases) 下载运行包。可用 PowerShell 核对压缩包摘要。

  ```powershell
  Get-FileHash -Algorithm SHA256 .\EveDealer-3.6.0-preview.84-win-x64.zip
  ```

- 程序更新会检查附件长度、SHA-256、程序标识和版本。更新依赖发布仓库权限与 HTTPS，不要求正式代码签名。
- 请勿公开分享 `data` 目录、`dealer.db`、备份、日志、授权令牌或角色数据。本仓库不存放源码、开发资料或用户数据。
