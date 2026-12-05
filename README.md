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
## 离线视频行人感知

行人检测分数短暂下降时，低分框能否接住原轨迹 ID？在 MOT17 五段共 3,954 帧上，仅用高分框、直接降阈值、二阶段关联的 HOTA 分别为 **26.21、25.37、27.68**。二阶段相对直接降阈值少了 **5,585** 次误检，相对高分基线多了 **51** 次 ID 切换。

[演示](https://raw.githubusercontent.com/1b-debug/mot17-kalman-tracker/main/results/low-score/demo.svg) ｜ [代码](https://github.com/1b-debug/mot17-kalman-tracker/blob/main/tracker.py) ｜ [实验结果](https://github.com/1b-debug/mot17-kalman-tracker/blob/main/results/low-score/evaluation.json)

## 其他项目

- **COCO 边界框检测** · 使用同一自训权重把推理尺寸从 384 提到 640，500 张开发图上的小目标 AP 从 **3.97 升至 7.26**，六类 AP 从 16.51 降至 15.43。 [项目和实验](https://github.com/1b-debug/coco2017-scratch-detector)
- **车辆路径跟踪** · 固定 Pure Pursuit 和 0.40 秒转向延迟，基于曲率的速度规划把仿真的横向 RMSE 从 **1.539 m 降至 0.984 m**，通行时间从 9.93 s 增至 13.13 s。 [项目和实验](https://github.com/1b-debug/vehicle-path-tracking)

检测器采用 Ultralytics 的 YOLO11n 架构，视频对照分别使用本项目自训权重和官方预训练权重。项目实现了检测框缓存、卡尔曼预测与轨迹关联、曲率速度规划。跟踪评估使用 TrackEval，横向控制复现了 Pure Pursuit 与 Stanley。Codex 协助实现、运行和验证实验、整理文档。
<!-- robotics-portfolio:end -->
