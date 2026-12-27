# Ubuntu 驱动与直通补丁 — 灵域 R9 5900H

这台灵域 R9 5900H 最早在 PVE 里装的是 Ubuntu，Vega 8 核显直通**第一次就是在 Ubuntu 上打通的**，Win11 的直通是沿用这套宿主机配置演进的。这页把 Ubuntu 的驱动情况和补丁记录补齐。

## 实测记录（2026-11）

- 系统：Ubuntu 26.04.1 LTS Desktop，PVE 虚机，4 核 / 16GB / 200GB，2026-11-18 装完。
- 上电视的第一条路线是 RDP：宿主机跑轻量桌面 + FreeRDP 全屏连虚机。踩坑：这版 Ubuntu 的 GNOME 是 Wayland-only，没有 X11 会话，xrdp 里 GNOME 起不来（黑屏只有鼠标）；换 XFCE + xserver-xorg + xorgxrdp 后桌面稳定。Firefox / snap-store 这类 snap 应用在 xrdp 会话里打不开显示，Chromium 可以。
- 直通前三次失败：`failed to reset PCI device '0000:05:00.0'`，宿主机被挂死要物理断电。Above 4G、去掉虚拟显卡都不解决——卡点是宿主机侧 GPU 复位，客户机驱动根本没机会加载。
- 第四次靠 **vendor-reset** 打通：补丁后 Ubuntu 里 `lspci` 显示 Cezanne [1002:1638]、Kernel driver in use: amdgpu，`/dev/dri/card0` 和 `renderD128` 齐全，HDMI 音频（snd_hda_intel）和 USB 控制器一起直通成功，硬件加速直接出画面，不再需要 RDP 中转。
- 之后核显转给 macOS 虚机试用；2026-11-29 Ubuntu 虚机按机主决定删除，ISO 一并删除，无系统备份保留。

## Ubuntu 需要哪些驱动

一句话：**基本不用装。** 和 Windows 最大的区别就在这。

| 驱动 | Ubuntu 情况 |
|---|---|
| Vega 8 核显 | 内核自带 `amdgpu` 驱动 + Mesa，开箱即用，硬件加速正常。不需要 AMD 官网的 AMDGPU-PRO 闭源包，桌面用途别装 |
| HDMI 音频 | 内核自带 `snd_hda_intel`，直通音频功能后自动识别 |
| USB 控制器 | 内核自带 xhci 驱动 |
| 虚拟磁盘/网卡 | VirtIO 驱动内核自带，装机时就能认盘认网，不用像 Windows 那样手动加载 |
| QEMU Guest Agent | `apt install qemu-guest-agent`，宿主机侧启用 Agent 后两边通 |
| 芯片组/网卡/声卡（裸机） | 绝大多数内核自带；无线网卡少数型号要装 firmware 包（`linux-firmware` 一般已含） |

所以 Ubuntu 没有「驱动备份」这回事——重装系统驱动就在内核里。要备份的是**宿主机侧直通配置**，见下。

## 宿主机侧补丁（Ubuntu 直通打通的那套）

1. **vendor-reset 0.1.1**：在 `device-db.h` 里给 0x1638 加条目（当时映射为 AMD_NAVI10），配 udev 规则把 `reset_method` 设为 `device_specific`，DKMS 编译，加入 `/etc/modules` 开机加载。
   - 注意版本演进：Ubuntu 当时用 NAVI10 映射就通了；后来 Win11 直通时驱动报 FAILED_POST_START，把映射改成 **VEGA10** 并叠加 pcie/x-vga、GOP ROM、隐藏 hypervisor 后才稳定。两个系统结论不同，别混用，见 [PATCHES.md](PATCHES.md)。
2. **内核参数**：`amd_iommu=on iommu=pt pcie_acs_override=downstream,multifunction initcall_blacklist=sysfb_init video=efifb:off video=vesafb:off kvm.ignore_msrs=1`。
   - 血泪教训：**不要把 `vfio-pci.ids=...` 写进内核参数**，宿主机开机就黑屏挂死，只能在 GRUB 菜单手动删掉那段才能进系统。
3. **驱动黑名单**：宿主机 `/etc/modprobe.d/blacklist.conf` 黑名单 amdgpu、radeon、snd_hda_intel，让设备绑 vfio-pci 而不是被宿主机占用。
4. **虚机配置**：`vga: none`，hostpci0=GPU、hostpci1=HDMI 音频、hostpci2/3=USB 控制器，OVMF + q35，onboot 按需。
5. **不要乱加的虚机选项**：`amd-sev`、`intel-tdx` 这类 CPU 不支持的安全虚拟化选项一旦误开，虚机直接起不来（KVM 初始化失败），删掉才恢复。

## Ubuntu vs Win11 直通对照

| | Ubuntu | Win11 |
|---|---|---|
| 显卡驱动 | 内核 amdgpu，开箱即用 | 必须装指定版 31.0.21925.1001，新版蓝屏 |
| 装机认盘认网 | VirtIO 内核自带 | 要手动加载 VirtIO 驱动 |
| vendor-reset 映射 | NAVI10 当时可通 | 改 VEGA10 + 整套叠加才稳定 |
| 驱动备份 | 不需要 | 必须导出备份防更新换版 |
