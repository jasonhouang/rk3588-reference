# Rockchip RK3588/RK3588S 技术文档集

本目录包含 Rockchip RK3588 系列 SoC 的核心技术文档，以及配套电源管理芯片 (PMIC) 的规格书。适用于基于 RK3588 平台的硬件原理图设计、PCB 布局以及底层软件驱动开发。

## 📂 目录结构与文件清单

### 1. SoC 核心文档 (根目录)
| 文件名 | 大小 | 文档用途 |
| :--- | :--- | :--- |
| `Rockchip_RK3588_Datasheet_V1.3-20220328.pdf` | 1.4 MB | **标准版 SoC 数据手册**：引脚定义、电气特性、封装信息、电源管理、复位与时序要求。 |
| `Rockchip_RK3588S_Datasheet_V1.3-20220310.pdf` | 2.5 MB | **简化版 SoC 数据手册**：RK3588S 是面向成本和功耗优化场景的版本（引脚兼容，部分外设控制器减少）。 |
| `Rockchip RK3588 TRM V1.0-Part1-20220309.pdf` | 54 MB | **技术参考手册 (Part 1)**：CPU 架构、内存控制器、CRU (Clock/Reset)、GIC 中断、基础接口 (GPIO, I2C, SPI, UART, PWM)。 |
| `Rockchip RK3588 TRM V1.0-Part2-20220309.pdf` | 53 MB | **技术参考手册 (Part 2)**：多媒体子系统 (VPU/NPU/GPU/ISP)、高速接口 (PCIe, USB 3.1, HDMI/DP, MIPI CSI/DSI)、SDMMC。 |

### 2. 配套电源管理芯片 (power/ 目录)
该目录包含 RK3588 官方参考设计中常用的电源管理芯片规格书。
| 文件名 | 芯片型号 | 用途 |
| :--- | :--- | :--- |
| `Rockchip RK806 Datasheet...` | **RK806** | **核心 PMIC**。专为 RK3588 设计的高性能电源管理芯片，支持多路大电流 DCDC 输出（CPU/GPU/NPU 动态调压）和 LDO。 |
| `Rockchip RK860 Datasheet...` | **RK860** | **辅助 DC-DC 转换器**。常用于给内存 (DDR) 或外围高速接口供电。 |
| `FUSB302B.pdf` | **FUSB302B** | **USB PD 控制器**。用于管理 USB Type-C 接口的 Power Delivery 协议和 CC 引脚逻辑。 |

## ⚙️ RK3588 系列详细参数

### 处理器核心 (CPU)
*   **架构**：ARMv8.2-A (64-bit)，大小核架构 (big.LITTLE)。
*   **大核 (Performance)**：4x ARM Cortex-A76，主频最高 **2.4GHz**。每核配备 128KB L1 I-Cache, 128KB L1 D-Cache，共享 **3MB L2 Cache**。
*   **小核 (Efficiency)**：4x ARM Cortex-A55，主频最高 **1.8GHz**。每核配备 64KB L1 I-Cache, 32KB L1 D-Cache，共享 **1MB L2 Cache**。

### 图形与神经网络加速 (GPU & NPU)
*   **GPU**：ARM Mali-G610 MP4，支持 OpenGL ES 3.2, OpenCL 3.0, Vulkan 1.2，支持 AFBC (帧缓冲压缩) 降低带宽。
*   **NPU**：6 TOPS 算力，支持 INT4/INT8/INT16 混合精度量化，内置 1MB SRAM 加速数据流。

### 内存与存储 (Memory & Storage)
*   **内存支持**：LPDDR4x-4266 (32-bit x2) 或 LPDDR5-6400 (32-bit x2)。最大支持 32GB 容量。
*   **eMMC**：eMMC 5.1，支持 HS400/HS200/SDR104。
*   **SD卡**：SD 3.0 (SDR104)。
*   **SPI Flash**：Quad-SPI (QSPI)，支持 XIP (eXecute-In-Place)。

### 多媒体编解码 (VPU)
*   **视频解码 (Decoder)**：
    *   8K@60fps (H.264/H.265/VP9)
    *   4K@60fps (AV1/AVS2)
*   **视频编码 (Encoder)**：
    *   8K@30fps (H.265)
    *   4K@60fps (H.265/H.264)
    *   支持 8K@30fps 或 4K@60fps + 1080P 双路并发编码。
*   **图像处理器 (ISP)**：16M@30fps，支持 8 路 MIPI 输入汇聚，内置 HDR 处理和 3D 降噪算法。

### 高速接口 (Connectivity)
*   **显示输出**：
    *   1x HDMI 2.1 TX (最高 8K@60fps)。
    *   2x MIPI DSI (可配置为 4-lane 或 2x 2-lane，最高 4K@60fps)。
*   **视频输入**：
    *   最高支持 4 路 MIPI CSI (可配置为 1x4-lane, 2x4-lane, 3x4-lane, 4x2-lane 等多种组合)。
*   **总线接口**：
    *   1x PCIe 3.0 x4 (RK3588) / x2 (RK3588S)。
    *   2x USB 3.1 Gen1 (Type-A/Type-C 模式切换)。
    *   2x USB 2.0。

## 📖 文档使用指南

1.  **硬件工程师 (原理图/PCB 设计)**：
    *   使用 **Datasheet** 查询芯片的引脚分配表 (Pin Assignment)、电源域 (Power Domain) 划分、推荐外围电路以及 PCB 布局约束。
    *   特别注意 I/O 电压域 (VDDIO) 的匹配，RK3588 支持多种电压的 IO Bank (1.8V/3.3V)。
    *   参考 **power/** 目录下的 RK806 文档进行 PMIC 周边电路设计，确保 CPU/GPU 动态调压稳定。
2.  **驱动工程师 (U-Boot / Kernel / BSP)**：
    *   使用 **TRM** 查询寄存器地址、位定义、时钟树结构 (Clock Tree) 和设备树节点 (Device Tree) 属性。
    *   对于自定义外设或调试底层问题，TRM 是定位寄存器配置和中断号 (IRQ Number) 的权威来源。
3.  **多媒体/AI 开发者 (NPU / VPU / ISP)**：
    *   使用 **TRM Part 2** 了解编解码器支持的格式、NPU 的数据流架构以及 ISP 的输入通路配置。

---

## ⚖️ 免责声明 (Disclaimer)

本仓库提供的文档仅供开发参考与学习使用。所有文档的版权均归 **Rockchip Electronics Co., Ltd.** 所有。
如需获取最新版本文档或商业用途授权，请访问瑞芯微电子官方网站或联系官方授权代理商。
