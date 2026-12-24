# Microsoft Store 应用离线安装与改区还原（DisplayCatalog / FE3 / WU）

## Purpose

在 Windows 上安装 Microsoft Store 分发的 MSIX/AppX 应用时，处理「商店锁区」「Store GUI 灰屏 / 初始化失败」「需要挂代理且装完恢复系统原样」等问题。核心路线有两条：

1. **常规路线**：临时改 Windows 国家/地区（`Set-WinHomeLocation`）+ 匹配地区的代理 → 运行官方安装器或 Store 商品页 → 装完还原地区与时区。
2. **离线通道（Store GUI 不可用时）**：直接调用微软官方 DisplayCatalog + FE3/WU 分发接口枚举并下载 `.msixbundle` / `.msix`，按 SHA1 校验后用 `Add-AppxPackage` 安装。全程只走微软官方域名，与商店版完全一致。

2026-12-24 实测跑通：Muse from Meta（Store ID `9PPFK9B2FP5M`，`Facebook.Muse_7.17.0.0`），在 Store GUI 持续灰屏的情况下经离线通道完成安装、改区与代理全程还原。

## 触发与不触发

触发（positives）：
- 「微软商店锁区 / 此应用尚未在你所在区域提供」「怎么改区装 Store 应用」
- 「Microsoft Store 灰屏 / 初始化失败 / 加载不出来，怎么装商店应用」
- 「绕过 Store GUI 离线下载 MSIX / msixbundle」「DisplayCatalog / FE3 / WU 取包」
- 「挂代理装完怎么把地区/时区/代理恢复原样」
- 「把 Store 应用装到指定目录 / D 盘」

不触发（clear negatives）：
- 第三方 `.exe` / `.msi` 安装包、绿色软件（直接常规安装即可）
- 破解、去签名、篡改包内容、绕过付费授权
- Linux/macOS/手机端应用安装

近似误触发（near misses）：
- Winget 装 Win32 应用 → 不走本 skill 的 MSIX 离线通道
- 仅想清理 Store 缓存（`wsreset.exe`）→ 属常规排障，见坑清单
- 已经装好只想启动/找启动程序 → 见「启动与验收」一节

## 红线（先读）

1. **只走微软官方域名与官方包**：`displaycatalog.mp.microsoft.com`、`fe3.delivery.mp.microsoft.com`、`tlu.dl.delivery.mp.microsoft.com`、`get.microsoft.com`、`apps.microsoft.com`。绝不从下载站取所谓「商店安装包」（历史上出现过仿冒包）。
2. **不破解、不改签名、不绕过付费授权**：离线通道只适用于免费或账号已拥有授权的应用；加密包（`.eappx`/`.emsix`/`.emsixbundle`）无法离线安装，遇到即停。
3. **所有临时改动逐项备份并还原**：国家/地区、时区、代理（WinINET/WinHTTP/进程环境变量）、「新的应用保存到」、注册表、目录 ACL。每改一项都记录原值，装完逐项回读校验。
4. **不擅自修改 TrustedInstaller 所有权或系统级 `PackageRoot`**：这属于侵入式系统变更，必须先向用户说明风险并取得明确授权；授权后也必须备份 ACL 与 owner 并精确还原。
5. **账号凭据与验证码由账号主人本人输入**，agent 不索要、不记录、不写入日志或 skill。
6. **提权由用户手动确认 UAC**：不绕过 UAC、不尝试提权漏洞；agent 沙箱若拦截 `Start-Process -Verb RunAs`、`winget`、`reg.exe` 等，直接给出管理员 PowerShell 命令让用户执行，不换等价方式绕过安全策略。

## 流程一：基线采集（动手前必做）

把原值写入一份基线文件（如 `<工作目录>\baseline.json`），至少包含：

```powershell
Get-WinHomeLocation                                  # GeoId（中国 45，美国 244，新加坡 215）
Get-TimeZone                                         # Id
(Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Appx').PackageRoot
(Get-ItemProperty 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Internet Settings') | Select ProxyEnable,ProxyServer
netsh winhttp show proxy
Get-AppxPackage                                      # 目标应用是否已装
Get-PSDrive C,D                                      # 各盘剩余空间
```

同时确认「设置 → 系统 → 存储 → 高级存储设置 → 保存新内容的位置 → 新的应用将保存到」当前的盘符，装完必须改回。

## 流程二：临时改区与代理

`Set-WinHomeLocation` 标准用户即可执行（无需管理员）：

```powershell
Set-WinHomeLocation -GeoId 244     # 美国；新加坡为 215
Get-WinHomeLocation                # 回读确认
```

