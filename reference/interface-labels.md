# 界面标签

仅为虚构培训基线。描述 HMI 操作时，准确使用下列英文字符串。

| 页面 | 控件或字段 | 含义 |
|---|---|---|
| Overview（概览） | State（状态）；Chamber Pressure（腔体压力）；Door Differential（腔门压差）；Turbo Speed（分子泵转速） | 状态及独立真空读数 |
| Vacuum（真空） | Pump Down（抽气）；Stop Pumping（停止抽气）；Vent（充气）；Vacuum Hold（真空保持） | 请求命令，不证明物理状态已经达到 |
| Thermal（温控） | Setpoint（设定值）；Actual Temperature（实际温度）；Heat Enable（加热使能）；Heat Stable（加热稳定） | 温度控制及就绪 |
| Utilities（公用工程） | Argon Supply（氩气供应）；Argon Flow（氩气流量）；Cooling Flow（冷却流量）；Cooling Inlet Temperature（冷却入口温度） | 实时公用工程读数 |
| Source（溅射电源） | Demand（需求）；Delivered Power（实际输出功率）；Arc Count（打弧计数）；Source Enable（电源使能） | 直流电源数据 |
| Alarms（报警） | Active Alarms（当前报警）；Event History（事件历史）；Acknowledge（确认）；Export（导出） | 锁存故障及带时间戳记录 |
| Service（维修） | Gas Flow Test（气流测试）；Interlock Test（联锁测试）；Output Monitor（输出监视）；End Test（结束测试） | 经授权的电源禁用维修功能 |
| Maintenance（维护） | Cycle Counter（循环计数）；Record Service（记录维修）；Due Tasks（到期任务） | 维护计划及审计记录 |
| Diagnostics（诊断） | Heartbeat（心跳）；Sensor Quality（传感器质量）；Software Version（软件版本） | 通信、有效性及基线 |

菜单路径写作 **Service > Gas Flow Test**（维修 > 气流测试）。请求改变的控件使用动词，测量字段描述为读数。不得声称单击 Vent 就证明达到大气压，或单击 Stop Pumping 就使分子泵静止。物理验收标准始终必须满足。
