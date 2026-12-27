# 补丁清单 — R9 5900H + Win11

先说清：**Win11 本身在这台机器上不需要破解类补丁。** 5900H 是 Win11 官方支持的 CPU。真正需要打补丁的是 PVE 宿主机侧的核显直通——Vega 8（Cezanne，`1002:1638`）直通是出了名的难搞，下面全是本机实测过的。

## 裸机场景

- BIOS 打开 fTPM（TPM 2.0）和 Secure Boot，Win11 正常安装，不需要绕过检查的注册表补丁。
- 精简版 Win11（如 Tiny11）只是预先砍了组件和安装检查，激活系统没被砍掉，仍然需要正版密钥激活；本机 ACPI 里没有预装 OEM 密钥（无 MSDM 表）。

## PVE 宿主机侧补丁（直通 Vega 8 必需）

### 1. vendor-reset：0x1638 必须映射到 VEGA10 复位（最关键）

gnif/vendor-reset 上游把 Cezanne 的 `0x1638` 映射到了 `AMD_NAVI10` 的 PSP mode1 复位流程，但它是 Vega/GCN 架构，复位不对，虚机里显卡驱动就报 `CM_PROB_FAILED_POST_START`、电视无信号。

改法：编辑 vendor-reset 源码 `src/device-db.h`，把 0x1638 那行改成：

```c
DEVICE_INFO(AMD_VEGA10)
```

重新编译安装模块后，宿主机日志应出现 `AMD_VEGA10: mode1 reset succeeded`。

- 上游：https://github.com/gnif/vendor-reset
- 注意：内核/PVE 大版本升级后 DKMS 模块要重编，升级前先确认 vendor-reset 还能不能编过，否则直通直接失效。

### 2. VBIOS romfile：用本机自己的

从宿主机 ACPI VFCT 表提取的 VBIOS 就是这块板子自己的，实测与在用 romfile 逐字节一致。不要用网上下载的其他板型 VBIOS。

虚机配置示例（PCI 地址按自己机器改）：

```
hostpci0: 0000:05:00.0,pcie=1,x-vga=1,romfile=vega8-1638.rom
hostpci1: 0000:05:00.1,pcie=1,romfile=AMDGopDriver_5600G.rom
```

- `pcie=1,x-vga=1`：让直通核显成为主显示，电视才出画面。副作用：noVNC 虚拟屏不再显示桌面（画面全在电视上），远程排查时要有心理准备。
- 音频功能（`.1`）挂 GOP ROM（Cezanne 家族的 AMDGopDriver），参考 isc30/ryzen-gpu-passthrough-proxmox 项目。

### 3. 隐藏 hypervisor

AMD 驱动在虚机里可能因为检测到虚拟化环境拒绝启动，虚机配置加：

```
cpu: host,hidden=1
args: -cpu 'host,-hypervisor,kvm=off'
```

### 4. IOMMU 与 vfio 绑定（基础项）

- BIOS 开 IOMMU（AMD-Vi），宿主机内核参数开 `amd_iommu=on iommu=pt`。
- GPU + HDMI 音频 + USB 控制器通常在同一个 IOMMU 组，要直通就整组直通。
- 宿主机不要加载 amdgpu 驱动占用核显，绑定 vfio-pci。

### 5. 生效方式与已知问题

- 上面 1–3 是叠加改动后一起生效的，没有逐个隔离验证哪一个是决定性因素。复刻时建议整套照做，不要只挑一个。
- 已知问题：虚机内点「重启」后电视偶发无信号，虚机本身其实在运行。恢复手段从轻到重：宿主机侧 `qm stop` + `qm start` 虚机；还不行就整机断电静置 30 秒再开机（本机实测有效）。日常用「关机再开机」代替「重启」更稳。
- 宿主机重启前注意外接 USB 硬盘等设备的影响，重启后核对直通设备和挂载是否都回来。

## Win11 虚机内设置项（不是补丁，但影响体验）

- 电源计划：高性能，避免核显/网卡节能导致电视黑屏或断连。
- 关闭快速启动：直通显卡 + 快速启动容易在开机时状态不对。
- 显卡驱动防自动更新：见 DRIVERS.md 通用纪律，防止 Windows Update 把 31.0.21925.1001 换成会蓝屏的新版。
- 远程桌面/串流作为电视无信号时的备用入口，提前开好。
