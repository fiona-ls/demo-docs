# 报警登记表

仅为虚构培训基线。参数定义及恢复资格见[参数登记表](parameter-register.md)。以下报警均锁存并需确认；电源和加热器均不会自动重启。

| 代码 | 报警 | 参数 | 诊断主题 |
|---|---|---|---|
| ALM-VAC-001 | 腔体抽气超时 | VAC-01 | [腔体抽气缓慢](../src/slow-chamber-pump-down.md) |
| ALM-VAC-002 | 工艺压力偏差 | VAC-02 | [工艺压力不稳定](../src/unstable-process-pressure.md) |
| ALM-VAC-003 | 分子泵转速未就绪 | VAC-05 | [分子泵未就绪](../src/turbo-pump-not-ready.md) |
| ALM-GAS-001 | 氩气供气压力低 | GAS-01 | [氩气供气压力低](../src/low-argon-supply-pressure.md) |
| ALM-GAS-002 | 氩气流量偏差 | GAS-02 | [氩气流量不稳定](../src/unstable-argon-flow.md) |
| ALM-THM-001 | 加热温度偏差 | THM-01 | [加热器无法稳定](../src/heater-fails-to-stabilize.md) |
| ALM-THM-002 | 独立超温跳闸 | THM-02 | [意外超温跳闸](../src/unexpected-overtemperature-trip.md) |
| ALM-CLG-001 | 冷却流量低 | CLG-01 | [冷却流量低](../src/low-cooling-flow.md) |
| ALM-CLG-002 | 冷却入口温度高 | CLG-02 | [冷却入口温度高](../src/high-cooling-inlet-temperature.md) |
| ALM-PWR-001 | 直流电源输出不足 | PWR-01 | [直流溅射电源无输出](../src/no-dc-source-output.md) |
| ALM-PWR-002 | 打弧事件过多 | PWR-02 | [溅射电源频繁打弧](../src/frequent-source-arcing.md) |
| ALM-CTL-001 | 控制通信丢失 | CTL-01 | [HMI 通信丢失](../src/hmi-communication-loss.md) |

## 共同响应

本表所有报警都会切断溅射电源输出、关闭工艺气体并取消工艺执行。温控、冷却、通信及分子泵就绪故障还会切断加热器电力；其他情况则将加热需求转入受控待机，不能自动恢复配方。除非相关设备本身不可用，抽气和冷却请求保持有效。分子泵就绪丢失时，高真空阀关闭。任何报警均不会自动给腔体充气或解锁腔门。硬接线急停与腔门回路独立于 PLC 切断电源和加热器使能；本登记表不将其列作额外软件报警。

ALM-VAC-001 在 Pumping（抽气）期间评估；ALM-VAC-002 仅在 Process（工艺）期间评估；ALM-GAS-002 在 Process 及授权的 Gas Flow Test（气流测试）中评估；ALM-THM-001 在 Heat Stable（加热稳定）后启用。ALM-CLG-001 和 ALM-CLG-002 在请求冷却期间评估。ALM-PWR-001 和 ALM-PWR-002 要求存在电源输出需求。其余报警在相关子系统启用时适用。
