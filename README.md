# 室内机器人导航与运动控制

我关注机器人在观测变差时如何决定继续前进、减速或停车。这里可以从一次导航失败开始，沿着轨迹查看规划、定位和控制各自留下的记录。

[三维轨迹回放](https://1b-debug.github.io/#navigation)　·　[八个交互实验](https://1b-debug.github.io/lab/)　·　[六个项目演示](https://1b-debug.github.io/#navigation-film)

## [室内差速机器人自主导航](https://github.com/1b-debug/autonomous-robot-navigation)

[![办公室任务中，DWB 控制的机器人最后距目标约 17 厘米，仍未确认到达](office.svg)](https://1b-debug.github.io/#navigation)

在一次无故障注入的办公室仿真中，机器人最后离目标只剩 **17 厘米**。控制器多次报告无法继续推进，导航客户端最终返回 UNKNOWN，按协议计为失败。图中距离来自仿真真值，控制器使用定位估计。即使终点进入离线评测的 30 厘米容差，任务也需要导航成功、全程未记录接触并最终停稳才能通过。

[45 秒对照视频](https://github.com/1b-debug/autonomous-robot-navigation/releases/download/v1.0.0/demo.mp4) · [原始计时与偏差说明](https://github.com/1b-debug/autonomous-robot-navigation/tree/v1.0.0/media) · [三套建图系统](https://github.com/1b-debug/autonomous-robot-navigation/blob/v1.0.0/docs/mapping.md) · [导航实验报告](https://github.com/1b-debug/autonomous-robot-navigation/blob/v1.0.0/docs/report.md)

## [相机与激光雷达融合及三维跟踪](https://github.com/1b-debug/robust-multisensor-tracking)

当画面变暗、点云变稀时，根据观测质量和历史新息调整权重，能否保持车辆身份？在 KITTI Tracking 的 7 个留出序列上，内部三维 HOTA 平均提高 **0.157 点**，只有 3 个序列改善，未达到预设的 0.5 点。可以在回放中检查两种策略第一次给出不同结果的时刻。

[断流后的身份变化](https://1b-debug.github.io/?road=both20&scan=40#sequence) · [四视图回放](https://1b-debug.github.io/#demo) · [逐序列结果](https://1b-debug.github.io/#tracking) · [技术报告](https://github.com/1b-debug/robust-multisensor-tracking/blob/v1.1.0/paper/zh.pdf)

## 四项对照实验

| 项目 | 观察到什么 |
|---|---|
| [机器人状态估计](https://github.com/1b-debug/robotics-state-estimation) | 32 个仿真种子中，归一化回溯相对 EKF 平均降低位置 RMSE 18.09 毫米，单步耗时增加约 81%。三个可用实测留出序列均由 EKF 领先。[定位回放](https://1b-debug.github.io/localization/) · [研究稿](https://github.com/1b-debug/robotics-state-estimation/blob/v1.2.0/docs/study/study.pdf) · [首期噪声对照](https://github.com/1b-debug/robotics-state-estimation/blob/v1.1.0/docs/report.md) |
| [车辆与差速底盘跟踪](https://github.com/1b-debug/vehicle-path-tracking) | 在已知延迟、尺寸偏差和侧扰下，联合估计让两种底盘的横向误差分别降低 126.5 和 34.5 毫米。转向超限时，车辆误差反而增加。[调参和失败回放](https://1b-debug.github.io/control/) · [旧版排序变化](https://github.com/1b-debug/vehicle-path-tracking/blob/v1.2.0/docs/delay.md) |
| [室内与 COCO 目标检测](https://github.com/1b-debug/coco2017-scratch-detector) | 在 331 张室内留出图上，YOLOX-Tiny 比 Nano 高 8.32 个 AP 点。只微调末层后，两款模型在 0.25 阈值下均减少漏检、增加误报。[阈值与时延对照](https://1b-debug.github.io/indoor/) · [研究稿](https://github.com/1b-debug/coco2017-scratch-detector/blob/v1.2.0/docs/indoor/study.pdf) · [历史六类实验](https://github.com/1b-debug/coco2017-scratch-detector/tree/v1.1.0) |
| [MOT17 遮挡恢复](https://github.com/1b-debug/mot17-kalman-tracker) | 287 个低可见度缺口中，用最后一次观测框补做关联，原身份恢复从 65 次增至 69 次。 |

室内导航和车辆控制使用软件仿真。真实序列用于离线感知评估，数据来源和使用条件见各项目说明。
