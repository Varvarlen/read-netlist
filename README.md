# read-netlist — Claude Code Skill

读取和分析硬件原理图网表文件 (`.enet` JSON 格式) 的 Claude Code skill。

## 功能

- 解析 EDA 工具导出的 JSON 格式网表文件
- 按功能域分类元件（功率级/信号链/电源树/MCU/通信/位置传感）
- 10 种子电路自动检测（分压器、电流检测、运放、电源树、栅极驱动、RC 滤波、钳位、Hall/CAN/全桥）
- 6 步标准化分析流程，输出 Trust Summary
- DS/VM/HW 三级发现项分类体系（借鉴 kicad-happy）
- 三级置信度标注：deterministic / heuristic / datasheet-backed

## 安装

```bash
cd your-project
mkdir -p .claude/skills
git clone https://github.com/Varvarlen/read-netlist.git .claude/skills/read-netlist
```

## 使用

Skill 会被 Claude Code 自动加载。触发词示例：

- "读取网表，分析电流采样范围"
- "列出所有需要数据手册的 IC"
- "对比 R84 的 Value 字段和 MPN 解码值"
- "追溯 PWM 信号路径"
- "生成硬件参数摘要"

## 核心规则

1. **Value 字段优先** — 电阻/电容值以设计师手动填入的 Value 字段为准
2. **IC 参数以数据手册为准** — 网表标注值仅作参考
3. **置信度标注** — 每个参数必须标注来源和置信度
4. **无数据手册不声称验证** — 禁止使用 "verified"/"confirmed" 等词

## 依赖

- Python 3.x（JSON 解析）
- 无额外 Python 包依赖

## 许可

MIT
