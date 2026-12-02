# 高温表面安全

鉴定配方承片台为 150 deg C，可最高设为 200 deg C。撤销加热需求后内部表面仍可高温。

## 必要控制措施

1. 读取 Actual Temperature（实际温度），禁用 Heat Enable（加热使能）。继续冷却和抽气，直到正常冷却序列完成。

2. 用接触温度计测可接触腔体和靶背板。显示与实测维修温度均须 <= 40 deg C。

3. TC-001 故障时将温度视为未知。等待受控冷却，规划准入前独立接触测量。

4. OTS-001 在 >= 220 deg C 跳闸时，保持 Fault（故障）。温度 < 180 deg C 前不得复位；维修准入仍要求 <= 40 deg C。

## 停止作业条件

180 deg C 复位阈值不是安全触摸限值。手套补充 <= 40 deg C 准入标准，不能授权热态维修。

## 相关信息

- [维修准备与准入](service-preparation-and-access.md)
- [恢复运行](return-to-service.md)
- [设备配置](../reference/equipment-configuration.md)
