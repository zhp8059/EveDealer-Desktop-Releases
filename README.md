# EveDealer Desktop Releases

本仓库用于发布 EVE Dealer Windows 运行包、校验文件与更新说明。

## 当前发布

**[EVE Dealer 3.7.1 正式版](https://github.com/zhp8059/EveDealer-Desktop-Releases/releases/tag/v3.7.1)** · 2026-12-27 · Windows x64

[下载 Windows x64 运行包（222.8 MiB）](https://github.com/zhp8059/EveDealer-Desktop-Releases/releases/download/v3.7.1/EveDealer-3.7.1-win-x64.zip) · [下载 SHA-256 校验文件](https://github.com/zhp8059/EveDealer-Desktop-Releases/releases/download/v3.7.1/EveDealer-3.7.1-SHA256SUMS.txt)

运行包 SHA-256 为 `7363E996A8EA4F326561C9DD856B60634676785FA2F02F5552221514B2F1F675`。

[上一个正式版 3.7.0](https://github.com/zhp8059/EveDealer-Desktop-Releases/releases/tag/v3.7.0) · [所有版本](https://github.com/zhp8059/EveDealer-Desktop-Releases/releases)

## 3.7.1 更新内容

- **旗舰跳跃**　先选船型，再选具体舰船。默认显示「航空母舰」和「执政官级」。换船后自动重算射程、路线和燃料，星图重载后保留仍可用的舰船选择。
- **蓝图计算**　刷新时保留未变化的材料和技能列表及选中行。输入无效时清空旧结果，禁用复制采购清单和加入计划，避免误用上一次的计算。
- **行星开发**　行情刷新时保留生产链的选择和展开状态，按最新报价重算收益，减少重复切换页面时的等待。
- **研究与发明**　修复重新读取发明目标时自动指数仍显示旧值的问题。自动指数按原始精度计算，显示时去除多余的浮点尾数，手填值和截图反推值保留原精度。

### 验证结果

- 逐一核对内置星图的 10 种船型、56 艘舰船及其燃料。战略货舰中，游牧者级每光年基础消耗 8,200 氢同位素，奥鸟级消耗 10,000 氮同位素。
- 用两张中文发明费用截图复测，银鹰级安装费为 279,614 ISK，奥尼克斯级为 406,033 ISK，均与截图一致。截图反推指数仅供同星系、同时段试算。
- 610 项自动化测试全部通过。解压后的程序通过 10 次基础自检、3 轮各 33 个页面检查及 1 次扩展自检。尚未验证真实游戏多开的帧率。

## 安装与更新

- **程序内更新**　使用 3.7.0 的用户可在设置中检查更新，升级到 3.7.1 正式版。
- **首次安装**　核对 ZIP 的 SHA-256，解压到可写目录，运行 `EveDealer.Desktop.exe`。Windows x64 自包含包无需另装 .NET SDK。
- **手动升级**　退出旧程序，备份原程序、配置和 `data` 目录。解压新包到临时目录，只替换原目录中的 `EveDealer.Desktop.exe`，保留原配置和数据。回滚程序不会回滚数据库。

## 使用提醒

- 仅从本仓库的 [Releases](https://github.com/zhp8059/EveDealer-Desktop-Releases/releases) 下载运行包。可用 PowerShell 核对压缩包摘要。

  ```powershell
  Get-FileHash -Algorithm SHA256 .\EveDealer-3.7.1-win-x64.zip
  ```

- 程序更新会检查附件长度、SHA-256、程序标识和版本。更新依赖发布仓库权限与 HTTPS，不要求正式代码签名。
- 请勿公开分享 `data` 目录、`dealer.db`、备份、日志、授权令牌或角色数据。本仓库不存放源码、开发资料或用户数据。
