# EveDealer Desktop Releases

本仓库用于发布 EVE Dealer Windows 运行包、校验文件与更新说明。

## 当前发布

**[EVE Dealer 3.7.3 正式版](https://github.com/zhp8059/EveDealer-Desktop-Releases/releases/tag/v3.7.3)** · 2026-12-27 · Windows x64

[下载 Windows x64 运行包（227.2 MiB）](https://github.com/zhp8059/EveDealer-Desktop-Releases/releases/download/v3.7.3/EveDealer-3.7.3-win-x64.zip) · [下载 SHA-256 校验文件](https://github.com/zhp8059/EveDealer-Desktop-Releases/releases/download/v3.7.3/EveDealer-3.7.3-SHA256SUMS.txt)

运行包 SHA-256 为 `0B06908B1BDFEA0BC3CC43DB5A16C0611CB9FDA8D9E3804F3FD09BA4724FBFD5`。

[上一个正式版 3.7.2](https://github.com/zhp8059/EveDealer-Desktop-Releases/releases/tag/v3.7.2) · [所有版本](https://github.com/zhp8059/EveDealer-Desktop-Releases/releases)

## 3.7.3 更新内容

- **EVE 登录**　修复本机时间偏慢时可能在授权后立即报错的问题。签发时间和生效时间最多允许领先本机 3 分钟，过期校验保持原有标准。登录和续期都会核对剩余有效期，提前 2 分钟按需刷新。
- **取消与重试**　等待浏览器授权时可点「取消登录」，关掉网页后也能重新发起。回调页提示返回软件确认结果，程序会区分回调超时、换取令牌失败和身份校验失败。
- **授权范围**　各登录入口统一申请 32 项业务权限，含邮件正文，另带公共项 publicData。已有角色保留原授权，需要新增权限时可重新登录。军团访问仍受角色职位限制。
- **蓝图采购**　可选「复制全部材料」或「扣除库存后复制」。按当前角色分别记住库存归属和地点。库存不完整、过期或同步失败时暂停相关抵扣，仍可复制全部材料。生产规划和批量采购也会重新核对库存。
- **物品与设置**　清空物品搜索后恢复目录、选中项和页码。角色授权页显示令牌有效期，刷新时保留仍然有效的选择。

### 验证结果

- 619 项自动化测试全部通过。模拟本机时间慢 120 秒，验证登录、读取和提前刷新。另测签发及生效时间领先 180 秒可通过，181 秒会拒绝。
- 解压后的程序连续 3 轮通过基础自检和 33 个页面检查，另通过公开静态数据扩展自检、3.7.2 升级与回滚演练。
- 测试使用公开数据和模拟角色，未验证远程测试机上的真实账号登录或游戏多开帧率。

## 安装与更新

- **程序内更新**　3.7.2 用户可在设置中检查更新，升级到 3.7.3 正式版。
- **首次安装**　核对 ZIP 的 SHA-256，解压到可写目录，运行 `EveDealer.Desktop.exe`。Windows x64 自包含包无需另装 .NET SDK。
- **手动升级**　退出旧程序，备份原程序、配置和 `data` 目录。解压新包到临时目录，只替换原目录中的 `EveDealer.Desktop.exe`，保留原配置和数据。回滚程序不会回滚数据库。
- **升级后首次抵扣**　若提示库存状态未知，请刷新对应角色或军团的资产。同步完成前仍可使用「复制全部材料」。

## 使用提醒

- 仅从本仓库的 [Releases](https://github.com/zhp8059/EveDealer-Desktop-Releases/releases) 下载运行包。可用 PowerShell 核对压缩包摘要。

  ```powershell
  Get-FileHash -Algorithm SHA256 .\EveDealer-3.7.3-win-x64.zip
  ```

- 程序更新会检查附件长度、SHA-256、程序标识和版本。更新依赖发布仓库权限与 HTTPS，不要求正式代码签名。
- 请勿公开分享 `data` 目录、`dealer.db`、备份、日志、授权令牌或角色数据。本仓库不存放源码、开发资料或用户数据。
