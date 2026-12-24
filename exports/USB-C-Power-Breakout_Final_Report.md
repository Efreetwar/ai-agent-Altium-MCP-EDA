# USB-C-Power-Breakout 最终工程与制造导出报告

日期：2026-12-23

## 1. 路径与结果摘要

- 工程目录：`D:\Altium\USB-C-Power-Breakout`
- 工程文件：`D:\Altium\USB-C-Power-Breakout\USB-C-Power-Breakout.PrjPcb`
- 导出目录：`D:\Altium\USB-C-Power-Breakout\exports`
- PCB：30 x 25 mm，两层，1 oz 铜厚用于本次 JLCPCB 导出检查；目标板厚 1.6 mm。
- 器件总数：11；原理图子项 11；网数 6；PCB 统计：97 tracks、11 vias、42 pads、2 polygon pours、0 unrouted connections。
- ERC：Altium ERC 0 violations；10 个刻意悬空的 USB-C 数据/SBU/外壳引脚带 No-ERC 标记。
- DRC：Altium PCB DRC 0 violations，0 unrouted nets，under approved project rules。
- BOM：工程 BOM 8 行，表示 11 个器件；原始 `*_BOM_JLCPCB.csv` 也是 8 行，但通用件没有 LCSC 编码，不可直接作为完整 PCBA 下单 BOM。
- 本次导出未修改布局、布线或已批准规则；未执行 `pcb_render_3d`、STEP 或其他 3D 渲染。

## 2. ERC/DRC 规则说明

- 铜间距：6 mil；线宽范围：8-20 mil，电源 V5/V3V3 主要用 18-20 mil；过孔范围：直径 24-50 mil、钻孔 12-28 mil。
- JLCPCB standard / 2 layer / 1 oz 的 eda-agent `fab_check` 对 Gerber/NC Drill 输出检查通过：最小走线 8 mil、孔径 12 mil、最小环宽 6 mil、间距 6 mil、最小孔间距 34.82 mil。
- 为适配 USB-C 细间距及自动生成的封装丝印，DRC 中停用了 `MinimumSolderMaskSliver`、`SilkToSilkClearance`、`SilkToSolderMaskClearance`，并停用了从原理图同步遗留、已不适用于最终布局的旧 Room `USB-C-Power-Breakout`。
- 上述停用项属于阻焊桥/丝印外观/旧房间，不是开路、短路、网络连接、铜间距或孔约束。投板前仍建议板厂确认细间距 USB-C 焊盘的阻焊桥工艺能力。

## 3. 11 个器件的选型依据与资料

