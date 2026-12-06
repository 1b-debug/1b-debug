# 机器人工程本科｜做视觉感知、状态估计和运动控制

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

## 其他项目

- **离线视频行人感知** · 在 MOT17 五段共 3,954 帧上，使用同一自训检测器，加入低分框二阶段关联后 HOTA 从 **26.21 升至 27.68**，ID 切换增加 51 次。 [项目和实验](https://github.com/1b-debug/mot17-kalman-tracker)
- **车辆路径跟踪** · 固定 Pure Pursuit 和 0.40 秒转向延迟，基于曲率的速度规划把仿真的横向 RMSE 从 **1.539 m 降至 0.984 m**，通行时间从 9.93 s 增至 13.13 s。 [项目和实验](https://github.com/1b-debug/vehicle-path-tracking)

目标检测使用 Ultralytics YOLO11n 和 COCOeval，跟踪评估使用 TrackEval，横向控制复现了 Pure Pursuit 与 Stanley。项目实现了图像采样与误差分析、检测框缓存、卡尔曼预测与轨迹关联、曲率速度规划。Codex 协助实现、运行和验证实验、整理文档。
<!-- robotics-portfolio:end -->
