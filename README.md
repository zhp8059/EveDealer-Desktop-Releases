# EveDealer Desktop Releases

本仓库用于发布 EVE Dealer Windows 运行包、校验文件与更新说明。

## 当前发布

**[EVE Dealer 3.7.4 正式版](https://github.com/zhp8059/EveDealer-Desktop-Releases/releases/tag/v3.7.4)** · 2026-12-28 · Windows x64

[下载 Windows x64 运行包（227.3 MiB）](https://github.com/zhp8059/EveDealer-Desktop-Releases/releases/download/v3.7.4/EveDealer-3.7.4-win-x64.zip) · [下载 SHA-256 校验文件](https://github.com/zhp8059/EveDealer-Desktop-Releases/releases/download/v3.7.4/EveDealer-3.7.4-SHA256SUMS.txt)

运行包 SHA-256 为 `DCB7DF0E3E556125187D48BCB268A50324E253C66D0A975604B8DBCAB2ABCF43`。

[上一个正式版 3.7.3](https://github.com/zhp8059/EveDealer-Desktop-Releases/releases/tag/v3.7.3) · [所有版本](https://github.com/zhp8059/EveDealer-Desktop-Releases/releases)

## 3.7.4 更新内容

- **市场挂单**　左侧查星域行情，右侧查个人订单。单击个人订单可定位对应物品和星域。买卖盘、出售中、求购中和订单历史均为一单一行，首列随表格横向滚动。价格排在数量前，个人订单用蓝色行和人物图标标识。新增缓存到期提示。
- **玩家建筑行情**　静寂谷合并公开行情和已发现、当前角色可访问的玩家建筑订单。修复建筑订单分页和皮尔米特部分建筑名称解析。可见范围受角色权限和接口返回结果限制。
- **跨星域交易**　默认按吉他 IV-4 和静寂谷 4-HWWF 的 WinterCo. Central Station 两座单站计算。避免重复排队，切换窗口保留结果。「扫描」旁可勾选「允许过期回放」。挂单估算一次扫描即可分批补齐候选商品的目的星域成交历史，显示进度和剩余数量，取消后保留已完成部分。
- **军团建筑**　建筑状态改为中文。按在线服务、模块版本和建筑加成估算日耗，单列启动消耗和梅特诺克斯卫星钻探的气体消耗。同名服务优先核对模块编号和当前读取角色的有效装配记录，无法确认时列出候选用量并排除在费用小计之外。
- **军团产线与月矿**　已交付任务只在明细中保留，不计入当前占用。补充卫星、建筑、观察者及开采角色名称解析。缺少名称时保留编号，未返回矿块大小时标为「未提供」。
- **角色与军团刷新**　启动和登录时读取本地记录。可手动刷新当前模块或所有模块，按所选范围保存更新结果。临时读取失败时保留上次成功的数据。
- **LP 蓝图**　按单张拷贝的流程数计算产出，列出成品单件成本、售价与利润。即时出售按成品总量逐档匹配买单。

### 验证结果

- 632 项自动化测试通过。窄窗口下实测卖家、买家、出售中和求购中四张表的首列随横向滚动移动。
- 解压后的程序连续 3 轮通过基础自检和 33 个页面检查，另通过公开静态数据扩展自检。
- 军团测试覆盖分模块刷新、权限不足、读取角色切换、燃料版本、月矿和产线统计。核对了 17 种服务装备的静态数据。军团接口采用模拟响应，尚未用具有相关职位的真实账号核验。

## 安装与更新

- 3.7.3 用户可在设置中检查更新。升级后可在角色中心和军团总览手动刷新所需模块。
- 首次安装请核对 ZIP 的 SHA-256，解压到可写目录，运行 `EveDealer.Desktop.exe`。Windows x64 自包含包无需另装 .NET SDK。
- 手动升级前请退出旧程序，备份原程序、配置和 `data` 目录。解压新包到临时目录，只替换原目录中的 `EveDealer.Desktop.exe`，保留原配置和数据。回滚程序不会回滚数据库。

## 使用提醒

- 仅从本仓库的 [Releases](https://github.com/zhp8059/EveDealer-Desktop-Releases/releases) 下载运行包。可用 PowerShell 核对压缩包摘要。

  ```powershell
  Get-FileHash -Algorithm SHA256 .\EveDealer-3.7.4-win-x64.zip
  ```

- 程序更新会检查附件长度、SHA-256、程序标识和版本。更新依赖发布仓库权限与 HTTPS，不要求正式代码签名。
- 请勿公开分享 `data` 目录、`dealer.db`、备份、日志、授权令牌或角色数据。本仓库不存放源码、开发资料或用户数据。