| 位号 | 器件/数值 | 封装 | 选型依据 | 手册/资料 |
|---|---|---|---|---|
| J1 | TYPE-C-31-M-12，Korean Hroparts Elec，LCSC C165948 | USB-C_SMD-TYPE-C-31-M-12 | 常见可采购 16P USB-C 母座；本板仅受电，VBUS 供 V5，CC1/CC2 各经 5.1k 下拉到 GND，数据/SBU 不使用 | [LCSC 产品页](https://lcsc.com/product-detail/USB-Type-C_Korean-Hroparts-Elec-TYPE-C-31-M-12_C165948.html)；[原厂资料 PDF 镜像](https://datasheet.lcsc.com/datasheet/pdf/9e56b777c022540fcce7c7f67825f55e.pdf?productCode=C165948)；本地 `datasheets\TYPE-C-31-M-12_C165948.pdf` |
| U1 | AMS1117-3.3，Advanced Monolithic Systems | SOT-223-3_AMS1117 | 原厂固定 3.3V、1A LDO；资料第 1 页 SOT-223：1=Ground/Adjust、2=VOUT、3=VIN，TAB 为 OUTPUT；封装中 TAB 作为第二个编号 2 的焊盘，与引脚 2 同属 VOUT | [原厂 PDF](http://www.advanced-monolithic.com/pdf/ds1117.pdf)；本地 `datasheets\AMS1117-3.3_ds1117.pdf` |
| R1 | 5.1k，1% 设计意图 | R_0603 | USB-C CC1 下拉，向供电端声明 5V 受电能力；通用 0603 电阻，未绑定厂商 MPN | 通用件，无指定厂商手册；采购时按 1%、额定功率/耐压选型 |
| R2 | 5.1k，1% 设计意图 | R_0603 | USB-C CC2 下拉，保证正反插均可触发 5V 供电；通用 0603 电阻，未绑定厂商 MPN | 通用件，无指定厂商手册；采购时按 1%、额定功率/耐压选型 |
| R3 | 1k，1% 设计意图 | R_0603 | 3.3V 电源 LED 限流；按约 1.7V LED 压降估算约 1.3 mA、约 1.7 mW；通用 0603 电阻，未绑定厂商 MPN | 通用件，无指定厂商手册；实际电流取决于所选 LED 的 Vf |
| C1 | 10uF | C_0805 | VIN 输入 bulk 电容，靠近 U1 输入脚；通用 0805 陶瓷电容，未绑定厂商 MPN | 通用件，无指定厂商手册；需人工确认耐压、介质类别、直流偏压降额 |
| C2 | 100nF | C_0603 | VIN 高频去耦，和 C1 一起靠近 U1 VIN；通用 0603 陶瓷电容，未绑定厂商 MPN | 通用件，无指定厂商手册；需人工确认耐压与介质 |
| C3 | 10uF | C_0805 | VOUT bulk 电容，靠近 U1 VOUT；按用户约束采用 10uF 陶瓷电容，而不是原厂全条件推荐的 22uF 固体钽电容 | 通用件，无指定厂商手册；详见第 4 节稳定性说明 |
| C4 | 100nF | C_0603 | VOUT 高频去耦，和 C3 一起靠近 U1 VOUT；通用 0603 陶瓷电容，未绑定厂商 MPN | 通用件，无指定厂商手册；需人工确认耐压与介质 |
| D1 | Red，0603 电源 LED | LED_0603 | 3.3V 输出指示；原理图定义 pin 1 为阳极、pin 2 为阴极，经 R3 到 GND | 通用件，无指定厂商手册；需人工确认 Vf、亮度和极性标识 |
| J2 | 1x4，2.54 mm 排针 | HDR_1x4_2.54mm | 电源输出：pin 1=V5、pin 2=V3V3、pin 3=GND、pin 4=GND；直插通孔件 | 通用件，无指定厂商手册；需人工确认额定电流、镀层和是否 90 度/直针 |

## 4. 两项已知存疑内容

### 4.1 AMS1117 输出电容

按用户明确约束，本板输出采用 10uF + 100nF，而不是 AMS1117 原厂 datasheet Application Hints/Stability 第 4 页给出的“22 uF solid tantalum on the output will ensure stability for all operating conditions”。因此本板输出电容方案不等同于原厂全条件推荐值，不能用本板直接保证所有负载、温度、陶瓷电容直流偏压和 ESR 条件下的环路稳定性。`datasheet` 也说明特定条件下较小电容可能可用，但需要按实际负载和电容进行验证。该事项由用户确认接受。

### 4.2 USB-C 封装转换提示

官方 EasyEDA/LCSC 导入器把 `TYPE-C-31-M-12` 的 4 个多边形焊盘 `A1B12`、`A4B9`、`B1A12`、`B4A9` 转换为包围矩形，并把 4 个屏蔽脚的长槽孔用近似槽几何表示；另有 17 个本体/引脚轮廓 region 没有绘制到 Altium。该提示来自导入器转换过程，本设计保留导入结果并通过网络/引脚焊盘一致性检查和 DRC。影响范围主要是焊接、装配、阻焊开窗和机械配合，不影响电气网络连接；正式量产或贴片前建议用实物 USB-C 座核对焊盘尺寸、槽孔和装配间隙。该事项由用户确认接受。

## 5. 导出文件清单与用途

### 5.1 核心交付文件

| 文件/目录 | 用途 |
|---|---|
| `exports\USB-C-Power-Breakout_Fabrication.zip` | 投板压缩包，内含 `Gerber\` 与 `NC Drill\` |
| `exports\Gerber\` | Altium 生成的 Gerber 图层与辅助报告，共 18 个文件 |
| `exports\NC Drill\` | Altium 生成的 NC drill/槽孔文件与报告，共 4 个文件 |
| `exports\USB-C-Power-Breakout_BOM.csv` | 工程/采购用 BOM，8 行覆盖 11 个器件，含选型依据、厂商/料号及手册链接；通用件留待人工选型 |
| `exports\USB-C-Power-Breakout_CPL_JLCPCB.csv` | 从 Altium PCB 实际坐标生成的 pick-and-place/CPL，11 个器件，单位 mm，含 Top 层与旋转角 |
| `exports\USB-C-Power-Breakout_Schematic.pdf` | 单页原理图 PDF，用于审阅与归档 |
| `exports\USB-C-Power-Breakout_Final_Report.md` | 本最终报告 |
| `exports\USB-C-Power-Breakout_Session_Report.md` | eda-agent 设计会话日志自动报告 |

### 5.2 Gerber 文件明细

| 文件后缀 | Altium 导出器定义 | 用途 |
|---|---|---|
| `.GTL` | Top Layer | 顶层铜：贴片焊盘、顶层走线、顶层 GND 覆铜 |
| `.GBL` | Bottom Layer | 底层铜：底层 V5 干线、底层 GND 覆铜 |
| `.GTS` / `.GBS` | Top/Bottom Solder | 顶层/底层阻焊开窗 |
| `.GTO` / `.GBO` | Top/Bottom Overlay | 顶层/底层丝印 |
| `.GTP` / `.GBP` | Top/Bottom Paste | 顶层/底层钢网锡膏层 |
| `.GKO` | Keep-Out Layer | 板框/禁布区几何 |
| `.GM1` / `.GM16` | Mechanical 1 / Mechanical 16 | 封装机械辅助轮廓/机械标识层，供板厂参考 |
| `.GPT` / `.GPB` | Top/Bottom Pad Master | Altium 输出的顶/底焊盘主层辅助文件 |
| `-macro.APR_LIB`, `.apr` | Aperture 宏库/光圈表 | Gerber 光圈定义与输出辅助 |
| `.EXTREP`, `.REP`, `.RUL` | Gerber 扩展名报告、生成日志、规则/输出信息 | 生产档案与板厂/工程核对 |

### 5.3 钻孔及辅助导出

| 文件 | 用途 |
|---|---|
| `NC Drill\USB-C-Power-Breakout-RoundHoles.TXT` | NC 钻孔：圆形金属化/非金属化孔，包括过孔、排针孔和 USB-C 辅助孔 |
| `NC Drill\USB-C-Power-Breakout-SlotHoles.TXT` | NC 槽孔：USB-C 屏蔽脚近似槽孔 |
| `NC Drill\USB-C-Power-Breakout.DRR` | Altium 钻孔报告 |
| `NC Drill\USB-C-Power-Breakout.LDP` | 钻孔层对信息 |
| `USB-C-Power-Breakout_BOM_JLCPCB.csv` | Altium/eda-agent 生成的原始 JLCPCB BOM：8 行，LCSC 字段为空，只能作格式参考，不能直接下 PCBA 单 |
| `ASCII\USB-C-Power-Breakout.PcbDoc` | OutJob 模板附带的 PCB ASCII 导出，用于工程归档/差分，不是投板必需 |
| `IPC-2581 Files\USB-C-Power-Breakout.cvg` | OutJob 模板附带的 IPC-2581 数字制造数据，供支持 IPC-2581 的工厂/工具使用；投板核心仍以 Gerber+Drill 为准 |
| `Status Report.Txt` | OutJob 生成状态日志 |

## 6. 建议人工复核

1. 先确认第 4.1 节输出电容方案：10uF 陶瓷 + 100nF 为按用户约束，不是原厂全条件稳定方案；建议在实际采购的电容型号和预期负载下复测纹波/稳定性，或需要更保守方案时改回原厂推荐的 22uF 固体钽电容。
2. 使用实物 USB-C 16P 母座核对第 4.2 节焊盘矩形化、槽孔近似、外壳引脚孔位和装配方向，这是本板最优先的封装装配复核项。
3. 通用阻容、LED、排针没有绑定厂商/LCSC 料号。下单前人工确定 R1/R2/R3 的 1% 精度与额定功率，C1-C4 的耐压/介质/X7R 等要求，D1 的 Vf/亮度/极性，J2 的镀层/电流/直针或弯针；随后补充 BOM 的 Manufacturer/MPN/Supplier Part。
4. `USB-C-Power-Breakout_CPL_JLCPCB.csv` 包含 11 个器件且全部列为 Top。J2 是 1x4 2.54 mm 通孔排针；若走贴片装配，应人工决定排针是否手工焊接/波峰焊或从自动贴片 CPL 中剔除。首次贴片还应核对 J1 旋转 270 度及 D1 极性方向。
5. 原始 `USB-C-Power-Breakout_BOM_JLCPCB.csv` 的 LCSC Part # 全为空；不要未经补全直接上传做自动化 PCBA 报价。应使用工程 BOM 选定供应商料号后生成最终装配 BOM。
6. 本次投板检查按两层、1 oz 完成；请在下单时确认 1.6 mm 名义板厚、阻焊颜色、表面处理及最小阻焊桥工艺。eda-agent 的层叠管理器只读命令在当前 Altium 22 环境报 Pascal 标识符错误，未能独立回读叠层管理器；这不影响已成功生成的 Gerber/钻孔文件，但板厚需以工程设置/板厂订单确认。
7. J1 的 4 个外壳/机械脚在原理图中刻意悬空并加 No-ERC；若后续应用对 EMC、屏蔽或机械接地有要求，请评审是否将外壳脚接地。
8. DRC 0/0 是在本报告第 2 节所述已批准规则下成立；停用的丝印/阻焊细桥检查不属于电气连通性检查，首板仍建议人工检查丝印方向、极性标识和细间距阻焊桥。
