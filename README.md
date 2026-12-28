# tweakbyjie ⚡

<p align="center">
  <strong>面向 Windows 10 / 11 的模块化系统底层调优、BCD 启动配置与游戏性能优化工具集</strong>
</p>

<p align="center">
  <a href="https://github.com/3304711297/tweakbyjie/releases"><img src="https://img.shields.io/github/v/release/3304711297/tweakbyjie?style=flat-square&color=blue&label=Latest%20Release" alt="Latest Release"></a>
  <a href="https://github.com/3304711297/tweakbyjie/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/3304711297/tweakbyjie/ci.yml?branch=main&label=CI%20Check&style=flat-square" alt="CI Status"></a>
  <img src="https://img.shields.io/badge/PowerShell-5.1%20%7C%207%2B-5391FE?style=flat-square&logo=powershell" alt="PowerShell">
  <img src="https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011-0078D6?style=flat-square&logo=windows" alt="Platform">
  <a href="https://3304711297.github.io/youshouldknow/项目导航/覆盖矩阵/"><img src="https://img.shields.io/badge/Docs%20Coverage-100%25%20Verified-brightgreen?style=flat-square" alt="Documentation Coverage"></a>
  <img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="License">
</p>

---

> ⚠️ **重要风险声明**：这是面向个人设备和测试环境的高级系统调优工具，**不是“无脑一键加速”**。所有涉及底层 BCD、系统服务与安全配置的操作均包含完整的状态快照备份机制。在执行高风险修改前，请确保理解其影响并已记录原始系统状态。

---

## ⚡ 30 秒极速上手

