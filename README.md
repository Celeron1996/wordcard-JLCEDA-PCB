# WordCard 正式硬件原理图说明（V1）

本项目基于现有 nRF52832 开发板方案重新设计，保留产品必要的核心电路，移除开发板上的 USB-UART、LED、SD 卡、六色 EPD 等非必要电路，并增加 4.2 V 锂电池供电、USB Type-C 充电、电池保护与电池电压测量电路。

当前按需求**只完成原理图设计与检查**，尚未进行正式 PCB 布局布线与制板文件输出。

## 1. 交付文件

位于 `D:\project\wordcard\hardware\`：

| 文件 | 说明 |
|---|---|
| `WordCard-Hardware-V1/` | 嘉立创 EDA 专业版 V4.1.78 工程完整副本（`.eprj3`） |
| `WordCard-Hardware-V1_Schematic.pdf` | 原理图 PDF（A4，单页） |
| `WordCard-Hardware-V1_Schematic.png` | 原理图高清 PNG（白底彩图） |
| `WordCard-Hardware-V1_BOM.csv` | 嘉立创 EDA 导出 BOM（含立创商城编号 C 号） |
| `WordCard-Hardware-V1_Netlist.net` | Protel 2 格式网表，可核对连接关系 |

工程同时保存在嘉立创 EDA 默认工程目录：`C:\Users\zhusl\Documents\LCEDA-Pro\projects\WordCard-Hardware-V1`。

## 2. 保留与新增电路

### 保留（核心最小系统）

- **U1 nRF52832-QFAA-R**（QFN48，512 KB Flash / 64 KB RAM，LCSC `C77540`）
  - 32 MHz 主晶振 X1 `X322532MOB4SI`（3225 封装，CL=12 pF），负载电容 C8/C9 = 22 pF（C0G）
  - 32.768 kHz 低速晶振电路（预留，可不上件）：X2 `FC-135 32.7680KA-A3`（3215 封装，CL=12.5 pF）接 `P0.00/XL1`、`P0.01/XL2`，负载电容 C27/C28 = 12 pF；当前固件默认使用内部 LFRC（见软件 README），后续如需外部 LFXO 时再贴装 X2/C27/C28 并调整 `sdk_config.h`
  - 内部 DC/DC 电路：DCC → L1 10 µH → L2 15 nH → DEC4，C7 1 µF；DEC1 100 nF（C1）；DEC3 100 pF（C6）；DEC2 悬空
  - VDD 去耦：3 个 100 nF（C2/C3/C4）+ 4.7 µF 储能（C5）
  - 2.4 GHz 天线：与开发板核心板一致的 **PCB 板载天线** 方案（无贴片天线器件）
    - 芯片侧匹配：ANT 引脚（`ANTP`）→ C10 0.8 pF（并联到地）→ L3 3.9 nH（串联）
    - 天线侧匹配：`ANT` 节点经 C11 1.2 pF 并联到地后接 PCB 板载天线铜箔；原理图中用 `PCB ANTENNA` 折线图形标示天馈位置
  - SWD 调试接口 J_SWD（1x5 2.54 mm）：`3V3 / SWIO / SWCLK / GND / NRST`，R1 100 kΩ 上拉 NRST
  - 调试串口 J_UART（1x3 2.54 mm）：`UTX / URX / GND`，对应原固件 P0.06/P0.08
- **U2 W25Q128JVSIQ**（16 MB / 128 Mbit SPI Flash，SOIC-8，LCSC `C97521`）
  - SPI0：SCK=`P0.03`、MOSI=`P0.02`、MISO=`P0.28`、CS=`P0.29`
  - WP#/HOLD# 直接接 3V3（标准 SPI 模式），R2 10 kΩ 上拉 CS，C12 100 nF 去耦
  - 原固件的 SD_CS（P0.12）不再使用，悬空
- **两个按键**（TS-1187A-B-E-B 5.1×5.1 mm 贴片轻触开关）
  - SW1 右键：`P0.13`（低有效，内部上拉，并联 C15 100 nF 去抖）
  - SW2 左键：`P0.14`（低有效，内部上拉，并联 C16 100 nF 去抖）
- **EPD 1.54 寸 24-pin 裸屏接口 + 升压电路（独立图页 `EPD`，按规格书 ZJYE154S08W0G11 第 28 页实现）**
  - 主板不再使用带转接板的 8-pin 墨水屏模块，改为 24-pin 0.5 mm FPC 连接器 `J_EPD`（`AFC01-S24FCA-00`，LCSC `C262669`）
  - 升压电路：`L4 47µH` 升压电感、`Q1 SI1304BDL` N-MOS 开关管（由面板 `GDR` 驱动）、`D1/D2/D3 MBR0530` 肖特基二极管、`C30 4.7µF/25V` 飞跨电容、`C32 1µF/25V` 输入去耦
  - 电流检测/栅极下拉：`R12 1MΩ`（GDR→GND）、`R13 2.2Ω`（RESE→GND）；`R11 4.7kΩ` 将 `BS1` 下拉到 GND，固定为 4-wire SPI（规格书中的 4.7K/4.7K 分压改为单下拉，避免 BS1 处于中间电平）
  - 面板去耦（均为 1µF/25V）：`C29`(VSH2)、`C31`(VDDIO/VCI)、`C33`(VDD)、`C34`(VSH1)、`C35`(PREVGH/VGH)、`C36`(VSL)、`C37`(PREVGL/VGL)、`C38`(VCOM)
  - 24-pin 信号：2 GDR / 3 RESE / 5 VSH2 / 6 TSCL(GND) / 7 TSDA(GND) / 8 BS1 / 9 BUSY(P0.22) / 10 RES#(P0.23) / 11 DC(P0.24) / 12 CS#(P0.25) / 13 SCL(P0.26) / 14 SDA(P0.27) / 15 VDDIO(3V3) / 16 VCI(3V3) / 17 VSS(GND) / 18 VDD / 20 VSH1 / 21 VGH(PREVGH) / 22 VSL / 23 VGL(PREVGL) / 24 VCOM；1/4/19 悬空

### 新增（电源与电池管理）

- **USB Type-C 供电输入**：J_USB `TYPE-C 2P 90 4J 108`（首韩 SHOU HAN，2P 弯插纯供电母座，LCSC `C30167321`）
  - 仅保留电源引脚：Pin1 `VCC` 接 `VBUS`，Pin2 `GND` 接 `GND`，Pin3~6 `EH` 外壳脚全部接 `GND`
  - 无 D+/D-/SBU/CC 引脚，因此已删除原 16P 接口、CC1/CC2 网络及 R3/R4 5.1 kΩ 下拉电阻
  - 注意：该 2P 母座不含 CC 引脚，需使用 USB-A 转 Type-C 供电线或直接输出 5 V 的供电端；C-to-C PD 充电器不会自动输出 5 V
  - VBUS 去耦：C17 10 µF + C18 100 nF + C20 100 nF
- **锂电池充电管理 U3 TP4054-42-SOT25R**（SOT-23-5，4.2 V 单节锂电，最大 450 mA，LCSC `C32574`）
  - 低功耗特性：无输入时电池端睡眠电流低于 3 µA（BAT 待机典型 -2.5 µA / 最大 -6 µA），充电终止待机供电电流约 45 µA（典型）；内部集成防倒充与电流检测，无需外部 MOSFET/检流电阻
  - Pin4 `VCC` 接 VBUS，Pin3 `BAT` 接电池正极 `BATP`，Pin2 `GND` 接系统地 GND
  - Pin5 `PROG` 通过 R5 **10 kΩ** 接地，充电电流约 **100 mA**（`IBAT = (VPROG / RPROG) × 1000`，恒流模式 VPROG≈1 V；`RPROG = 1000 / IBAT`）
  - Pin1 `CHRG` 悬空（未使用充电状态 LED，降低外围功耗）
  - 输入/输出去耦：C17 10 µF + C18 100 nF + C20 100 nF（VBUS）、C19 4.7 µF（靠近 BAT）
- **锂电池保护 U5 DW01A + U6 FS8205A**
  - 电池接口 J_BAT `B2B-PH-K-S`（JST PH 2.0 2P 直插）
  - 电池负极接 `BATN`（接 DW01A GND 与 FS8205A S1），系统地 GND 接 FS8205A S2；充电器、LDO 与负载均以 GND 为参考
  - DW01A：VCC 经 R7 470 Ω 接 `BATP`，C21 100 nF 到 `BATN`；CS 经 R8 1 kΩ 检测 GND 电流；OD/OC 驱动 FS8205A 的 G1/G2
  - 保护功能：过充 4.3 V、过放 2.4 V、过流/短路保护；静态功耗约 4 µA
  - FS8205A 的两个 D1/D2 焊盘连接为 `FSD`（仅两者互连）
- **3.3 V 稳压 U4 XC6206P332MR**（SOT-23-3，3.3 V/300 mA，LCSC `C2897477`）
  - 输入接 `BATP`，输出 `3V3` 给 nRF52832、SPI Flash、EPD、按键上拉/传感器
  - C23 4.7 µF 输入滤波；C24 4.7 µF + C25 100 nF 输出滤波
  - 待机电流典型值低（手册约 1 µA 级，LCSC 属性标注最大 8 µA）
- **电池电压测量电路**
  - `BATP` → R9 1 MΩ → `VADC` → R10 1 MΩ → GND，C26 100 nF 滤波
  - 分压比 1/2：4.2 V 电池满电时 ADC 节点 2.1 V，接入 nRF52832 **P0.04/AIN2**
  - 分压支路静态电流约 2.1 µA；软件采样时建议使用较长 SAADC 采样时间或在采样前短暂使能，以适配高源阻抗

## 3. nRF52832 引脚分配（与现有固件对应）

| 功能 | nRF52832 引脚 | 说明 |
|---|---|---|
| SPI Flash SCK / MOSI / MISO / CS | P0.03 / P0.02 / P0.28 / P0.29 | 对应 `wc_flash.c` |
| EPD SCL / SDA / RES / DC / CS / BUSY | P0.26 / P0.27 / P0.23 / P0.24 / P0.25 / P0.22 | 对应 `epd_mono.c`；接 24-pin 裸屏 J_EPD pin13/14/10/11/12/9 |
| 右键 SW1 / 左键 SW2 | P0.13 / P0.14 | 低有效，内部上拉 |
| 电池电压 ADC | P0.04 / AIN2 | `VADC`，1/2 分压 |
| 调试串口 TX / RX | P0.06 / P0.08 | 1 Mbaud 日志 |
| SWD | SWDIO / SWDCLK | 网络名 `SWIO` / `SWCLK`，引出到 J_SWD |
| 复位 | P0.21/RESET | NRST，10 kΩ~100 kΩ 上拉 |
| 晶振 | XC1 / XC2 | 32 MHz 晶振 X1 |
| 低速晶振 | P0.00 / P0.01（XL1/XL2） | 外部 32.768 kHz 晶振 X2 + C27/C28 12 pF（预留电路，默认不贴装，固件用内部 LFRC） |
| 天线 | ANT | C10 0.8pF + L3 3.9nH + C11 1.2pF 匹配后接 PCB 板载天线（`ANT` 网络） |
| 原 SD_CS | P0.12 | 新设计不再使用，悬空 |
| DEC1 / DEC2 / DEC3 / DEC4 / DCC | 专用电源引脚 | DEC1=100 nF，DEC2=NC，DEC3=100 pF，DEC4=1 µF，DCC→L1→L2→DEC4 |

## 4. 电源树

```text
USB-C VBUS (5V) ──► TP4054-42-SOT25R (RPROG=10k, 100mA 充电) ──► BATP
                                                                   │
