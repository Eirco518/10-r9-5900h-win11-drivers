# 驱动清单 — R9 5900H + Win11

## 场景 A：PVE 虚拟机 + Vega 8 直通（本机实测）

安装顺序很重要，顺序错了就是装机界面看不到硬盘、或者装完没网、或者电视黑屏。

### 1. VirtIO 驱动（装机时就要加载）

Windows 安装程序不带 VirtIO 驱动。虚机磁盘用 VirtIO SCSI、网卡用 VirtIO 时，必须在装机界面点「加载驱动程序」，从 virtio-win ISO 里选：

- 磁盘：`vioscsi\w11\amd64`（Red Hat VirtIO SCSI pass-through controller）
- 网卡：`NetKVM\w11\amd64`（Red Hat VirtIO Ethernet Adapter）

不加载的症状：装机界面「找不到任何驱动器」/ 装完没网。
偷懒替代：磁盘挂 SATA、网卡用 e1000，Windows 自带驱动能装能联网，性能略差。本机就是先用 SATA + e1000 把系统装起来再补驱动的。

- 官方下载：https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso
- 参考：https://pve.proxmox.com/wiki/Windows_11_guest_best_practices

### 2. VirtIO Guest Tools + QEMU Guest Agent（进桌面后装）

挂载 virtio-win ISO，运行 `virtio-win-guest-tools.exe`，一次装齐：

- VirtIO Balloon（内存气球）
- VirtIO Serial（宿主机通信通道，Guest Agent 靠它）
- QEMU Guest Agent（宿主机能干净关机、看虚机 IP、备份时冻结文件系统）
- SPICE Agent（剪贴板/分辨率，可选）

宿主机侧记得在虚机 Options 里启用 QEMU Guest Agent（`qm set <VMID> --agent enabled=1`），两边都开才通。

注意：Balloon 这类未签名驱动安装时会弹 Windows 安全确认框，必须在虚机桌面上用真鼠标点「安装」，远程键盘快捷键点不动它。

### 3. AMD 显卡驱动（版本是命门）

| 版本 | 结果 |
|---|---|
| **31.0.21925.1001（Adrenalin 26.5.2）** | ✅ 本机实测稳定，HDMI 电视出画面，剪映能用核显 |
| Adrenalin 26.11.2 | ❌ 一装就蓝屏，之后 explorer.exe 启动即崩、系统文件损坏，最后重装系统。**不要装** |
| Adrenalin 26.12.1（Polaris/Vega 分支） | 未实测。AMD 已把 Vega/Polaris 拆到独立维护分支，更新节奏和主线不同 |

安装方式（实测路线）：

1. 从 AMD 官方下 Adrenalin 26.5.2 完整离线包（约 623MB）。AMD 下载站需要浏览器 UA + Referer，直接 curl 容易拿到 HTML 报错页，核对文件是真 exe 再用。
2. **只装显示驱动本体，不要跑 Adrenalin 安装向导全家桶。** 解包后用 pnputil 装：
   ```
   pnputil /add-driver <解包目录>\u0201039.inf /install
   ```
   （`u0201039.inf` 是 31.0.21925.1001 的显示驱动 INF，覆盖 DEV_1638）
3. 重启后在设备管理器确认 AMD Radeon(TM) Graphics 状态正常（不是感叹号 / CM_PROB_FAILED_POST_START）。
4. 立刻备份全部驱动：
   ```
   pnputil /export-driver * C:\DriversBackup
   ```
   再把备份目录拷到宿主机/网盘。重装系统时把这个目录喂回去，省得再踩版本坑。

官方入口（选 Ryzen 5000 系列 → Ryzen 9 5900H，Previous Versions 里找 26.5.2）：

- https://www.amd.com/en/support/downloads/drivers.html
- 26.12.1 Polaris/Vega 分支说明：https://www.amd.com/en/resources/support-articles/release-notes/RN-RAD-WIN-26-12-1-POLARIS-VEGA.html

### 4. AMD HDMI 音频驱动

直通时 GPU 的音频功能（`05:00.1` 一类）要一起直通，驱动随 Adrenalin 包里的 AMD High Definition Audio 一起装。电视没声音先查这个设备有没有直通、驱动有没有感叹号。

### 5. 其他虚机内驱动

- 芯片组类（GPIO/SMBus/PSP 等）：虚机里看到的是虚拟硬件，基本由 Windows Update / VirtIO 包覆盖，不用单独装 AMD Chipset 驱动。
- USB 控制器直通后，键鼠等 USB 设备走 Windows 自带驱动。
- 无线网卡/蓝牙：如果把板载无线也直通进来，按网卡芯片型号装对应厂商驱动（Intel/Realtek/MediaTek 各不同，先看设备管理器硬件 ID 再下）。本机 Win11 走有线虚拟网卡，未直通无线，未实测。

### 6. SDIO（Snappy Driver Installer Origin）— 备选工具

- 官方：https://www.snappy-driver-installer.org
- 用途：离线补齐缺失驱动，本机用它扫出过 121 个可更新项。
- 坑：它下载的 AMD 驱动包出现过损坏（解压 204 个 CRC 错误，INF 是好的、文件是坏的）；脚本模式会被未签名驱动确认框卡死。结论：可以当扫描/补漏工具，**显卡驱动不要靠它**，按上面第 3 条手动装指定版本。

## 场景 B：裸机直装 Win11（按官方资料整理，未在本机实测）

5900H 在 Windows 11 官方支持 CPU 列表内，裸机不需要任何绕过补丁。驱动清单：

| 驱动 | 来源 | 说明 |
|---|---|---|
| AMD Software: Adrenalin Edition | amd.com 选 Ryzen 9 5900H | 核显 + HDMI 音频。优先整机厂商（OEM）提供的版本，AMD 官方也这么建议；没有 OEM 版再用公版。版本选择参考场景 A 的实测结论，慎追最新 |
| AMD Chipset Drivers | amd.com | 移动平台芯片组包（GPIO、SMBus、PSP、电源管理等）。裸机才需要，虚机不用 |
| 有线网卡 | 主板/整机厂商或 Realtek/Intel 官网 | 先看硬件 ID 确认芯片再下，不要用驱动精灵类工具 |
| 无线网卡 + 蓝牙 | Intel / Realtek / MediaTek 官网 | 同上，按芯片型号 |
| 声卡 | Realtek 官网或整机厂商 | 多数迷你主机是 Realtek ALC 系列，Windows Update 也能装上基础版 |
| NVMe | Windows 自带 | 一般不用单独装；Intel SSD 可选装 Intel 官方驱动，非必需 |
| 读卡器/指纹等 | 整机厂商 | 有就装，没有忽略 |

裸机 BIOS 设置：fTPM 打开（Win11 要求 TPM 2.0）、Secure Boot 打开、UMA 显存按需分配（核显共享内存，剪视频可适当调大，但会吃掉可用内存）。

## 通用纪律

- 驱动只从芯片/整机厂商官方站下，不用第三方驱动站和「驱动精灵」类工具（付费墙 + 捆绑 + 版本不可控）。
- 换显卡驱动前先导出备份当前驱动，蓝屏了能退回去。
- Windows Update 可能会自动把显卡驱动更新到新版本。装好指定版本后，在组策略/注册表里关掉驱动自动更新，或至少更新后核对版本号，被换掉就装回 31.0.21925.1001。
