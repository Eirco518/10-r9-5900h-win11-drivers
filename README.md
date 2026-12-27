# 10-r9-5900h-win11-drivers（R9 5900H 在 Win11 上需要的补丁与驱动）

AMD Ryzen 9 5900H（Cezanne，8 核 16 线程，Vega 8 核显 `1002:1638`）跑 Windows 11 需要哪些驱动、哪些补丁的实测清单。分两种场景：**裸机直装 Win11** 和 **PVE 虚拟机 + Vega 8 直通**（本机实际用法）。结论来自 2026 年 11–12 月在本机上的完整装机、蓝屏、黑屏、驱动重装实测，不是抄通用教程。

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

## 文档

- [docs/DRIVERS.md](docs/DRIVERS.md) — 驱动清单：裸机 / 虚机分别装什么、版本、官方下载地址、安装顺序、踩过的坑
- [docs/PATCHES.md](docs/PATCHES.md) — 补丁清单：宿主机 vendor-reset 补丁、虚机配置补丁、Win11 本身的设置项
- [AGENTS.md](AGENTS.md) — 给其他 AI 助手的操作须知（哪些版本不要再试）

## 硬件背景

- CPU：AMD Ryzen 9 5900H（Zen 3 / Cezanne，8C/16T）
- 核显：AMD Radeon Graphics（Vega 8，`1002:1638`，无独显，显存共享内存）
- 形态：迷你主机，64GB 内存，1TB NVMe
- 实际用法：Proxmox VE 宿主机，Win11 在虚机里跑，Vega 8 + HDMI 音频 + USB 控制器直通给 Win11，接电视当显示器
- 姊妹项目：[03-r9-5900h-macos-pve-notes](https://github.com/Eirco518/03-r9-5900h-macos-pve-notes)（同一台机器装 macOS 的记录，已放弃）

## 诚实标注

- 显卡驱动 31.0.21925.1001 稳定、26.11.2 蓝屏：本机实测。
- 直通修复是几个改动叠加后生效的（VEGA10 复位 + GOP ROM + 隐藏 hypervisor + pcie/x-vga），没有逐个隔离出哪一个是决定性因素，清单里全保留。
- 虚机内重启 Win11 后电视偶发无信号、需要宿主机侧处理：已知问题，未根治，见 PATCHES.md。
- 裸机场景的驱动清单按 AMD 官方支持页整理，本机没有裸机装过 Win11，未实测部分已标注。
