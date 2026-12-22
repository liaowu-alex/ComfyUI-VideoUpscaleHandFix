# 舞蹈视频中的手部骨骼提取

[English](DEMO-NOTES.md) · **简体中文**

中间和右侧放大的都是舞者的右手。下方骨骼由独立运行的 MediaPipe Hand Landmarker 提取，显示时居中并缩放到各自的画框。没有检出手的画面保留空白。演示从第 36 帧开始，在接近结尾的第 94 帧停留。帧号从 0 开始。

## 怎样计算检出次数

| 送入检测器的画面 | 左手 | 右手 | 合计 |
| --- | ---: | ---: | ---: |
| 低清原片 | 48 | 31 | 79 |
| 仅放大 2 倍 | 86 | 80 | 166 |
| 放大 2 倍并开启手部增强 | 89 | 80 | 169 |

97 帧中，每帧的左右手各检查一次，合计 194 次。如果检测器在预期手腕位置附近找到一组包含 21 个关键点的手部骨骼，就记为检出一次。[逐帧记录](detections.csv)保留了每只手的结果，包括漏检。

本次测试选取两个舞蹈片段，人工模拟低清画面。检出次数只反映这段素材里有多少次能提取到骨骼。即使骨骼看起来合理，手指也可能错位。判断手指位置、帧间稳定性和动作迁移效果还需要逐帧比对。此次提升主要来自放大。局部滤镜让部分帧更容易检出，也让另一些帧出现漏检。

## 如何复现

1. 把 [dance-input.mp4](dance-input.mp4) 保存到 `ComfyUI/input/`，导入 [dance-workflow.json](dance-workflow.json) 并选中视频。工作流到保存增强视频为止。[dance-output.mp4](dance-output.mp4) 是 ComfyUI 实际运行后编码保存的结果。
2. 先关闭 `hand_enhance` 跑一次，再开启它跑一次。两次均使用 `realesr-general-x4v3`，放大 2 倍，分块大小为 0，锐化强度为 1.35，去噪强度为 0.10，手部外扩比例为 0.20，羽化比例为 0.12。节点在原帧上定位手部，检测阈值和存在阈值均为 0.3。局部滤镜在 65 帧中改变了像素值。
3. 统计时用 PyAV 14.4.0 将原片解码为 RGB，直接读取节点在视频编码前输出的图像批次。测试使用 Apple M4 的 MPS 后端、PyTorch 和 MediaPipe 0.10.33。重新编码可能改变检出结果。
4. 用 [Pose Landmarker Full](https://ai.google.dev/edge/mediapipe/solutions/vision/pose_landmarker) 的 IMAGE 模式逐帧检测低清原片，取第一个人体姿态。每只手以手腕、食指和小指坐标的加权平均值为中心，截取 54 × 54 像素，权重依次为 0.36、0.32 和 0.32。左上角坐标取整，确保裁剪框不超出画面。两组放大结果的裁剪坐标和尺寸都乘以 2，保证三组使用同一区域。第 15 帧未检出人体姿态，三组都记为左右手各漏检一次。
5. 用 [Hand Landmarker](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker) 的 IMAGE 模式分别检测每个裁剪区域，最多检测两只手，检测阈值和存在阈值均为 0.5。选取手腕最靠近人体模型预测位置的候选结果，距离不超过裁剪框宽度的 35% 才计入。每侧最多计一次，缺失的关键点不做插值。

演示放大显示 54 × 54 裁剪框中心的 34 × 34 像素，放大后对应 68 × 68 像素。第 15 帧只用固定裁剪框展示画面，未补画身体或手指关键点。演示底部的两组统计都涵盖全片的**左右两只手**。

## 素材与许可

- 舞蹈片段和演示改编自 Wikimania 2022 的 [Wikimania 2022 – Bharatanatyam Dance Performance](https://commons.wikimedia.org/wiki/File:Wikimania_2022_-_Bharatanatyam_Dance_Performance.webm)。两段无声片段按顺序分别从原片约 07:54 和 07:07 开始。画面裁成正方形，采样为每秒 15 帧，缩至 216 × 216 像素，再经高斯模糊处理（σ 为 0.90，分三步）。对比演示加入放大、局部滤波、手部特写和关键点叠加。
- 手部近景改编自 S. Perquin 的 [Finger-counting in Dutch](https://commons.wikimedia.org/wiki/File:Finger-counting_in_Dutch.webm)。片段从原片第 1.05 秒开始，裁剪后以每秒 15 帧采样至 240 × 240 像素，经高斯模糊处理（σ 为 1.15，分三步）后编码。两次对比使用同一份解码后的[输入视频](hand-gesture.mp4)和[工作流](hand-detail.json)。中间与右侧都将输出中的同一块 300 × 300 像素区域再放大 1.6 倍展示，只用于比较图像细节。

两份原作、改编视频、中英文演示动图和工作流截图中的视频画面均采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可。代码另有许可。
