# AI Agent + Altium Designer MCP 自动画板测试记录

本仓库保存 Codex 通过 `eda-agent` MCP 服务器驱动本地 Altium Designer 22，从零创建并完成的一块 USB-C 5V 输入、5V/3.3V 输出电源转接板的原始产出。该内容用于记录 AI 自动画板测试过程和结果，**未经硬件工程师人工审核，不应直接作为量产设计交付**。

## 结果摘要

| 项目 | 结果 |
| --- | --- |
| 工程名称 | USB-C-Power-Breakout |
| 设计工具 | Altium Designer 22.0.2 + eda-agent 2026.12.15.3 |
| 板卡规格 | 30 × 25 mm，两层板，目标板厚 1.6 mm |
| 电路规模 | 11 个器件，6 个网络 |
| 主要器件 | USB-C 16P、AMS1117-3.3、阻容/LED、1×4 排针 |
| 原理图 ERC | Altium ERC 0 violations |
| PCB DRC | 0 violations、0 unrouted nets（在已批准项目规则下） |
| BOM | 8 行，覆盖 11 个器件 |
| 制造文件 | Gerber、NC Drill、工程 BOM、原始 JLCPCB BOM、CPL、原理图 PDF、Fabrication.zip |

## 工程与导出

- 工程文件：`USB-C-Power-Breakout.PrjPcb`
- 原理图：`USB-C-Power-Breakout.SchDoc`
- PCB：`USB-C-Power-Breakout.PcbDoc`
- 工程内自包含库：`libs\USB-C-Power-Breakout.SchLib`、`libs\USB-C-Power-Breakout.PcbLib`
- 原厂资料：`datasheets\`
- 制造导出：`exports\`
- 完整最终报告：[exports/USB-C-Power-Breakout_Final_Report.md](exports/USB-C-Power-Breakout_Final_Report.md)
- 设计会话自动报告：[exports/USB-C-Power-Breakout_Session_Report.md](exports/USB-C-Power-Breakout_Session_Report.md)
- 投板压缩包：[exports/USB-C-Power-Breakout_Fabrication.zip](exports/USB-C-Power-Breakout_Fabrication.zip)

## 已知限制与人工复核项

1. AMS1117 输出电容为 10uF + 100nF，是按测试需求约束采用，不等同于原厂手册对全条件稳定性的 22uF 固体钽电容推荐值。
2. USB-C `TYPE-C-31-M-12` 封装来自官方 EasyEDA/LCSC 导入转换：4 个多边形焊盘被矩形化，4 个长槽孔使用近似槽几何。影响焊接、阻焊和机械配合，需首板实物核对。
3. 阻容、LED、排针为通用件，未绑定完整厂商/LCSC 料号；`exports\*_BOM_JLCPCB.csv` 的 LCSC 栏为空，不可直接用于完整 PCBA 下单。
4. 为适配 USB-C 细间距及自动丝印，DRC 停用了最小阻焊桥、丝印到焊盘、丝印间距检查和旧 Room；停用项不是铜间距/短路/开路错误，但板厂仍需确认细间距阻焊桥能力。
5. CPL 包含通孔排针 J2；若走自动贴片，应人工决定是否剔除并改为手工/波峰焊。
6. 该记录保留工程源文件、自包含库、报告与制造导出；测试过程中的临时恢复副本和界面诊断截图未纳入。

## 目录说明

- `USB-C-Power-Breakout.*`：Altium 工程、原理图、PCB、OutJob、检查规则与设计计划。
- `libs\`：本工程自包含符号库和 PCB 封装库，不改动现有 Altium 库。
- `datasheets\`：设计时使用的 USB-C 与 AMS1117 原厂/供应商资料。
- `exports\Gerber\`、`exports\NC Drill\`：Gerber 与钻孔原始输出。
- `exports\USB-C-Power-Breakout_Fabrication.zip`：Gerber + NC Drill 投板压缩包。
- `exports\USB-C-Power-Breakout_BOM.csv`：工程 BOM。
- `exports\USB-C-Power-Breakout_CPL_JLCPCB.csv`：Altium 实际坐标生成的 CPL。
- `exports\USB-C-Power-Breakout_Schematic.pdf`：原理图 PDF。
- `exports\` 中其余 OutJob 辅助文件与报告一并保留，作为完整测试记录。
