# 维护要求

仅为虚构培训基线。所有周期按日历时间或已完成工艺循环数计算，以先到者为准。检查失败须立即处理；尚未到期不代表可运行故障部件。

| 任务 | 最长间隔 |
|---|---|
| [检查真空管路](../src/inspect-vacuum-lines.md) | 每月或 500 个循环 |
| [检查干式泵](../src/inspect-the-dry-pump.md) | 每月或 500 个循环 |
| [检查气体管路](../src/inspect-gas-lines.md) | 每月或 500 个循环 |
| [检查氩气调压器](../src/inspect-the-argon-regulator.md) | 每月或 500 个循环 |
| [检查腔门密封件](../src/inspect-the-chamber-door-seal.md) | 每月或 500 个循环 |
| [清洁腔体](../src/clean-the-chamber.md) | 每季度或 1500 个循环 |
| [检查腔体屏蔽件](../src/inspect-chamber-shields.md) | 每月或 500 个循环 |
| [检查靶材表面](../src/inspect-the-target-surface.md) | 每月或 500 个循环 |
| [检查加热器连接](../src/inspect-heater-connections.md) | 每季度或 1500 个循环 |
| [检查温度传感器](../src/inspect-temperature-sensors.md) | 每季度或 1500 个循环 |
| [检查冷却软管](../src/inspect-coolant-hoses.md) | 每月或 500 个循环 |
| [检查冷却过滤器](../src/inspect-the-coolant-filter.md) | 每月或 500 个循环 |
| [检查溅射电源电缆](../src/inspect-source-cables.md) | 每季度或 1500 个循环 |
| [检查保护接地](../src/inspect-protective-bonding.md) | 每季度或 1500 个循环 |
| [检查联锁与急停](../src/inspect-interlocks-and-emergency-stops.md) | 每月或 500 个循环 |
| [检查机柜通风](../src/inspect-cabinet-ventilation.md) | 每月或 500 个循环 |

## 事件触发作业

任何真空边界扰动后执行腔体检漏。打开工艺气体连接或更换 REG-001、MFC-001 后，先执行外部气体保压，再执行气流验证。打开冷却连接后执行冷却回路验证。更换 TC-001 后执行温度传感器比对。更换靶材、屏蔽件、电源电缆或 DC-001 后执行电源输出鉴定。更改 DLS-001 或任何安全回路连接后执行联锁功能测试。

压力计比对、气流验证及温度传感器比对还须每 12 个月执行。加热器稳定性测试及电源输出鉴定还须每季度或 1500 个循环执行。冷却回路验证每月或 500 个循环执行。联锁功能测试每月或 500 个循环执行。

## 记录

记录设备序列号、STD-A 配置、软件 1.4、循环计数、任务标题、日期、技术员、隔离措施、零件及批次标识、仪器序列号与校准到期日、前后读数、验收结果及下次到期日。失败工作保持未关闭，指定负责人并说明安全保持状态。关闭记录不能覆盖当前报警或逾期的必要验证。