### 1. 下载推荐与完整性校验
普通使用请直接前往 [GitHub Releases](https://github.com/3304711297/tweakbyjie/releases) 下载最新版本的 **精简运行包 ZIP**（`tweakbyjie-v*.zip`）以及附带的 `SHA256SUMS.txt` 校验和文件，解压到本地任意目录（无需编译或安装开发依赖）。

**安全完整性校验（推荐）**：
为了防御供应链投毒、网络传输劫持或本地下载损坏，在解压运行前强烈建议在终端中校验包的 SHA256 指纹：

```powershell
# 方式 1：使用 Get-FileHash 直接计算本地发行包的 SHA256 哈希
Get-FileHash .\tweakbyjie-v*.zip -Algorithm SHA256

# 方式 2：单行自动化比对 Release 附带的 SHA256SUMS.txt
$expected = (Get-Content .\SHA256SUMS.txt).Split(' ')[0].Trim()
$actual   = (Get-FileHash .\tweakbyjie-v*.zip -Algorithm SHA256).Hash
if ($actual -ieq $expected) {
    Write-Host "[PASS] SHA256 完整性校验通过 ($actual)" -ForegroundColor Green
} else {
    throw "SHA256 校验失败！预期: $expected，实际: $actual"
}
```

### 2. 启动菜单
右键“开始”菜单 → 选择 **Windows 终端（管理员）** 或 **PowerShell（管理员）**，进入解压目录后运行：

```powershell
# 推荐启动方式（自动优先使用 PowerShell 7，未安装时无缝回退至系统内置 5.1）
.\tweakbyjie.cmd

# 或手动通过指定运行时启动
powershell -ExecutionPolicy Bypass -File .\tweakbyjie.ps1       # Windows PowerShell 5.1
pwsh -NoProfile -ExecutionPolicy Bypass -File .\tweakbyjie.ps1       # PowerShell 7+
```

---

## 🎯 菜单模块功能速览与知识库联动

脚本所有调优项与知识库 [YouShouldKnow 覆盖矩阵](https://3304711297.github.io/youshouldknow/项目导航/覆盖矩阵/) 保持 100% 严密对齐与双向映射：

| 选项 | 模块名称 | 核心调优内容与实现 | 原理解析 (YouShouldKnow) |
| :---: | :--- | :--- | :--- |
| **1** | **核心游戏/系统性能优化** | GameDVR、MMCSS 调度、HAGS 硬件加速、Memory Compression、NTFS 8.3、TRIM、CPU 安全缓解（子项 3）与易受攻击驱动黑名单（子项 5） | [CPU 优化对应说明](https://3304711297.github.io/youshouldknow/项目导航/CPU优化与tweakbyjie对应说明/) · [GPU 调度管线](https://3304711297.github.io/youshouldknow/项目导航/GPU调度与显示管线/) · [驱动黑名单机制与代价](https://3304711297.github.io/youshouldknow/系统调优与安全/易受攻击驱动黑名单机制与关闭代价/) |
| **2** | **高级 BCD / 计时器与启动** | 高精度计时器、`nx` 执行保护、TPM Boot Entropy、驱动签名检查（内置 BCD 快照回滚） | [Windows 启动配置解析](https://3304711297.github.io/youshouldknow/系统知识/Windows启动配置与tweakbyjie对应说明/) |
| **3** | **开启测试模式** | 开启 `testsigning`、系统调试与 `nointegritychecks`（适用于驱动开发/无签名驱动测试） | [Windows 启动配置解析](https://3304711297.github.io/youshouldknow/系统知识/Windows启动配置与tweakbyjie对应说明/) |
| **4** | **关闭测试模式** | 恢复关闭 `testsigning` 与 `debug`，按设计保留 `nointegritychecks` 基础配置 | [Windows 启动配置解析](https://3304711297.github.io/youshouldknow/系统知识/Windows启动配置与tweakbyjie对应说明/) |
| **5** | **关闭安全中心 (高风险)** | 深度配置 Defender、SmartScreen 策略，需输入 `I-UNDERSTAND-RISK` 确认 | [Defender 风险与恢复边界](https://3304711297.github.io/youshouldknow/系统知识/Defender删除脚本风险与恢复边界/) |
| **6** | **系统服务优化** | 精简 30 个冗余服务为 Disabled、7 个设为 Manual；操作前自动落盘 `service-backup.json` | [Windows 服务优化原则](https://3304711297.github.io/youshouldknow/系统调优与安全/Windows服务优化原则/) |
| **7** | **超性能电源计划** | 导入并激活 `ultimate-performance.pow`，自动备份并支持恢复上一电源计划 | [电源计划创建与优化指南](https://3304711297.github.io/youshouldknow/系统知识/电源计划创建与优化指南/) |
| **8** | **原生 NVMe 驱动切换** | 基于 ViVeTool 特性开关启用 Windows 11 原生 NVMe 驱动栈（支持快照还原） | [存储与 NVMe 原理](https://3304711297.github.io/youshouldknow/内存与存储/存储与NVMe原理/) |
| **9** | **清除 EFI 锁定 (Device Guard)** | 执行 SecConfig.efi 解锁流程，内置 BitLocker 状态强制检测 | [VBS 与系统安全缓解](https://3304711297.github.io/youshouldknow/系统调优与安全/VBS与系统安全缓解/) |
| **10** | **虚拟化 / VBS / Hyper-V** | 独立查看、关闭或配置 VBS 与 Hyper-V 虚拟化环境 | [VBS 与系统安全缓解](https://3304711297.github.io/youshouldknow/系统调优与安全/VBS与系统安全缓解/) |
| **11** | **MPO (多平面叠加) 管理** | 提供 3 种互斥的社区防掉帧/防闪烁排障模式，按首次快照恢复（无快照时失败关闭） | [GPU 调度与显示管线](https://3304711297.github.io/youshouldknow/项目导航/GPU调度与显示管线/) |
| **12** | **竞技游戏网络 QoS 策略管理** | 为游戏流量配置 DSCP 46 优先标记与网络 QoS 策略（吸收自 Kiwi-Tweaks 与 ALit-NetworkOptimizer），操作前自动落盘策略快照 | [Windows 游戏网络 QoS 策略与 DSCP 原理](https://3304711297.github.io/youshouldknow/网络通信/Windows游戏网络QoS策略与DSCP原理/) |
| **13** | **PCIe 设备 MSI 中断管理** | 为 GPU、网卡、NVMe 存储启用消息信号中断（MSI）模式，消除传统 IRQ 冲突，内置白名单安全隔离；启用后清理历史工具写死的 `Affinity Policy\DevicePriority` 中断绑核（删除前先快照） | [社区降延迟调机清单辨析](https://3304711297.github.io/youshouldknow/系统调优与安全/社区降延迟调机清单辨析/) |
| **14** | **系统休眠与快速启动管理** | 安全关闭休眠（powercfg -h off 并删除 C:\hiberfil.sys 释放数十 GB 磁盘空间），规避快速启动硬件热重启脏缓存，支持一键恢复与快照 | [社区降延迟调机清单辨析](https://3304711297.github.io/youshouldknow/系统调优与安全/社区降延迟调机清单辨析/) |
| **15** | **系统体检与虚拟内存建议** | 只读体检 PCIe 链路（x4/x8/x16）、VC++ v14 运行库缺失、内存当前/标称频率与 NVIDIA App 自动优化；另含虚拟内存分配建议与手动向导，全程只读不代改 | [Windows 虚拟内存设置指南](https://3304711297.github.io/youshouldknow/系统知识/Windows虚拟内存设置指南/) |
| **16** | **着色器缓存扫描与清理** | 扫描 DirectX / NVIDIA / AMD / Intel 缓存目录，逐文件删除（不跟随目录联接、保留目录）；缓存可再生，不产生备份、不可还原 | [着色器缓存与清理边界](https://3304711297.github.io/youshouldknow/显卡优化/着色器缓存与清理边界/) |
| **17** | **游戏 exe 配置** | 为指定游戏写入禁用全屏优化、高性能 GPU 首选项与 IFEO CPU 高优先级；只设 CPU（IFEO 的 IoPriority 只支持 Normal 及以下），写入前保存三项原值、可还原 | [全屏优化、窗口化游戏优化与 GPU 首选项](https://3304711297.github.io/youshouldknow/显卡优化/全屏优化与窗口化游戏优化/) |
| **18** | **帧率测量（PresentMon）** | 仓库内置 PresentMon v2.6.0（Intel 签名，MIT），采集同一场景的基线/变更后帧时间，比较平均 FPS、1% Low、P99 与卡顿；单轮 MVP 明确提示噪声 | [游戏性能验证流程](https://3304711297.github.io/youshouldknow/项目导航/游戏性能验证流程/) |
| **19** | **网络低延迟与网卡/PCI/USB 节能关闭** | 有线物理网卡每接口 `TcpAckFrequency=1`/`TCPNoDelay=1`；WcmSvc 无线节能策略、网卡类 DWORD 节能值归零与 `PnPCapabilities=24`、Enum 设备电源管理值、`USBHUB3`/`pci`/`usbccgp` 节能开关。检测到电池（笔记本/掌机）或无线/虚拟网卡时整段跳过，写入前落 `network-backup.json`（吸收自 xos-playbook ①②） | [Windows 游戏网络 QoS 策略与 DSCP 原理](https://3304711297.github.io/youshouldknow/网络通信/Windows游戏网络QoS策略与DSCP原理/) |
| **20** | **安全削弱（XOS B 组，高风险）** | 13 项逐项执行、默认什么都不做：篡改防护、CI 信誉策略、System Guard、Defender 云保护、UAC、管理代码签名、svchost 缓解、KeyGuard、PowerShell 审计、受保护事件日志、内核 DMA 保护、系统级进程缓解。每项 `I-UNDERSTAND-RISK` 确认（B13 另用 `I-UNDERSTAND-MITIGATIONS-OFF`），写入前落 `security-weakening-backup.json`（逐值原类型原值 + 进程缓解 XML），可整体恢复（吸收自 xos-playbook 3.2 节 B 组） | [VBS 与系统安全缓解](https://3304711297.github.io/youshouldknow/系统调优与安全/VBS与系统安全缓解/) |
| **21** | **可选偏好与系统行为（XOS 第 4 节候选）** | 6 项逐项执行、默认不做：关闭鼠标加速（MouseSpeed/Threshold1/2）、关闭 FTH、启用长路径（`LongPathsEnabled=1`）、PrintScreen 直出截图、关闭输入应用预加载（仅 HKCU）、关闭壁纸主色自动提取；每项写入前落 `preferences-backup.json`，可整体恢复。第 4 节「明确不建议纳入」的疑似候选（SvcHostSplit*、MiracastForceDisable、WARP 驻留、全局动画裁剪、NoLazyMode）未纳入 | [社区降延迟调机清单辨析](https://3304711297.github.io/youshouldknow/系统调优与安全/社区降延迟调机清单辨析/) |

---

## 🛡️ 安全防御体系与执行机制

### 1. 启动预检与智能模块灰掉 (Preflight)
脚本启动时会自动执行硬件与系统环境扫描（`scripts/preflight.ps1`），若环境不满足前置条件，对应菜单项将显示 `[不适用] (原因)` 并自动禁止触发：
- **Secure Boot 开启或状态未知时** ── 自动灰掉 **菜单 3 / 4（测试模式）**；
- **检测到第三方杀毒软件或无法确认杀软状态时** ── 自动灰掉 **菜单 5（安全中心）**；
- **未检测到或无法确认 ViVeTool 时** ── 自动灰掉 **菜单 8（原生 NVMe）**；
- **BitLocker 开启时** ── 自动灰掉 **菜单 9（清除 EFI 锁）**，防止改变 TPM 度量导致锁盘；全部预检项均无法读取时同样阻止（模块内部另有 BitLocker 强制预检，查询失败时直接拒绝执行）；
- **无法读取 Windows 构建号时** ── 自动灰掉 **菜单 10（VBS / Hyper-V）**。

### 2. 高风险双重短语确认
对于会降低系统安全边界或修改 EFI 启动状态的操作（菜单 1 → 3/5、菜单 2 → 3、菜单 5、菜单 9 和菜单 20），必须按提示输入完整的区分大小写短语：
`I-UNDERSTAND-RISK`
菜单 20 的 B13（系统级进程缓解关闭）另用 `I-UNDERSTAND-MITIGATIONS-OFF`。
输入任何其他字符或直接回车将立即安全取消，不做任何系统变动。

### 3. 非交互式与自动化命令行接口
支持通过参数直接指定模块队列，用于自动化批量部署：

```powershell
# 1. 非交互队列：每个仍有子菜单的模块都必须显式给出动作
.\tweakbyjie.cmd -RunModule "7,11" -Action "7=1,11=0"

# 2. 显式无人值守应用 QoS；-AcceptDefaults 才会放行高风险确认
pwsh -NoProfile -ExecutionPolicy Bypass -File .\tweakbyjie.ps1 `
  -RunModule "12" -Action "12=1" -AcceptDefaults
```

* **动作格式**：`-Action "模块编号=子操作"`，例如 `1=3-2`（模块 1 的 CPU 缓解应用，仍需 `-AcceptDefaults` 放行高风险确认）、`1=5-2`（关闭易受攻击驱动黑名单）、`5=2`（恢复 Defender）、`12=1`（应用 QoS）；缺少动作会在执行前直接报参数错误，绝不等待 `Read-Host`。
* **会话日志自动落盘**：所有命令行及交互输出均自动写入 `%LOCALAPPDATA%\tweakbyjie\logs\session-*.log`。
* **标准退出码规范**：`0` 成功/无失败，`2` 参数错误，`4` 全项失败，`5` 部分失败。

### 3.1 Agent 调用：只读检测 JSON

Agent 应先用只读检测获取机器状态，再决定是否修改：

```powershell
pwsh -NoProfile -File .\tweakbyjie.ps1 -Detect -Json
```

- `-Detect` 只读、不需要管理员、不启动会话日志；`-Json` 只输出一个 JSON 对象到 stdout（纯 ASCII，非 ASCII 转 `\uXXXX`，避免代码页截断），便于解析；
- 返回 `schemaVersion` / `os` / `cpu` / `gpu` / `memory` / `health`，其中 `health.results[].status` 为 `OK` / `Attention` / `Info` / `N/A`；
- `-Detect` 不能与 `-RunModule` / `-Action` / `-NonInteractive` / `-AcceptDefaults` 组合；`-Json` 只能与 `-Detect` 组合；
- 面向 Agent 的完整操作契约（模块动作、红线、退出码）见仓库根 [`SKILL.md`](./SKILL.md)。

### 4. 状态快照与全模块回滚机制 (Rollback & Backup)

针对底层系统调整的不确定性，本项目构建了严密的**状态快照（Snapshot）与回滚（Rollback）防御闭环**，遵循三大安全设计原则：
1. **首次快照保护（First Snapshot Protection）**：所有涉及系统配置变更的模块在首次执行优化前，均会自动抓取当前原始状态快照（`Ensure-*Backup`）。若快照已存在，系统绝不覆写，确保保留纯净“出厂”基线，避免二次优化污染初始状态。
2. **硬件与系统标识绑定（Machine Binding）**：带 `Binding` 字段的 JSON 快照通过 `Get-BackupMachineId` 注入基于本机注册表 `MachineGuid` 的加盐 SHA256 签名。回滚时严格进行版本号与机器标识双重验证；电源 `.pow` 与游戏 QoS 快照使用各自的格式/名称校验，不能把任意快照跨机器当作精确恢复依据。
3. **Fail-Closed 闭环恢复**：找不到快照、文件损坏或结构校验未通过时，立即拒绝并阻断操作，绝不伪造成功假象。

仓库已内置 13 个独立的 `Modules/Backup.*.ps1` 备份恢复模块，全面覆盖各关键调优层：

| 备份恢复模块 | 快照存储文件 | 备份与回滚覆盖范围 | 核心导出函数 |
| :--- | :--- | :--- | :--- |
| **Backup.Registry.ps1** | `registry-backup.json` | 核心优化与系统行为注册表键值（GameDVR、MMCSS、Prefetch、TRIM、Memory Compression 等） | `Ensure-RegistryBackup`<br>`Restore-RegistryBackup` |
| **Backup.Bcd.ps1** | `bcd-backup.json`<br>`testmode-backup.json`<br>`testmode-debugger-backup.json` | BCD 底层启动参数、测试模式状态与原始 `dbgsettings` | `Ensure-BcdBackup`<br>`Ensure-BcdDebuggerBackup`<br>`Restore-BcdDebuggerBackup` |
| **Backup.SecurityMitigation.ps1** | `security-mitigation-backup.json` | CPU 硬件安全缓解状态（`FeatureSettingsOverride` 与 `FeatureSettingsOverrideMask` 掩码） | `Ensure-SecurityMitigationBackup`<br>`Restore-SecurityMitigationBackup` |
| **Backup.DriverBlocklist.ps1** | `driver-blocklist-backup.json` | 易受攻击驱动黑名单状态（`VulnerableDriverBlocklistEnable`，菜单 1 子项 5） | `Ensure-DriverBlocklistBackup`<br>`Restore-DriverBlocklistBackup`<br>`Test-DriverBlocklistBackupSchema` |
| **Backup.Service.ps1** | `service-backup.json` | Windows 系统服务状态（37 个受管服务的原始 `StartMode` 启动类型、延迟启动与运行状态） | `Ensure-ServiceBackup`<br>`Restore-ServiceBackup` |
| **Backup.Defender.ps1** | `defender-policy-backup.json` | Windows Defender 与安全中心策略（95 项组策略/注册表状态及 Run 启动项，含结构验证） | `Ensure-DefenderPolicyBackup`<br>`Restore-DefenderPolicyBackup`<br>`Test-DefenderBackupSchema` |
| **Backup.Nvme.ps1** | `nvme-backup.json` | 原生 NVMe 驱动切换状态（SafeBoot 最小安全引导状态与 ViVeTool 特性开关，防止引导故障） | `Ensure-NvmeBackup`<br>`Restore-NvmeSafeBootBackup` |
| **Backup.Vbs.ps1** | `vbs-backup.json` | 虚拟化 / VBS / Hyper-V 配置（Device Guard 注册表、BCD `hypervisorlaunchtype` 与可选功能） | `Ensure-VbsBackup`<br>`Restore-VbsBackup` |
| **Backup.Mpo.ps1** | `mpo-backup.json` | 多平面叠加 (MPO) 显示管线排障状态（DWM `OverlayTestMode`、`OverlayMinFPS` 等配置） | `Ensure-MpoBackup`<br>`Restore-MpoBackup` |
| **Backup.GameQos.ps1** | `$env:TEMP\gameqos-backup.json` | 竞技游戏 QoS 策略（DSCP 46）；首次快照不覆盖、严格名称校验、写入后回读与失败回滚 | `Ensure-GameQosBackup`<br>`Restore-GameQosBackup` |
| **Backup.Msi.ps1** | `msi-backup.json` | 核心硬件 PCIe 设备 MSI 中断配置、消息上限与 `Affinity Policy\DevicePriority` 中断绑核（白名单排除声卡与桥芯片） | `Ensure-MsiBackup`<br>`Restore-MsiBackup` |
| **Backup.Network.ps1** | `network-backup.json` | 网络低延迟与网卡/PCI/USB 节能开关（逐值记录原值/原类型/原本不存在；无线与虚拟网卡不纳管） | `Ensure-NetworkBackup`<br>`Restore-NetworkBackup`<br>`Test-NetworkBackupSchema` |
| **Backup.Hibernate.ps1** | `hibernate-backup.json` | 系统休眠开关与快速启动注册表状态（`HibernateEnabled`、`HiberbootEnabled`，含结构校验） | `Ensure-HibernateBackup`<br>`Restore-HibernateBackup`<br>`Test-HibernateBackupSchema` |

*(注：电源计划模块 `Modules/Power.ps1` 亦内置原生 `power-backup.pow` 方案导出与精准回滚机制)*

#### 回滚与恢复使用方式
- **交互式菜单回滚**：运行主菜单后进入对应子模块，选择回滚/还原子选项即可（例如：模块 1 子项 4 恢复注册表优化、模块 7 子项 2 恢复上一电源计划、模块 10 子项 3 恢复虚拟化快照、模块 11 子项 4 恢复 MPO 默认、模块 14 子项 2 恢复休眠等）。
- **程序化 / 命令行直接恢复**：以管理员身份运行终端，点源加载主脚本后直接调用恢复函数：
  ```powershell
  # 1. 点源加载核心函数库（跳过管理员权限自提直接导入）
  $env:TWEAK_SKIP_ADMIN_CHECK = "1"
  . .\tweakbyjie.ps1

  # 2. 按需执行单项模块状态精准回滚
  Restore-RegistryBackup -Section All    # 回滚核心及系统行为注册表优化
  Restore-ServiceBackup                 # 恢复 37 项受管服务原始状态
  Restore-DefenderPolicyBackup          # 恢复安全中心与 Defender 组策略
  Restore-VbsBackup                     # 恢复虚拟化与 VBS 配置
  Restore-MpoBackup                     # 按首次快照恢复 MPO 显示管线（无快照时失败关闭）
  Restore-GameQosBackup                 # 恢复网络 QoS 策略
  Restore-MsiBackup                     # 恢复 PCIe 设备 MSI 中断配置（含 Affinity Policy\DevicePriority）
  Restore-NetworkBackup                 # 恢复网络低延迟与网卡/PCI/USB 节能开关（无快照时失败关闭）
  Restore-HibernateBackup               # 恢复系统休眠与快速启动配置
  ```

---

## 📂 项目架构与关键组件

```text
tweakbyjie/
├── tweakbyjie.cmd           # 双运行时智能启动器 (pwsh / powershell 5.1)
├── tweakbyjie.ps1           # 核心加载器 Loader (带版本注入与全局会话管理)
├── SKILL.md                 # Agent 操作契约（检测/执行/还原红线与模块动作）
├── Modules/                 # 模块化实现目录 (纯调度 + 独立功能模块)
│   ├── Common.ps1           # 日志、退出码与基础通用工具库
│   ├── Adapters.ps1         # 注册表与系统调用副作用隔离适配器
│   ├── Backup.*.ps1         # 各模块独立快照保存与恢复闭环，共 13 个
│   ├── Registry.ps1         # 模块 1: 核心优化
│   ├── Bcd.ps1              # 模块 2/3/4: BCD 启动与测试模式
│   ├── Defender.ps1         # 模块 5: 安全中心策略
│   ├── Service.ps1          # 模块 6: 服务优化与快照
│   ├── Power.ps1            # 模块 7: 电源计划
│   ├── Nvme.ps1             # 模块 8: NVMe 驱动
│   ├── Virtualization.ps1   # 模块 9/10: EFI 锁清除与虚拟化 / VBS
│   ├── Mpo.ps1              # 模块 11: MPO 管理
│   ├── GameQos.ps1          # 模块 12: 竞技游戏网络 QoS 策略
│   ├── Msi.ps1              # 模块 13: PCIe 设备 MSI 中断模式管理
│   ├── Network.ps1          # 模块 19: 网络低延迟与网卡/PCI/USB 节能关闭（仅有线 + 无电池）
│   ├── Hibernate.ps1        # 模块 14: 系统休眠与快速启动管理
│   ├── Diagnostics.ps1      # 模块 15 只读体检: PCIe / VC++ v14 / 内存频率 / NVIDIA App 自动优化
│   ├── Pagefile.ps1         # 模块 15: 虚拟内存只读诊断与调优建议指引
│   ├── ShaderCache.ps1      # 模块 16: 着色器缓存扫描与清理（维护项，不可还原）
│   ├── GameExe.ps1          # 模块 17: 游戏 exe 配置（FSO / GPU 首选项 / IFEO CPU 优先级）
│   ├── PresentMon.ps1       # 模块 18: 帧率测量（PresentMon 采集 / 基线对比）
│   └── Menu.ps1             # 114 行高内聚纯菜单调度链
├── tools/
│   └── PresentMon/          # 模块 18 内置 PresentMon v2.6.0（Intel 签名，MIT）
├── scripts/preflight.ps1    # 启动前置条件只读探测器
└── ultimate-performance.pow # 超性能电源计划源文件 (SHA256 校验保障)
```

---

## 🤝 贡献与测试

本项目采用 Pester 6 进行单元测试与往返测试（Roundtrip Tests）；这些测试不替代真实 Windows BCD/EFI/服务/Defender/NVMe 集成验证：

```powershell
# 运行完整 Pester 自动化测试套件
$env:TWEAK_SKIP_ADMIN_CHECK = "1"
Invoke-Pester -Path .\tests\
```

---

## 🧬 上游采纳与外部依赖

本项目的部分调优项吸收自以下优秀开源项目，在叠加自身的快照备份、前置校验与回滚体系后落地为独立模块或注册表策略。仓库同时维护**上游看门 CI**（`upstream-watch`，每周一/三/五北京时间 10:00 自动巡检）：下表来源（含外部工具依赖）均已登记进 `tools/upstream-sources.json`（标注「已移出看门」者除外，其条目转入 `retired` 仅作署名与历史留档），看门跟踪其**全部分支的完整提交区间**（基线到头部的每条 commit 均列入 Issue 明细）与最新 release，并自动发现远端新增/消失的分支，发现更新时自动开启 `upstream-watch` 标签 Issue 提醒，避免吸收内容随上游迭代而失联：

| 来源项目 | 仓库 | 吸收内容与落地位置 |
| :--- | :--- | :--- |
| **Kiwi-Tweaks** (v2.0，**已移出看门**) | `contactkiwitweaks-stack/Kiwi-Tweaks`（已返回 404） | 竞技游戏网络 QoS 优化思路 → 菜单 12「竞技游戏网络 QoS 策略管理」（`Modules/GameQos.ps1`，DSCP 46 数据包优先）。2026-12-21 复核原仓返回 HTTP 404、账号公开仓库数为 0，条目已转入 `tools/upstream-sources.json` 的 `retired` 字段留档（不迁移至疑似同名第三方仓 `Kxwie/Kiwi-Tweaks-Free`——其为旧版 v1.5 `.bat`，且账号分叉有恶意软件仓库 `SchubiRat`） |
| **Atom-Tool-Box** (0.2.0) | [ProjectAtomOS/Atom-Tool-Box](https://github.com/ProjectAtomOS/Atom-Tool-Box) | WPBT 固件注入防御（`DisableWpbtExecution`）、任务栏右键直接结束任务（`TaskbarEndTask`）、PowerShell Core 遥测关闭 → 菜单 1 核心优化注册表策略（`Modules/Registry.ps1`）。**0.2.0（`5826a03`）评估结论：0 项吸收**——新增的 AppX 批量卸载、Windows Update 策略页、启动项/右键菜单/个性化管理器属新功能面，超出本项目固定范围；`wuauserv`/`UsoSvc`/`WaaSMedicSvc` 停用、关闭防火墙/Defender、暂停更新至 2099 等破坏性开关按铁律排除；`disabledynamictick` 强制计时器与 timer resolution 锁定属玄学项不吸收。其 v0.2.0 自审中被证伪的 39 项虚假可见调优（`NvCplUsePerfOptimization`/`MultiGpuSupport`/`GPUPreferences`/`DisableHWAcceleration` 等）与本项目现有实现无关，未引入 |
| **MPO-GPU-FIX**（社区排障经验） | [RedDot-3ND7355/MPO-GPU-FIX](https://github.com/RedDot-3ND7355/MPO-GPU-FIX) | MPO 防掉帧/防闪烁排障注册表方案参考 → 菜单 11「MPO 管理」（详见 [优化详情文档](docs/reference/OPTIMIZATION-DETAILS.md)） |
| **defendnot** (v1.6.0) | [es3n1n/defendnot](https://github.com/es3n1n/defendnot) | WSC 安全中心与驱动驻留检测启示 → 菜单 5「关闭安全中心」（`Modules/Defender.ps1`，CIM 驱动多维运行态探测、Server SKU 识别与 Restore 范围闭环） |
| **Win11Tuned** (v1.4.0) | [Kaciras/Win11Tuned](https://github.com/Kaciras/Win11Tuned) | MRT 恶意软件删除工具推送阻断、文件资源管理器搜索建议禁用、Kernel-EventTracing 日志抑制与 NTFS 上次访问时间更新优化（0x80000001） → 菜单 1「系统行为优化」（`Modules/Registry.ps1`） |
| **windows-defender-remover** (release13-rev1) | [ionuttbara/windows-defender-remover](https://github.com/ionuttbara/windows-defender-remover) | SecurityHealthService 平台服务删除、SettingsPageVisibility 策略幂等合并 → 高级物理移除脚本（`defender-removal.ps1`，排除误杀 ActionCenter GUID，严格守护系统基线） |
| **ALit-NetworkOptimizer** (master) | [xiaoX-bgs11/ALit-NetworkOptimizer](https://github.com/xiaoX-bgs11/ALit-NetworkOptimizer) | Minecraft Java（`javaw.exe`）与基岩版（`Minecraft.Windows.exe`）QoS 策略画像 → 菜单 12「竞技游戏网络 QoS 策略管理」（`Modules/GameQos.ps1`，纯组策略注册表落地，坚决排除其 WinDivert 内核劫持与单向发包轰炸） |
| **XOS** (原 `imribiy/xos-playbook` 已撤下 404，随 `d407b96` 合并回主仓 `imribiy/XOS` `Source/Playbook/`；原 `dev` 分支已随 v1.1.8–v1.1.10 合入并删除，当前跟踪 `main` 分支，Release `v1.2.0` / Playbook `V0.831`，复核基线 `b1f1886`) | [imribiy/XOS](https://github.com/imribiy/XOS)（`Source/Playbook/`） | TimerCoalescing 防合并、PageCombining 内存去重禁用、GPU `TdrDelay`（**已跟随上游由 10 改 12 秒**）、DWM 滚轮零延迟微调、PCIe 设备 MSI 中断模式与 `Affinity Policy\DevicePriority` 清理 → 菜单 1 / 菜单 13。**2026-11-20 本轮吸收 ①②**：① 每接口 `TcpAckFrequency`/`TCPNoDelay`（仅有线物理网卡）与 ② 网卡/PCI/USB 节能关闭（只改已存在 REG_DWORD、先快照、可逐值还原）→ 新增菜单 19「网络低延迟与网卡/PCI/USB 节能关闭」（`Modules/Network.ps1` + `Modules/Backup.Network.ps1`）。未吸收：③ PowerThrottlingOff/EnergyEstimationEnabled（全局关节能，桌面门禁外溢风险）、④ 任务栏悬停 250ms 与 SmoothScroll=0（观感类，非延迟收益）、⑤ Segment Heap 只读检测（上游写法错位，不照抄）；**2026-11-20 第二轮（用户明确要求）**：把人工清单 `docs/reference/XOS-PLAYBOOK-INVENTORY.md` 3.2 节 B 组「安全削弱」27 条动作全部吸纳为**菜单 20「安全削弱」**（`Modules/SecurityWeakening.ps1` + `Modules/Backup.TypedValues.ps1` + `Modules/Backup.SecurityWeakening.ps1`）：拆成 13 个逐项开关，默认什么都不做，每项单独确认，写入前落 `security-weakening-backup.json`（逐值原类型原值 + 进程缓解 XML），可整体恢复；B03 的 HVCI 复用菜单 10、B07 复用菜单 1→3，不重复写同一值。**同一轮第三批**：第 4 节 6 个候选吸纳为**菜单 21「可选偏好与系统行为」**（`Modules/Preferences.ps1`，快照 `preferences-backup.json`）；第 4 节末尾「明确不建议纳入」的疑似候选未纳入。dev 相对 main 新增的 WaitToKillServiceTimeout / HiberbootEnabled 关闭快速启动 / Reserved Storage 未经批准，仅登记不吸收；**2026-12-05 评估 `0ed60c3→d0e8e2e`（v0.817–v0.822，issue #16）**、**2026-12-18 评估 `d0e8e2e→907b4c8`（XOS 1.1.2–1.1.7 Beta / Playbook V0.825–V0.829，拆出 31 个 `!task` 子文件）**、**2026-12-21 评估 `907b4c8→06c3d10`（v1.1.8–v1.1.10 / Playbook V0.830，issue #19：仅改 BCD 版本标签、AppX 移除超时与 Edge 卸载后顺序、1 行日志）**、**2026-12-23 评估 `06c3d10→0ccf829`（issue #21：仅 README ISO builder 警示）**与 **2026-12-28 评估 `0ccf829→b1f1886`（v1.2.0 / Playbook V0.831，issue #22；上游重写历史，tree SHA 核验一致：仅改 BCD 版本标签、`ReservedStorage.ps1` 残留状态重试修复、ToolkitRs 更新/ISO/漂移追踪与 README 警示）**均 **0 项吸收**（新增 AppX 分组 / `.cab` 关联 / Defender 服务循环 / IFEO / Windows Update / 高风险网卡与 D3 关停均排除），清单与核查脚本已迁回 `imribiy/XOS` 并刷新至 `main @b1f1886`（864 条动作全部 reviewed）。已撤下的原独立仓 `imribiy/xos-playbook` 留档于 `tools/upstream-sources.json` 的 `retired` 字段 |
| **Delta Force Graphics Optimizer** (公开源码 v0.23.0.13 / Release v0.23.0.56) | [Leonard8818/-Delta-Force-Graphics-Optimizer](https://github.com/Leonard8818/-Delta-Force-Graphics-Optimizer) | 选择性还原的冲突检测设计（记录工具写入值，还原前比对，检测到后续修改则拒绝覆盖）→ `Modules/Backup.Registry.ps1`；四项只读体检的实现思路（PCIe 链路 / VC++ v14 / 内存频率 / NVIDIA App 自动优化）→ `Modules/Diagnostics.ps1`（模块 15）。未采纳显卡型号伪装、隐藏电源项与自动调优状态机；公开源码停在 v0.23.0.13，Release v0.23.0.56（issue #22 评估：仍同指提交 `9fab79d`，0 项源码增量），只按公开源码吸收机制，不运行其二进制 |
| **Win11Tuned**（af76b2c→859676c 评估记录） | [Kaciras/Win11Tuned](https://github.com/Kaciras/Win11Tuned) | **判定：7 项提交全部不采纳、0 项吸收**（区间头 SHA `859676c`；评估日期 2026-11-11；issue #13）。原因：`d6ce323` 迁移 MSTest v4 与 `bda538d` 升级依赖属上游自身测试框架 / NuGet 基建，与本仓 PowerShell 模块化脚本无关；`83fc7ce` 停用 Ndu 驱动、`8046b01` 停用 CldFlt 云文件过滤服务、`ab75947` 从网卡解绑 `ms_pacer`（QoS Packet Scheduler，与菜单 12 DSCP 46 策略冲突）、`859676c` 关闭 LLMNR 协议与 OneSettings 连接、`fe216be` 禁用 FeatureConfig/UsageData 三个遥测计划任务，均属粗暴停用核心系统服务 / 驱动 / 协议 / 计划任务且无本仓快照回滚保障，按『排除破坏性 / 玄学修改』铁律不吸收进模块化脚本。基线已由 `af76b2c` 推进至 `859676c`，评估结论同步登记于 `tools/upstream-sources.json` 的 `note` 字段 |

外部工具依赖：

| 工具 | 仓库 | 用途 |
| :--- | :--- | :--- |
| **ViVeTool** | [thebookisclosed/ViVe](https://github.com/thebookisclosed/ViVe) | 菜单 8「原生 NVMe 驱动」依赖其 A/B 特性开关能力（特性 ID 60786016 + 48433719）；未检测到时该菜单项自动灰掉 |
| **PresentMon** (v2.6.0) | [GameTechDev/PresentMon](https://github.com/GameTechDev/PresentMon) | 模块 18 的帧时间采集器；随仓库分发 `tools/PresentMon/PresentMon.exe`（SHA256 `b2a706bc6ad475749e3b7e3409263aa1e6906d45bdcf993f6dbc0f660188f1af`，Intel 签名，MIT），不自动下载 |

> 上游清单（含同步的 commit 与版本号）以机器可读格式维护在 `tools/upstream-sources.json`。新增采纳来源时需同步更新该文件并接入看门 CI，保持文档、清单与 CI 三方一致。

<details>
<summary><strong>🚫 已拉黑来源（默认折叠，点击展开）</strong></summary>

下列仓库经人工核验后**永久拒绝**：只登记在 `tools/upstream-sources.json` 的 `blocked` 字段（不进 `sources`），看门 CI 巡检时显式跳过并打印 `⛔` 提示，避免日后被"看起来像同类优化工具"骗进采纳清单。

| 仓库 | 核验日期 | 拉黑理由 |
| :--- | :--- | :--- |
| `Badgenyamultiplexer/pc-game-fps-doctor`<br>（**仓库与作者账号均已删除**） | 2026-11-08 初核<br>2026-11-20 复核 | 冒名投放仓库：README 自称 Rust + Tauri 的 VALORANT 一键卡顿诊断/修复工具，仓库内既无 Tauri crate 也无任何触碰 Windows 的实现（`cargo tauri build` 无法构建），`app/ui/app.js` 是只用 `setTimeout` 把 118 FPS 播成 231 FPS 的演示稿；发布物同样对不上——v1.2.3 资产是改名后的 Notepad++ 更新器 WinGup 5.31（带合法 DigiCert 签名）+ `libcurl.dll` 下载器，v1.2.4 是 `vercel/pkg` 打包的 Node 22 单文件（无签名），内含 4×14 MiB 不透明分块载荷；提交与 CHANGELOG 日期早于仓库创建时间，历史为伪造。**禁止下载、禁止运行、禁止吸收任何所谓调优项**。**2026-11-20 复核：`repos/Badgenyamultiplexer/pc-game-fps-doctor` 与 `users/Badgenyamultiplexer` 均返回 404 —— 仓库已删库、作者账号已注销** |

> **关于已删库来源**：上表条目已从 GitHub 消失（仓库与作者账号均返回 404），因此不再保留可点击链接。**拉黑结论不因上游消失而解除**——同名仓库若日后重新出现，视为**另一个主体**，须按首次核验流程重新取证（发布物与源码是否对得上、签名主体、提交历史真实性），不得直接采信，也不得因「原链接已 404」就当作已失效；`tools/upstream-sources.json` 的 `blocked` 条目同样永久保留，看门逻辑不依赖上游是否可达（仓库 404 时巡检仅跳过、不会误判为「分支消失」）。

</details>

---

## ❓ 常见问题 (FAQ)

<details>
<summary>为什么某些菜单项显示 [不适用]？</summary>

这是启动预检（`scripts/preflight.ps1`）的正常行为：**Secure Boot 开启或无法确认**时菜单 3 / 4（测试模式）灰掉；**检测到或无法确认第三方杀软状态**时菜单 5（安全中心）灰掉；**未检测到或无法确认 ViVeTool** 时菜单 8（原生 NVMe）灰掉；**BitLocker 启用或无法确认**时菜单 9（清除 EFI 锁）灰掉；无法读取 Windows 构建号时菜单 10（VBS / Hyper-V）灰掉。修复对应前置条件后重新运行脚本，即可恢复可选中状态。

</details>

<details>
<summary>脚本会自动重启电脑吗？</summary>

不会。重启询问属于会话级收尾，即使 `-AcceptDefaults` 无人值守模式也维持默认「不重启」，待重启修改会保留，由你自行决定何时重启。

</details>

<details>
<summary>快照文件能拷到另一台电脑回滚吗？</summary>

不能。快照内置基于本机 `MachineGuid` 的加盐 SHA256 签名，回滚时严格校验机器标识，跨机器拷贝的快照会被拒绝。

</details>

<details>
<summary>日志与退出码在哪里看？</summary>

日志自动写入 `%LOCALAPPDATA%\tweakbyjie\logs\session-*.log`；退出码 `0` 成功/无失败，`2` 参数错误，`4` 全项失败，`5` 部分失败。

</details>

---

## 📄 开源许可

本项目采用 [MIT 许可证](LICENSE) 开源。
