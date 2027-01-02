<div align="center">

# 灵域 R9 5900H Win11 驱动与补丁

**裸机 + PVE直通 · 全部本机实测结论**

哪些驱动能用、哪些会蓝屏黑屏，一次说清

![10号项目 · 真机实测](https://img.shields.io/badge/10%E5%8F%B7%E9%A1%B9%E7%9B%AE%20%C2%B7%20%E7%9C%9F%E6%9C%BA%E5%AE%9E%E6%B5%8B-orange?style=for-the-badge)

![CPU](https://img.shields.io/badge/CPU-Ryzen%209%205900H-red) ![Windows](https://img.shields.io/badge/Windows-11-blue) ![PVE](https://img.shields.io/badge/PVE-passthrough-orange)

[驱动清单](docs/DRIVERS.md) · [补丁清单](docs/PATCHES.md) · [Ubuntu记录](docs/UBUNTU.md)

作者 / Author: Eirco518 · X: @EircosaiboAI

</div>

> **备注：我们的主机是灵域 R9 5900H 迷你主机。** 本仓库全部实测结论都来自这台灵域主机。

灵域 R9 5900H 迷你主机（AMD Ryzen 9 5900H，Cezanne，8 核 16 线程，Vega 8 核显 `1002:1638`）跑 Windows 11 需要哪些驱动、哪些补丁的实测清单。分两种场景：**裸机直装 Win11** 和 **PVE 虚拟机 + Vega 8 直通**（本机实际用法）。结论来自 2026 年 11–12 月在本机上的完整装机、蓝屏、黑屏、驱动重装实测，不是抄通用教程。

**English summary:** Field-tested driver and patch checklist for Windows 11 on an AMD Ryzen 9 5900H mini PC (Cezanne, Vega 8 iGPU `1002:1638`), covering both bare-metal installs and the Proxmox VE VM with iGPU passthrough setup actually used here. Key findings: the verified-stable graphics driver is **31.0.21925.1001 (Adrenalin 26.5.2)**; Adrenalin 26.11.2 blue-screened this machine on install — do not use it here; passthrough needs the gnif/vendor-reset patch mapping device `0x1638` to the **VEGA10** reset routine (upstream maps it to NAVI10), plus `pcie=1,x-vga=1`, a GOP ROM on the audio function, and hypervisor hiding; VirtIO storage/NIC drivers must be loaded during Windows setup or the disk is invisible. Driver binaries are not redistributed here — official download links only.

> 作者 / Author: Eirco518 · X: @EircosaiboAI

> ⚠️ 本仓库只有清单、链接和配置要点，不包含任何驱动二进制、Windows 镜像或凭据。驱动请从 AMD、Red Hat/Fedora、Proxmox 官方渠道下载。

## 一句话结论

| 问题 | 结论 |
|---|---|
| 显卡驱动装哪个版本 | **31.0.21925.1001（Adrenalin 26.5.2）**，本机实测稳定、电视 HDMI 出画面 |
| 最新版 Adrenalin 能装吗 | 26.11.2 本机一装就蓝屏，系统文件还被搞坏过。**不要装**。26.12.1 是 Polaris/Vega 分支新版，本机未实测，想试先备份驱动再试 |
| 裸机 Win11 需要什么补丁 | 基本不需要。5900H 在 Win11 官方支持列表内，fTPM + Secure Boot 打开即可正常装 |
| PVE 虚机装 Win11 补丁在哪 | 补丁主要在**宿主机侧**：vendor-reset 改 VEGA10 复位、GOP ROM、pcie/x-vga、隐藏 hypervisor，见 [docs/PATCHES.md](docs/PATCHES.md) |
| 虚机里驱动装哪些 | AMD 显卡驱动（指定版本）+ VirtIO 全套 + QEMU Guest Agent，见 [docs/DRIVERS.md](docs/DRIVERS.md) |
| 驱动装完要做什么 | 立刻导出备份：`pnputil /export-driver * <备份目录>`，重装时直接喂回去 |

## 这颗 CPU / 这台机器有哪些问题，我们解决了什么

5900H 本身性能没问题，8 核 16 线程跑 Win11 绰绰有余。所有麻烦都出在**核显 Vega 8（Cezanne，`1002:1638`）**和**移动平台被塞进迷你主机 + 虚拟化直通**这两件事上。逐条实测记录：

| # | 问题 | 症状 | 我们怎么解决的 | 状态 |
|---|---|---|---|---|
| 1 | Vega 8 直通后驱动起不来 | 设备管理器里 AMD Radeon Graphics 感叹号，错误 `CM_PROB_FAILED_POST_START`，电视 HDMI 无信号 | vendor-reset 把 0x1638 的复位映射从上游默认的 NAVI10 改成 **VEGA10** 并重编模块；虚机加 `pcie=1,x-vga=1` + 本机 VBIOS romfile；音频功能挂 GOP ROM；隐藏 hypervisor。整套叠加后驱动正常启动、电视出画面 | ✅ 已解决 |
| 2 | 新版 AMD 驱动蓝屏 | Adrenalin 26.11.2 一装就蓝屏，之后 explorer.exe 启动即崩、系统文件损坏 | 锁定 **31.0.21925.1001（Adrenalin 26.5.2）**，只用 pnputil 装显示驱动本体、不跑全家桶向导；装好立刻导出备份防 Windows Update 换版 | ✅ 已解决 |
| 3 | 装机界面看不到硬盘 | Win11 安装程序报「找不到任何驱动器」 | Windows 不带 VirtIO 驱动：装机时手动加载 virtio-win 的 `vioscsi` 驱动；或先用 SATA 磁盘 + e1000 网卡装起来再补 | ✅ 已解决 |
| 4 | 装完没网 | 虚拟网卡无驱动，商店/更新都连不上 | 加载 `NetKVM` VirtIO 网卡驱动；临时方案用 e1000（Windows 自带驱动） | ✅ 已解决 |
| 5 | 驱动包下载损坏 | SDIO 下的 AMD 包解压 204 个 CRC 错误，INF 好、文件坏，pnputil 装不上 | 显卡驱动改从 AMD 官方下完整离线包手动装；SDIO 只当扫描补漏工具 | ✅ 已解决 |
| 6 | 未签名驱动确认框卡死 | Balloon 等驱动弹 Windows 安全确认，远程键鼠点不动，安装停滞 | 在虚机桌面用真鼠标点「安装」；或跳过非必需的未签名驱动 | ✅ 已解决 |
| 7 | 虚机内重启后电视黑屏 | 点「重启」后电视无信号，但虚机其实在运行 | 日常用关机再开机代替重启；黑屏时宿主机侧 stop/start 虚机，严重时整机断电静置 30 秒 | ⚠️ 缓解，未根治 |
| 8 | 核显显存共享内存 | Vega 8 无独立显存，剪视频时显存和内存互相抢 | 虚机内存给足（32GB），BIOS UMA 按需分配；认清这是硬件上限，不指望独显性能 | ⚠️ 硬件特性 |
| 9 | macOS 多核跑不起来 | PVE 里装 macOS 只有 1 核能进系统，2/4/8 核全卡死 | 放弃 macOS，虚机改 Win11；完整记录在姊妹项目 03 | ❌ 已放弃 |
| 10 | 无预装正版密钥 | ACPI 无 MSDM 表，Win11 无法自动激活 | 需要自备正版密钥；精简版系统也砍不掉激活 | ⚠️ 需自备密钥 |

## 缺少的驱动清单（装机时默认没有的）

Win11 原生镜像装到这台机器上，以下驱动**默认缺失或版本不对**，必须手动补，缺哪个出什么问题写清楚：

| 缺的驱动 | 不装的后果 | 补法 |
|---|---|---|
| AMD Vega 8 显示驱动（指定版 31.0.21925.1001） | 电视黑屏/无信号，或只有微软基本显示适配器的低分辨率画面，剪映等软件用不上核显加速 | AMD 官方下 Adrenalin 26.5.2，pnputil 只装显示驱动本体，见 DRIVERS.md |
| AMD HDMI 音频驱动 | 电视没声音 | 随 Adrenalin 包安装；前提是 GPU 音频功能已一起直通 |
| VirtIO SCSI 磁盘驱动（vioscsi） | 装机界面看不到硬盘，装不了系统 | 装机时从 virtio-win ISO 加载 `vioscsi\w11\amd64` |
| VirtIO 网卡驱动（NetKVM） | 装完没网，更新、商店、中文语言包都下不了 | 装机时加载 `NetKVM\w11\amd64`，或临时用 e1000 网卡 |
| VirtIO Balloon 驱动 | 宿主机无法动态回收虚机内存（不装也能用） | virtio-win-guest-tools 一并装；未签名确认框要真鼠标点 |
| VirtIO Serial + QEMU Guest Agent | 宿主机不能干净关机、看不到虚机 IP、备份不能冻结文件系统 | guest-tools 装齐 + 宿主机侧启用 Agent，两边都开 |
| 芯片组驱动（GPIO/SMBus/PSP 等） | 裸机时设备管理器一排感叹号、电源管理不全 | 裸机装 AMD Chipset Drivers；虚机里不需要 |
| 有线/无线网卡、蓝牙、声卡驱动 | 裸机时对应硬件不能用 | 按硬件 ID 确认芯片型号，去 Intel/Realtek/MediaTek 或整机厂商官网下 |

一句话：**虚机场景缺的是 VirtIO 全套 + 指定版 AMD 显卡驱动；裸机场景缺的是 AMD 芯片组 + 显卡 + 各外设厂商驱动。** 全部官方下载入口和安装顺序在 [docs/DRIVERS.md](docs/DRIVERS.md)。

## 文档

- [docs/DRIVERS.md](docs/DRIVERS.md) — 驱动清单：裸机 / 虚机分别装什么、版本、官方下载地址、安装顺序、踩过的坑
- [docs/PATCHES.md](docs/PATCHES.md) — 补丁清单：宿主机 vendor-reset 补丁、虚机配置补丁、Win11 本身的设置项
- [docs/UBUNTU.md](docs/UBUNTU.md) — Ubuntu 驱动与直通补丁：这台机器最早装的系统，核显直通第一次在 Ubuntu 上打通的完整记录（驱动开箱即用，补丁全在宿主机侧）
- [AGENTS.md](AGENTS.md) — 给其他 AI 助手的操作须知（哪些版本不要再试）

## 硬件背景

- CPU：AMD Ryzen 9 5900H（Zen 3 / Cezanne，8C/16T）
- 核显：AMD Radeon Graphics（Vega 8，`1002:1638`，无独显，显存共享内存）
- 主机：**灵域 R9 5900H 迷你主机**，64GB 内存，1TB NVMe
- 实际用法：Proxmox VE 宿主机，Win11 在虚机里跑，Vega 8 + HDMI 音频 + USB 控制器直通给 Win11，接电视当显示器
- 姊妹项目：[03-r9-5900h-macos-pve-notes](https://github.com/Eirco518/03-r9-5900h-macos-pve-notes)（同一台机器装 macOS 的记录，已放弃）

## 诚实标注

- 显卡驱动 31.0.21925.1001 稳定、26.11.2 蓝屏：本机实测。
- 直通修复是几个改动叠加后生效的（VEGA10 复位 + GOP ROM + 隐藏 hypervisor + pcie/x-vga），没有逐个隔离出哪一个是决定性因素，清单里全保留。
- 虚机内重启 Win11 后电视偶发无信号、需要宿主机侧处理：已知问题，未根治，见 PATCHES.md。
- 裸机场景的驱动清单按 AMD 官方支持页整理，本机没有裸机装过 Win11，未实测部分已标注。
