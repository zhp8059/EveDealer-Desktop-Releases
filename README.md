# EveDealer Desktop Releases

本仓库用于发布 EVE Dealer Windows 运行包、校验文件与更新说明。

## 当前发布

**[EVE Dealer 3.7.0 正式版](https://github.com/zhp8059/EveDealer-Desktop-Releases/releases/tag/v3.7.0)** · 2026-12-27 · Windows x64

[下载 Windows x64 运行包（222.8 MiB）](https://github.com/zhp8059/EveDealer-Desktop-Releases/releases/download/v3.7.0/EveDealer-3.7.0-win-x64.zip) · [下载 SHA-256 校验文件](https://github.com/zhp8059/EveDealer-Desktop-Releases/releases/download/v3.7.0/EveDealer-3.7.0-SHA256SUMS.txt) · [所有版本](https://github.com/zhp8059/EveDealer-Desktop-Releases/releases)

运行包 SHA-256 为 `3059A3720E5B748DE215238F4E726AFFBFE6F33F7D08158F4F56057803A2E2D9`。

## 3.7.0 更新内容

- **发明模拟**　在「工业生产 → 研究模拟 → T2 发明解码器对比」直接按 Ctrl+V 粘贴中文发明费用截图。保留源蓝图名称和从 EIV 到项目总费用的完整浮窗，程序会自动匹配目标蓝图并反推发明指数。无需手填安装费。快速连贴以最后一张为准，残图会提示补全并保留上一笔有效结果。
- **蓝图与行星开发**　更新静态数据后，即使配方条数不变，蓝图和发明目标也会刷新。行星开发按选定报价来源计算，挂单缺失或过期时暂停相应利润计算。
- **采购与利润**　区分卖一估价、逐档可成交金额和整单预算。正式利润采用整单预算。报价过期、缺价或深度不足时，保留扣除库存后的完整采购数量，暂停受影响的正式利润和自动推荐。
- **合同与忠诚点商店**　核对市场深度、蓝图成品估值、税费及运费，减少不完整报价对收益比较的影响。
- **窗口与后台同步**　减少重复刷新和页面重建，改善独立窗口切换、表格滚动与多角色同步时的响应。加强启动异常记录和数据库自检。

### 验证与使用范围

- 607 项自动化测试通过。解压程序完成 10 次基础自检、3 轮各 33 个可见入口检查和 1 次扩展自检。另有 6 个受限入口完成离线布局与权限检查。
- 两张原图在新加达里索迪约、设施税 0% 的条件下实测，银鹰级安装费为 279,614 ISK，奥尼克斯级为 406,033 ISK，与截图差额均为 0 ISK。截图反推值仅适合同星系、同时段试算。耗材另计，成功率按模拟技能计算。识别需 Windows 简体中文 OCR 支持。
- 5、10、20 个模拟角色的同步与界面切换测试通过。尚未验证真实游戏多开的帧率和 24 小时连续运行。

## 安装与更新

- **首次安装**　核对 ZIP 的 SHA-256，解压到可写目录，运行 `EveDealer.Desktop.exe`。Windows x64 自包含包无需另装 .NET SDK。
- **程序内更新**　可在设置中检查更新。3.7.0 为正式版，升级后默认只接收后续正式版。
- **手动升级**　退出旧程序，备份原程序、配置与 `data` 目录。解压新包到临时目录，只替换原目录中的 `EveDealer.Desktop.exe`，保留原配置和数据。程序回滚不会回滚数据库。

## 使用提醒

- 仅从本仓库的 [Releases](https://github.com/zhp8059/EveDealer-Desktop-Releases/releases) 下载运行包。可用 PowerShell 核对压缩包摘要。

  ```powershell
  Get-FileHash -Algorithm SHA256 .\EveDealer-3.7.0-win-x64.zip
  ```

- 程序更新会检查附件长度、SHA-256、程序标识和版本。更新依赖发布仓库权限与 HTTPS，不要求正式代码签名。
- 请勿公开分享 `data` 目录、`dealer.db`、备份、日志、授权令牌或角色数据。本仓库不存放源码、开发资料或用户数据。
