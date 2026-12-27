# EveDealer Desktop Releases

本仓库用于发布 EVE Dealer Windows 运行包、校验文件与更新说明。

## 当前发布

**[EVE Dealer 3.7.2 正式版](https://github.com/zhp8059/EveDealer-Desktop-Releases/releases/tag/v3.7.2)** · 2026-12-27 · Windows x64

[下载 Windows x64 运行包（222.8 MiB）](https://github.com/zhp8059/EveDealer-Desktop-Releases/releases/download/v3.7.2/EveDealer-3.7.2-win-x64.zip) · [下载 SHA-256 校验文件](https://github.com/zhp8059/EveDealer-Desktop-Releases/releases/download/v3.7.2/EveDealer-3.7.2-SHA256SUMS.txt)

运行包 SHA-256 为 `DFBA44B35562587DB8A025A6974730480263D45C02825D19E9ADC97DAC8EB05F`。

[上一个正式版 3.7.1](https://github.com/zhp8059/EveDealer-Desktop-Releases/releases/tag/v3.7.1) · [所有版本](https://github.com/zhp8059/EveDealer-Desktop-Releases/releases)

## 3.7.2 更新内容

- **市场目录**　物品页改用游戏市场的 19 个一级目录，按中文名称排列。舰船、舰船装备、蓝图和反应、制造和研究等分组均可逐级展开。
- **目录筛选**　输入中文或英文分组名可展开匹配路径。选择上级目录即可浏览所有下级物品，每页 300 件。按 Ctrl+F 仍可按物品名称或 ID 搜索。
- **数据更新**　已有数据库可直接使用内置目录。导入新版 SDE 后，目录随市场分组更新。无物品的分组自动隐藏，异常分组数据不会覆盖原有目录。

目录沿用软件的深浅色主题。部分分组使用代表物品图标或通用符号，图标可能与游戏不同。

### 验证结果

- 用 SDE 3857798 对照游戏市场目录。核对 26 组同级列表中的 225 个目录项，名称、层级和顺序一致。
- 在独立窗口检查 2,069 条有效目录路径，遍历 19 个一级目录共 78 页。19,987 件市场物品逐一核对，未发现重复、遗漏或一级分类错误。
- 611 项自动化测试全部通过。解压后的程序通过 10 次基础自检、3 轮各 33 个页面检查和 1 次扩展自检。使用公开数据和测试样本，未测试真实角色和游戏多开帧率。

## 安装与更新

- **程序内更新**　使用 3.7.1 的用户可在设置中检查更新，升级到 3.7.2 正式版。
- **首次安装**　核对 ZIP 的 SHA-256，解压到可写目录，运行 `EveDealer.Desktop.exe`。Windows x64 自包含包无需另装 .NET SDK。
- **手动升级**　退出旧程序，备份原程序、配置和 `data` 目录。解压新包到临时目录，只替换原目录中的 `EveDealer.Desktop.exe`，保留原配置和数据。回滚程序不会回滚数据库。

## 使用提醒

- 仅从本仓库的 [Releases](https://github.com/zhp8059/EveDealer-Desktop-Releases/releases) 下载运行包。可用 PowerShell 核对压缩包摘要。

  ```powershell
  Get-FileHash -Algorithm SHA256 .\EveDealer-3.7.2-win-x64.zip
  ```

- 程序更新会检查附件长度、SHA-256、程序标识和版本。更新依赖发布仓库权限与 HTTPS，不要求正式代码签名。
- 请勿公开分享 `data` 目录、`dealer.db`、备份、日志、授权令牌或角色数据。本仓库不存放源码、开发资料或用户数据。
