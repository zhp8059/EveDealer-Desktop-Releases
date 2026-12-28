# EveDealer Desktop Releases

本仓库用于发布 EVE Dealer Windows 运行包、校验文件与更新说明。

## 当前发布

**[EVE Dealer 3.7.5 正式版](https://github.com/zhp8059/EveDealer-Desktop-Releases/releases/tag/v3.7.5)** · 2026-12-28 · Windows x64

[下载 Windows x64 运行包（227.3 MiB）](https://github.com/zhp8059/EveDealer-Desktop-Releases/releases/download/v3.7.5/EveDealer-3.7.5-win-x64.zip) · [下载 SHA-256 校验文件](https://github.com/zhp8059/EveDealer-Desktop-Releases/releases/download/v3.7.5/EveDealer-3.7.5-SHA256SUMS.txt)

运行包 SHA-256 为 `A76470C57FC5B7BC309E66421BE5FF9F3A6E3FC2DDE588CCC5297F813C96C03A`。

[上一个正式版 3.7.4](https://github.com/zhp8059/EveDealer-Desktop-Releases/releases/tag/v3.7.4) · [所有版本](https://github.com/zhp8059/EveDealer-Desktop-Releases/releases)

## 3.7.5 更新内容

- **跨星域交易**　即时成交和挂单估算都在一张表中显示全部命中商品，滚动即可查看，点击表头可对全部结果排序。更新所选商品的成交历史后，仍符合条件的商品会保持选中。同步整条路线期间暂停扫描，两站同步完成后自动扫描。
- **即时成交**　先显示本地撮合结果，再分批补齐候选商品缺失或过期的成交历史，显示进度与剩余数量。已核实近 30 天无成交时，日均量显示 0，占用天数显示“—”。未取得数据时保留缺失或过期提示。
- **历史图表**　均价和成交量增加日期轴、数值刻度和单位。记录点按实际日期间隔排列，悬停可查看日期和数值。7、30、90 天均按完整 UTC 日计算。
- **扫描性能**　只汇总路线两端有对应报价的商品历史。切换模块或最小化后，历史继续保存，减少中间批次的重复计算。重新扫描复用有效缓存。
- **资产与挂单**　修复多页资产读取中途返回空页时覆盖旧库存的问题。个人挂单按各页最晚的缓存到期时间提示。成交历史遇到重复日期或无效数据时保留原记录。

### 怎样看即时成交结果

同步行显示订单笔数，命中行显示满足条件的商品种数。吉他到静寂谷的即时成交按吉他 IV-4 的卖单和 4-HWWF 的 WinterCo. Central Station 买单逐档撮合，计入税费、运费和滑点。打算运到目的地自行挂售时，可切换到“挂单估算”，实际成交时间和售价取决于市场。

表中日均量为目的星域最近 30 个完整 UTC 日的成交总量除以 30。占用天数为撮合数量除以日均量。单站订单与星域成交量的统计范围不同。

### 验证结果

- 640 项自动化测试通过。单表滚动和排序覆盖 26、105、5,749 条模拟结果。
- Windows x64 运行包通过三轮基础自检、静态数据扩展自检和三轮各 33 个普通页面的检查。已在隔离目录验证从 3.7.4 升级、启动失败恢复和回退。
- 军团权限和 5、10、20 个角色的并发负载使用模拟数据验证。真实军团数据、游戏多开和连续 24 小时运行尚未实测。

## 安装与更新

- 3.7.4 用户可在设置中检查更新。已使用 3.7.5 本地候选版的用户不会收到同版本更新提示。文件版本 3.7.5.2 与本次正式版程序一致。
- 首次安装请核对 ZIP 的 SHA-256，解压到可写目录后运行 `EveDealer.Desktop.exe`，无需另装 .NET SDK。
- 手动升级前请退出旧程序，备份原程序、配置和 `data` 目录。将新包解压到临时目录，只替换原目录中的 `EveDealer.Desktop.exe`，保留配置和数据。回退程序不会回退数据库。

## 使用提醒

- 仅从本仓库的 [Releases](https://github.com/zhp8059/EveDealer-Desktop-Releases/releases) 下载运行包。可用 PowerShell 核对压缩包摘要。

  ```powershell
  Get-FileHash -Algorithm SHA256 .\EveDealer-3.7.5-win-x64.zip
  ```

- 程序更新会检查附件长度、SHA-256、程序标识和版本。更新依赖发布仓库权限与 HTTPS，不要求正式代码签名。
- 请勿公开分享 `data` 目录、`dealer.db`、备份、日志、授权令牌或角色数据。本仓库不存放源码、开发资料或用户数据。