J_BAT (单节 3.7V/4.2V 锂电) ──► 电池保护 DW01A + FS8205A ──────────┤
                                                                   ├──► XC6206P332MR (3.3V/300mA) ──► 3V3
                                                                   │        ├─ nRF52832
                                                                   │        ├─ W25Q128 Flash
                                                                   │        └─ EPD 裸屏（24-pin + 升压电路）
                                                                   └──► R9/R10 1M/1M 分压 ──► VADC (P0.04/AIN2)
```

## 5. 原理图检查结果

- 工程现包含 2 个原理图图页：`P1`（主电路，50 个元件）和 `EPD`（24-pin 裸屏接口 + 升压电路，19 个元件），共 **69 个元件**（全部器件设置唯一位号并加入 BOM）
- 网络数：52，导线段 221（P1 161 + EPD 60）；所有网络均至少有 2 个连接点
- USB 网络核对：`VBUS` 接 J_USB Pin1/C17/C18/C20/U3 Pin4；J_USB Pin2~6 接 GND；CC1/CC2 网络及 R3/R4 已移除
- 封装统一：**所有电阻、电容、电感均采用 0603（英制）封装**（BOM 中全部阻容感均已核对为 0603）
- SPI Flash 已更新为 `W25Q128JVSIQ`（16 MB），引脚与 W25Q16 SOIC-8 兼容
- EPD 升压与 24-pin 网络核对：`SW`（L4-2、Q1-3、D3-1、C30-1）；`EPX`（D1-1、D2-2、C30-2）；`GDR`（Q1-1、R12-1、J_EPD-2）；`RESE`（Q1-2、R13-1、J_EPD-3）；`PREVGH`（D3-2、C35-1、J_EPD-21）；`PREVGL`（D2-1、C37-1、J_EPD-23）；面板信号经同名网络 `EBUSY/ERST/EDC/ECS/ESCL/ESDA` 跨页连接到 U1
- 关键网络已逐网核对：电源、GND、电池保护、充电、SPI Flash、EPD、按键、SWD、串口、电池 ADC、RF
- 充电网络核对：`VBUS→U3 Pin4(VCC)`、`U3 Pin3(BAT)→BATP`、`U3 Pin2(GND)→GND`、`U3 Pin5(PROG)→R5 10kΩ→GND`；Pin1 CHRG 悬空
- 未使用引脚已标记 No Connect：U1 其余未用 GPIO/NC、U3 CHRG、U5 NC、USB D+/D-/SBU 等
- 低速晶振网络核对：`XL1`：U1 pin2(P0.00/XL1)、X2 pin1、C27；`XL2`：U1 pin3(P0.01/XL2)、X2 pin2、C28；C27/C28 另一端接 GND
- 原理图按功能分为 10 个模块分区，每个模块均用蓝色矩形边框分隔，并各自只有一个唯一标题：USB-C 5V 输入、TP4054 充电、电池保护、nRF52832 核心、RF 匹配与天线、SPI Flash、3.3V LDO 与电池 ADC、EPD 接口、用户按键、SWD/UART 调试
- 已清理重复创建的标题文本（P1：10 个模块标题 + `PCB ANTENNA` + EPD 翻页说明，共 12 个文本；EPD 页：1 个模块标题；无重叠）并调整器件位置，确保内容均位于各自矩形边框内
- 原理图网络名采用短名称（`BATP/BATN/VADC/PROG/SWIO/SWCLK/FSD/FMOSI/...`），并加长引出线、拉开网络名与管脚号/元件位号的间距
- RF 网络核对：`U1 pin30(ANT)→ANTP`，`C10(0.8pF)` 并联到地，`L3(3.9nH)` 串联至 `ANT`，`C11(1.2pF)` 在 `ANT` 节点并联到地；天线为 PCB 铜箔走线
- 原理图 DRC：**0 error**；仅有 188 条 `NETOBJECTONGRID` 网格对齐 warning（不影响网表正确性）
- 已导出 BOM CSV 与 Protel 2 网表用于核对

## 6. 关键器件 BOM 摘要

| 位号 | 型号 | 数量 | LCSC 编号 | 用途 |
|---|---|---|---|---|
| U1 | NRF52832-QFAA-R | 1 | C77540 | 主控 BLE SoC |
| U2 | W25Q128JVSIQ | 1 | C97521 | 16 MB SPI Flash（SOIC-8） |
| U3 | TP4054-42-SOT25R | 1 | C32574 | 4.2 V 锂电池线性充电管理（SOT-23-5，RPROG=10 kΩ 设定 100 mA） |
| U4 | XC6206P332MR | 1 | C2897477 | 3.3 V/300 mA LDO |
| U5 | DW01A | 1 | C2927799 | 锂电池保护控制 |
| U6 | FS8205A | 1 | C2830320 | 双 N-MOSFET 保护开关 |
| X1 | X322532MOB4SI | 1 | C9009 | 32 MHz 晶振（CL=12 pF） |
| SW1/SW2 | TS-1187A-B-E-B | 2 | C2885180 | 左/右键轻触开关 |
| J_USB | TYPE-C 2P 90 4J 108 | 1 | C30167321 | USB Type-C 2P 弯插纯供电母座（SHOU HAN） |
| J_BAT | B2B-PH-K-S | 1 | C20504437 | JST PH 2.0 2P 电池座 |
| J_EPD | AFC01-S24FCA-00 | 1 | C262669 | EPD 裸屏 24-pin 0.5 mm FPC 连接器（下接翻盖） |
| L4 | MWI0603LD470KST-HF | 1 | C48946377 | EPD 升压 47 µH 电感（0603，100 mA） |
| Q1 | SI1304BDL | 1 | C7419947 | EPD 升压 N-MOS 开关管（SOT-323，30 V/800 mA） |
| D1/D2/D3 | MBR0530 | 3 | C2983233 | EPD 升压/电荷泵肖特基二极管（30 V/500 mA） |
| R11 | 0603WAF4701T5E | 1 | C23162 | BS1 4.7 kΩ 0603 1% 下拉（4-wire SPI） |
| R12 | 0603WAF1004T5E | 1 | C22935 | GDR 1 MΩ 0603 1% 下拉 |
| R13 | RC0603FR-072R2L | 1 | C112307 | RESE 2.2 Ω 0603 1% 电流检测电阻 |
| C29/C31~C38 | CL10A105KA8NNNC | 9 | C5673 | EPD 面板各高压/逻辑节点 1 µF/25V 0603 X5R 去耦（含 C32 输入去耦） |
| C30 | CC0603KRX5R8BB475 | 1 | C326580 | EPD 升压飞跨电容 4.7 µF/25V（0603） |
| J_SWD | PZ254V-11-05P | 1 | C492404 | SWD 调试接口 |
| J_UART | PZ254V-11-03P | 1 | C2937625 | 调试串口 |
| L1 | MLZ1608N100LT000 | 1 | C194437 | 10 µH 0603 DC/DC 电感 |
| L2 | LQG18HN15NJ00D | 1 | C98006 | 15 nH 0603 DC/DC 滤波电感 |
| L3 | LQG18HN3N9S00D | 1 | C442646 | 3.9 nH 0603 RF 串联匹配电感 |
| C10 | CL10C0R8BB8NNNC | 1 | C21357 | 0.8 pF 0603 C0G 芯片侧并联匹配电容 |
| C11 | CL10C1R2CB8NNNC | 1 | C170134 | 1.2 pF 0603 C0G 天线侧并联匹配电容 |
| X2 | FC-135 32.7680KA-A3 | 1 | C2650472 | 32.768 kHz 低速晶振（3215，CL=12.5 pF，预留可不上件） |
| C27/C28 | CL10C120JB8NNNC | 2 | C38523 | 12 pF 0603 C0G 低速晶振负载电容（预留可不上件） |
| R2/R5 | 0603WAF1002T5E | 2 | C25804 | 10 kΩ 1% 0603（R5 为 TP4054 PROG 设定电阻） |
| R9/R10/R12 | 0603WAF1004T5E | 3 | C22935 | 1 MΩ 1% 0603（电池分压 / GDR 下拉） |

完整阻容值、封装与位号见 `WordCard-Hardware-V1_BOM.csv`。

## 7. 后续 PCB 布局布线注意事项（本次未执行）

1. **PCB 板载天线**：按开发板核心板 `核心52.pdf` 的 PCB 天线走线形式布置，天线铜箔放在板边并保留足够净空区（顶层/底层/内层避免铺铜和走线），匹配网络与馈线按 50 Ω 控制；实际打样后根据网络分析仪测试结果微调 C10/L3/C11 数值（可在 Ant 节点预留并联调试焊盘）。
2. **射频走线**：U1 ANT（pin30）→ C10/L3 → C11 → PCB 天线馈点走线尽量短且远离数字信号，按 50 Ω 共面波导设计；C10、C11 地回流就近接 U1 的 VSS（pin31）及主地过孔。
3. **去耦与晶振**：C1~C7、C8/C9、C10/L3/C11 应紧靠 U1 对应引脚；晶振 X1 与负载电容下方及周围避免噪声走线，必要时包地。若贴装 32.768 kHz 晶振 X2/C27/C28，需远离 `P0.02/P0.03` 的 SPI 走线并做包地，避免 W25Q128 SPI 操作干扰低频时钟（当前固件默认使用内部 LFRC，可不上件）。
4. **电池与充电电流路径**：BATP、BATN、GND、VBUS 走线需满足 100 mA 以上电流并加粗；DW01A+FS8205A 的电池负极回路（BATN→S1/D→S2→GND）需短而宽，CS 采样线从 S2 附近单独引出到 R8。
5. **电池保护接地**：注意 DW01A 的 GND 是 `BATN`，不是系统 GND；不要把两者直接短接，否则保护失效。
6. **电池 ADC**：R9/R10/C26 靠近 U1 P0.04 放置，分压节点走线短且远离 RF/DC-DC 开关节点。
7. **EPD 升压与 24-pin FPC**：`L4 47µH`、`Q1`、`D1~D3`、`C30` 构成升压/负压电荷泵，功率回路（`3V3→L4→SW→Q1→R13→GND`、`C30`、`D3→PREVGH`、`D2→PREVGL`）需短粗；`PREVGH/PREVGL` 为高压节点，注意间距/防短路；`C29~C38` 紧靠 J_EPD 对应引脚；FPC 连接器 `J_EPD` 为下接翻盖式，PCB 封装需确认裸屏 FPC 接触面方向与 0.5 mm 24-pin 线序。
8. **机械/接口**：USB-C 开口朝向板边并固定；SW1/SW2 放在板边便于按键操作；J_EPD（24-pin FPC）、J_BAT、J_SWD/J_UART 位置需结合外壳确认。

## 8. 说明

- 当前没有生成 Gerber、坐标文件或 PCB 制造文件；`WordCard-Hardware-V1` 工程中的 PCB 仅保留早期原理图导入的器件草稿，尚未同步新增的 EPD 页元件，也未进行正式布局布线。
- 原理图导出为 2 页：`WordCard-Hardware-V1_Schematic.pdf`（P1 + EPD 合并 PDF）、`WordCard-Hardware-V1_Schematic.png`（P1）、`WordCard-Hardware-V1_Schematic_EPD.png`（EPD 页）。
- 电池请使用单节 3.7 V 标称、4.2 V 充电截止的锂离子/锂聚合物电池；虽然板载 DW01A+FS8205A 保护电路，仍建议使用带保护板的成品电池并确认极性。
