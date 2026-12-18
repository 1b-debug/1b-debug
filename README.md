# 机器人工程本科｜做视觉感知、状态估计和运动控制

我关注一个问题，光线变暗或激光雷达点云变稀时，怎样判断一个观测还值不值得信任？我用真实序列检查跟踪误差，再用仿真观察这些误差如何影响控制。

## [相机与激光雷达融合及三维跟踪](https://github.com/1b-debug/robust-multisensor-tracking)

在 KITTI Tracking 的 7 个留出序列、11 种退化下，根据质量和历史新息调节噪声，车辆三维 HOTA 平均变化 **+0.157 点**，95% 分块区间 [−0.204, +0.436]。仅 3 段改善，未达到预设的 0.5 点。首次分歧中，两组接受了同一观测，自适应组的框却刚好跌破匹配门槛。

[断流后逐帧看 ID](https://1b-debug.github.io/?road=both20&scan=40#sequence) · [四视图交互演示](https://1b-debug.github.io/#demo) · [逐序列结果](https://1b-debug.github.io/#tracking) · [中文报告](https://github.com/1b-debug/robust-multisensor-tracking/blob/0c8884e1c6b0fd96733928de879ccd101a0a3322/paper/zh.pdf) · [English report](https://github.com/1b-debug/robust-multisensor-tracking/blob/0c8884e1c6b0fd96733928de879ccd101a0a3322/paper/en.pdf) · [复现命令](https://github.com/1b-debug/robust-multisensor-tracking/blob/0c8884e1c6b0fd96733928de879ccd101a0a3322/docs/reproduce.md)

[![各条件下自适应与固定融合的车辆三维 HOTA 差，横线为分块重采样区间](https://raw.githubusercontent.com/1b-debug/robust-multisensor-tracking/0c8884e1c6b0fd96733928de879ccd101a0a3322/paper/tracking.png)](https://1b-debug.github.io/#tracking)

## 四个专项实验

| 项目 | 可以复核的结果 |
|---|---|
| [机器人状态估计](https://github.com/1b-debug/robotics-state-estimation) | 用 Python 和 C++ 交叉验证滤波。自适应观测噪声的配对 RMSE 差值区间跨零。 |
| [COCO 2017 自训检测](https://github.com/1b-debug/coco2017-scratch-detector) | 六类、384 输入、等更新预算，TinyDet 从 2,400 图扩到 12,000 图，三种子 AP 均值从 1.751 升至 2.830。 |
| [MOT17 遮挡恢复](https://github.com/1b-debug/mot17-kalman-tracker) | 行人低可见事件中，同 ID 恢复从 65 次增至 69 次。迁移到 KITTI，延长保留期在两秒断流有效，短断流时首次异号增多。 |
| [车辆路径跟踪](https://github.com/1b-debug/vehicle-path-tracking) | 已知 0.40 秒转向延迟、恒速 7.5 m/s 的仿真中，LQR 补偿前后横向 RMSE 为 2.640 和 0.061 m。 |

[个人网站](https://1b-debug.github.io/) · [English](https://1b-debug.github.io/?lang=en) · [项目分工与第三方来源](https://github.com/1b-debug/robust-multisensor-tracking/blob/0c8884e1c6b0fd96733928de879ccd101a0a3322/CONTRIBUTIONS.md)

我确定了研究方向、从零训练的要求和验收标准。Codex 参与实现、运行、核验及文稿制作。下方保留早期实验，数据和训练预算与上表分别记录。

<!--
**1b-debug/1b-debug** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->

<!-- robotics-portfolio:start -->
## COCO 2017 小目标检测

多抽含小目标的训练图，能改善小目标检测吗？固定自训 YOLO11n 的起始权重、640 输入和 4,500 次更新，两个种子的小目标实例曝光都增加了约 **20%**。在 4,500 张既有评估图上复评，小目标 AP 分别变化 **−0.04、+0.12 点**。固定诊断阈值下，两次都减少了漏检，也增加了误检。

[演示](https://raw.githubusercontent.com/1b-debug/coco2017-scratch-detector/main/results/sampling/cases.svg) ｜ [代码](https://github.com/1b-debug/coco2017-scratch-detector/blob/main/sampling.py) ｜ [实验结果](https://github.com/1b-debug/coco2017-scratch-detector#小目标重采样对照)

## 早期跟踪与控制实验

- **离线视频行人感知** · 在 MOT17 五段共 3,954 帧上，使用同一自训检测器，加入低分框二阶段关联后 HOTA 从 **26.21 升至 27.68**，ID 切换增加 51 次。 [项目和实验](https://github.com/1b-debug/mot17-kalman-tracker)
- **车辆路径跟踪** · 固定 Pure Pursuit 和 0.40 秒转向延迟，基于曲率的速度规划把仿真的横向 RMSE 从 **1.539 m 降至 0.984 m**，通行时间从 9.93 s 增至 13.13 s。 [项目和实验](https://github.com/1b-debug/vehicle-path-tracking)

目标检测使用 Ultralytics YOLO11n 和 COCOeval，跟踪评估使用 TrackEval，横向控制复现了 Pure Pursuit 与 Stanley。项目实现了图像采样与误差分析、检测框缓存、卡尔曼预测与轨迹关联、曲率速度规划。Codex 协助实现、运行和验证实验、整理文档。
<!-- robotics-portfolio:end -->