- 代理节点地区要与系统地区一致（改美国区就用美国节点），节点在下载期间不要跳。
- 优先使用系统已有代理；若 agent 进程环境变量指向别的端口，对每次外网请求显式指定代理：

```powershell
$proxy = 'http://127.0.0.1:<PROXY_PORT>'
Invoke-WebRequest -Uri '<url>' -Proxy $proxy -UseBasicParsing
$env:HTTP_PROXY = $proxy; $env:HTTPS_PROXY = $proxy   # 仅当前进程，不改系统
```

- **不要随意把 WinHTTP 也改成代理**：实测 `netsh winhttp set proxy` 反而可能让 Store 报「初始化失败」；还原用 `netsh winhttp reset proxy`。
- 仅当官方安装器报区域限制且改 GeoId 无效时，才临时改时区（改时区需管理员，并先备份原 Id 再还原）。

## 流程三：官方安装器（Store GUI 正常时）

```powershell
# ProductId 从商店详情页 URL 获取，如 9PPFK9B2FP5M
Invoke-WebRequest -Uri "https://get.microsoft.com/installer/download/<ProductId>" -Proxy $proxy -OutFile '.\Installer.exe'
```

运行 `Installer.exe` 会拉起 Microsoft Store 商品页，点「安装」即可。装完直接进入流程五还原。若商店灰屏 / 初始化失败，转流程四。

## 流程四：Store GUI 不可用时的官方离线通道

全部请求经代理，按四步走（协议参考开源实现 `Liubsyy/LittleTools` 的 `download-microstore`，SOAP 模板可从该仓库 `download-microstore/xml/` 获取）：

### 1. DisplayCatalog 取应用元数据

```powershell
Invoke-RestMethod -Proxy $proxy `
  -Uri "https://displaycatalog.mp.microsoft.com/v7.0/products/<ProductId>?market=US&languages=en-us&fields=all"
```

从 `Product.DisplaySkuAvailabilities[].Sku.Properties` 取：
- `FulfillmentData.WuCategoryId`（WU 类别 ID，离线取包的关键）
- `PackageFamilyName`、`Packages[].PackageFullName`、`MaxDownloadSizeInBytes`
- `Packages[].FrameworkDependencies`（依赖包，如 `Microsoft.WindowsAppRuntime.2`）
- `FulfillmentType` 必须为 `WindowsUpdate`；若文件名以 `.eappx`/`.emsix` 开头是加密包，离线方案不适用

### 2. FE3 GetCookie + SyncUpdates 枚举包

向 `https://fe3.delivery.mp.microsoft.com/ClientWebService/client.asmx` POST SOAP 1.2（`Content-Type: application/soap+xml; charset=utf-8`）：
- `GetCookie` → 提取 `<EncryptedData>` 作为会话 cookie
- `SyncUpdates` → 按 `WuCategoryId` + 发布通道（Retail）枚举更新树，解析出每个包的 `UpdateID`、`RevisionNumber`、文件名、大小、SHA1（`Digest`）

### 3. GetExtendedUpdateInfo2 取 CDN 直链并下载

向 `https://fe3.delivery.mp.microsoft.com/ClientWebService/client.asmx/secured` POST，按 `UpdateID` + `RevisionNumber` 取 `<FileLocation>` 中的 `tlu.dl.delivery.mp.microsoft.com` 带签名直链，与元数据里的 SHA1 匹配。

```powershell
Invoke-WebRequest -Uri $url -Proxy $proxy -OutFile $dest -TimeoutSec 900 -UseBasicParsing
# 按元数据 Digest 校验 SHA1，不一致即弃用
```

### 4. Add-AppxPackage 安装（依赖优先）

```powershell
Add-AppxPackage -Path '.\<依赖包>.msix'
Add-AppxPackage -Path '.\<主包>.msixbundle'
```

标准用户即可安装到本人账户，无需管理员。验证：

```powershell
Get-AppxPackage -Name '<PackageIdentity>' | Select PackageFullName,Status,InstallLocation
```

## 流程五：还原临时设置并核对基线

逐项恢复流程一记录的原值：

```powershell
Set-WinHomeLocation -GeoId 45                        # 按基线值
Set-TimeZone -Id '<原时区 Id>'                        # 仅当改过
netsh winhttp reset proxy                            # 仅当改过
# 设置 → 保存新内容的位置 → 改回原盘符
```

再跑一次流程一的采集命令，与原值逐项比对，全部一致才算收尾完成。

## 流程六：启动与验收

MSIX 应用**不要直接双击包内 exe**，必须通过包身份激活：

