# EveDealer Desktop Releases

本仓库用于发布 EVE Dealer Windows 运行包、校验文件与更新说明。

## 预发布 · 3.8.0 R29 TQ9

[版本说明](https://github.com/zhp8059/EveDealer-Desktop-Releases/releases/tag/v3.8.0-R29) · [Windows x64 单文件 EXE](https://github.com/zhp8059/EveDealer-Desktop-Releases/releases/download/v3.8.0-R29/EveDealer-3.8.0-R29-win-x64.exe) · [ZIP](https://github.com/zhp8059/EveDealer-Desktop-Releases/releases/download/v3.8.0-R29/EveDealer-3.8.0-R29-win-x64.zip) · [SHA-256](https://github.com/zhp8059/EveDealer-Desktop-Releases/releases/download/v3.8.0-R29/EveDealer-3.8.0-R29-SHA256SUMS.txt) · [源码](https://github.com/zhp8059/EveDealer-Desktop/tree/v3.8.0-R29)

本次预发布提供七个测试功能、共享市场目录、生产规划和星图跳桥改进。建议先备份并另存到新目录试用。正式版自动更新通道不变。已知限制见版本说明。

## 当前发布

**[EVE Dealer 3.7.6 正式版](https://github.com/zhp8059/EveDealer-Desktop-Releases/releases/tag/v3.7.6)** · 2026-12-28 · Windows x64

[下载 Windows x64 运行包（227.3 MiB）](https://github.com/zhp8059/EveDealer-Desktop-Releases/releases/download/v3.7.6/EveDealer-3.7.6-win-x64.zip) · [下载 SHA-256 校验文件](https://github.com/zhp8059/EveDealer-Desktop-Releases/releases/download/v3.7.6/EveDealer-3.7.6-SHA256SUMS.txt)

运行包 SHA-256 为 `FD33DB04AD25D5D7948AF22F7BF347ABEF4C5C4707846278C2F96572980F1D49`。

[上一个正式版 3.7.5](https://github.com/zhp8059/EveDealer-Desktop-Releases/releases/tag/v3.7.5) · [所有版本](https://github.com/zhp8059/EveDealer-Desktop-Releases/releases)

## 3.7.6 更新内容

- **库存和资产定位**　输入中文名、英文名或类型 ID，可在当前角色或军团范围内查找物品，候选覆盖所有页。单击候选、按 Tab，或用方向键选中后按回车，即可按物品类型精确筛选。直接回车仍可按输入内容查找，资产定位保留星系联想。
- **位置显示**　隐藏路径里系统附加的编号和「自动装配」，保留站名中的数字、机库和货舱。复制位置时使用简洁路径。悬停在库存明细或资产定位的位置列可核对编号，同名容器仍分开统计。
- **萨沙入侵**　「已结束」列表和详情按观测时保存的联盟编号补查名称。已有名称会保留，缺名时先读缓存，再查询公开资料。暂时查不到的仍显示编号。补查到的名称可能与观测当时不同。
- **跨星域交易**　切回游戏后继续分批下载并保存成交历史，减少后台整表重算。回到前台后随下一批更新，任务结束时显示最终结果。市场分析和路线估价只清点相关站点的订单，继续检查数据完整性。
- **精炼和行星加工**　调整配矿的矿种筛选和配方检查顺序。行星加工搜索保留仍匹配的选中项，修改核算参数后继续提示重新计算。两页减少首次打开时的重复排版。

### 验证范围

- 646 项自动化测试通过。库存和资产定位在模拟个人、军团资产中验证了物品联想、切换归属和同名容器分开统计。
- Windows x64 程序通过基础自检、静态数据扩展自检和 33 个普通页面入口检查。使用 3.7.5 的更新代码在隔离目录验证了包校验、程序替换、新版自检和启动失败恢复。
- 未使用真实角色或军团资产测试。普通入口检查跳过 6 个受限页面，萨沙入侵的历史名称解析使用模拟用例验证。

## 安装与更新

- 使用 3.7.5 或 3.7.6 R1 至 R3 时，可在设置中检查更新。已安装 3.7.6 正式版时不会重复提示。
- 首次安装请核对 ZIP 的 SHA-256，解压到可写目录后运行 EveDealer.Desktop.exe。无需另装 .NET SDK。
- 手动更新前请退出旧程序，备份原程序、配置和 data 目录。将下载包解压到临时目录，只替换原目录中的 EveDealer.Desktop.exe，保留配置和数据。回退程序不会回退数据库。

## 使用提醒

- 仅从本仓库的 [Releases](https://github.com/zhp8059/EveDealer-Desktop-Releases/releases) 下载运行包。可用 PowerShell 核对压缩包摘要。

  ```powershell
  Get-FileHash -Algorithm SHA256 .\EveDealer-3.7.6-win-x64.zip
  ```

- 程序更新会检查附件长度、SHA-256、程序标识和版本。更新依赖发布仓库权限与 HTTPS，不要求正式代码签名。
- 请勿公开分享 `data` 目录、`dealer.db`、备份、日志、授权令牌或角色数据。本仓库不存放源码、开发资料或用户数据。