```powershell
# 取 AppUserModelID
$pkg = Get-AppxPackage -Name '<PackageIdentity>'
"AUMID: shell:AppsFolder\$($pkg.PackageFamilyName)!App"

# 启动
Start-Process "shell:AppsFolder\$($pkg.PackageFamilyName)!App"
```

查真实启动程序：解析包目录下 `AppxManifest.xml` 中 `<Application Id="App" Executable="...">`（`Id=App` 通常是主入口，其余为宿主/辅助进程）。

## 安装位置的硬约束（核心结论）

**Store/MSIX 应用不能安装到任意指定目录（如 `D:\ProgramData`）。**

- 包体只能落在系统 `PackageRoot`（默认 `C:\Program Files\WindowsApps`）或该卷的 `WindowsApps` 受保护目录。
- 在「保存新内容的位置」选 D 盘后，Windows 会自动在 `C:\Program Files\WindowsApps\<包全名>` 建 junction 指向 `D:\WindowsApps\<包全名>`，**这才是官方支持的「装到 D 盘」形态**（C 盘只占一个链接，实体在 D 盘）。
- 以下 4 条非侵入路径实测均被 TrustedInstaller ACL 拒绝，不必重复踩：
  1. 直接改 `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Appx\PackageRoot`（Administrators 默认只读）
  2. 在 `C:\Program Files\WindowsApps` 下新建/重建 junction（拒绝访问）
  3. 在 `D:\WindowsApps` 下替换子目录为 junction（拒绝访问）
  4. `Add-AppxPackage -Register '<任意目录>\AppxManifest.xml'`（0x80073CF9「清单位于程序包根目录之外」）
- 唯一能强制落到任意目录的方式是取 `HKLM\...\Appx` 键所有权并改 `PackageRoot`，属侵入式系统变更；如需执行必须先备份 ACL 与 owner，完成后精确还原，且用户明确知情同意。

## 常见坑清单

- **Store GUI 灰屏/初始化失败**：`wsreset.exe`、重启 `WinStore.App`、切 WinHTTP 代理都可能无效；不要死磕 GUI，直接转流程四官方离线通道。
- **WinHTTP 代理副作用**：把 WinHTTP 指到本地代理可能让 Store 初始化失败；保持/还原直连。
- **代理环境不一致**：agent 进程环境变量可能指向非预期端口；所有下载显式 `-Proxy`，不依赖继承。
- **PowerShell 5.1 中文脚本乱码**：UTF-8 无 BOM 的 `.ps1` 会被按 GBK 解析报语法错；写文件补 UTF-8 BOM，或脚本全用 ASCII。
- **curl.exe 在部分环境下载 CDN 失败**：改用 `Invoke-WebRequest -Proxy` 并捕获明确错误信息。
- **源文件带 EFS `Encrypted` 属性**：`robocopy /COPYALL` 会卡死，`Copy-Item` 报「无法加密指定的文件」；用当前用户 `[IO.File]::OpenRead` 流式读取再 `[IO.File]::Create` 明文写入可无损复制（前提是文件哈希校验通过）。
- **`Remove-Item` 删 junction 弹确认**：提示「具有子项，并且未指定 Recurse」，按 Y 只删链接本身，但务必确认目标不是真实目录。
- **提权受限**：agent 沙箱可能拦截 `Start-Process -Verb RunAs`、`winget`、`reg.exe`；把管理员命令写进脚本交用户手动运行，脚本内做好基线备份与失败还原。
- **搜索/开始菜单同时灰屏**：多为 Shell UWP 渲染层卡顿，与安装改动无关；重启 `SearchHost`、`StartMenuExperienceHost` 可恢复，不必回滚安装。
- **Win10 桌面版闪退**：部分 Win10 机型启动 Muse 桌面端崩溃，Win11 普遍正常；遇此情况先回退网页版等官方修复。

## 不适用场景

- 付费/订阅应用、需要 Store 许可证解密的加密包（`.e*`）
- 不打算恢复临时系统设置、长期保留美区/全局代理的场景
- 想把 Store 应用强行安装到任意自定义目录且不接受 junction / 侵入式改注册表

## 来源

- 2026-12-24 实测：Muse from Meta（`9PPFK9B2FP5M`，`Facebook.Muse_7.17.0.0`），Store GUI 灰屏 → DisplayCatalog/FE3/WU 离线通道下载 + SHA1 校验 + `Add-AppxPackage` 安装成功，改区与代理全部还原。
- 协议与 SOAP 模板参考：`https://github.com/Liubsyy/LittleTools/tree/master/download-microstore`。
- 改区/恢复思路参考公开的 Muse Windows 桌面版安装教程（临时切 GeoId 244，装完切回 45）。
