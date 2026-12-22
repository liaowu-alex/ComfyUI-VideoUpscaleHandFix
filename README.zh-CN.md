# ComfyUI 视频放大与手部增强

[![English](https://cdn.jsdelivr.net/gh/liaowu-alex/ComfyUI-VideoUpscaleHandFix@38108e9270159194ebcb45e66788330abdef508c/lang-en.svg)](README.md#video-upscale-hand-fix-for-comfyui "Switch to English") [![简体中文](https://cdn.jsdelivr.net/gh/liaowu-alex/ComfyUI-VideoUpscaleHandFix@38108e9270159194ebcb45e66788330abdef508c/lang-zh-active.svg)](#comfyui-视频放大与手部增强 "简体中文") &nbsp; ![ComfyUI 视频 · 放大 Real-ESRGAN · 代码 MIT](https://cdn.jsdelivr.net/gh/liaowu-alex/ComfyUI-VideoUpscaleHandFix@38108e9270159194ebcb45e66788330abdef508c/badges.zh-CN.svg)

做舞蹈动作迁移时，全景里的手可能只有十几个像素。肩膀和手肘都跟上了，手指骨骼却会时有时无。把 **Video Upscale Hand Fix** 放在姿态提取之前，先放大画面，再增强检测到的手部区域。

[安装](#安装) · [Discord 交流群](https://discord.gg/p4U8vnY5ET) · [反馈问题](https://github.com/liaowu-alex/ComfyUI-VideoUpscaleHandFix/issues)

![左侧是低清舞蹈全景，方框跟随舞者的右手。中间是原片手部特写，右侧是放大增强后的同一区域。下方显示各自提取的手部骨骼。](https://cdn.jsdelivr.net/gh/liaowu-alex/ComfyUI-VideoUpscaleHandFix@38108e9270159194ebcb45e66788330abdef508c/demo.zh-CN.gif)

[中文演示 · 9.2 秒 MP4](https://github.com/liaowu-alex/ComfyUI-VideoUpscaleHandFix/blob/fd64b2225973554c371043363a0d0b14f945d4a1/demo.zh-CN.mp4) · [视频和工作流 ZIP](https://github.com/liaowu-alex/ComfyUI-VideoUpscaleHandFix/archive/38108e9270159194ebcb45e66788330abdef508c.zip) · [逐帧记录](https://github.com/liaowu-alex/ComfyUI-VideoUpscaleHandFix/blob/fd64b2225973554c371043363a0d0b14f945d4a1/detections.csv)

**看舞者伸出去的右手。** 第 36 帧，原片没有检出手部骨骼，处理后检出 21 个关键点。动作迁移时，这一帧就有了可供参考的手指位置。

这段舞蹈用降采样和轻微模糊模拟低清素材。97 帧中每帧分别检查左右手，合计 194 次。相同的检测器在原片上检出 **79 次**，仅放大 2 倍时检出 **166 次**，再开启手部增强后检出 **169 次**。

这次改善主要来自放大。左右手分别计数，一帧最多检出两次。要判断手指位置是否准确、动作迁移后是否稳定，还需要逐帧对比。[查看测试方法与参数](https://github.com/liaowu-alex/ComfyUI-VideoUpscaleHandFix/blob/38108e9270159194ebcb45e66788330abdef508c/DEMO-NOTES.zh-CN.md)

舞蹈片段改编自 Wikimania 2022 的 [Bharatanatyam Dance Performance](https://commons.wikimedia.org/wiki/File:Wikimania_2022_-_Bharatanatyam_Dance_Performance.webm)。裁剪、模糊、放大并叠加骨骼后的演示沿用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可。

## 工作流

![舞蹈视频拆帧后接入 Video Upscale Hand Fix，输出的画面以每秒 15 帧合成并保存。](https://cdn.jsdelivr.net/gh/liaowu-alex/ComfyUI-VideoUpscaleHandFix@fd64b2225973554c371043363a0d0b14f945d4a1/workflow.jpg)

[工作流 JSON](https://github.com/liaowu-alex/ComfyUI-VideoUpscaleHandFix/blob/fd64b2225973554c371043363a0d0b14f945d4a1/dance-workflow.json) · [低清输入](https://github.com/liaowu-alex/ComfyUI-VideoUpscaleHandFix/blob/fd64b2225973554c371043363a0d0b14f945d4a1/dance-input.mp4) · [节点输出](https://github.com/liaowu-alex/ComfyUI-VideoUpscaleHandFix/blob/fd64b2225973554c371043363a0d0b14f945d4a1/dance-output.mp4)

将 `dance-input.mp4` 放入 `ComfyUI/input/`，导入 JSON 选中视频，保持 **15 fps**。示例工作流会保存增强后的视频。要做动作迁移，把节点的 `IMAGE` 输出接到姿态提取器，再把提取出的骨骼交给动作迁移工作流。

节点在输入帧上查找手部。如果没找到，仍会放大整帧，局部滤镜会跳过漏检的手。演示中的骨骼由后续的 MediaPipe 检测器生成。

<details>
<summary>手部近景对比 · 关闭与开启局部增强</summary>

![左侧是模拟轻微失焦的手势片段，中间仅放大 2 倍，右侧在同一倍率下开启手部增强。](https://cdn.jsdelivr.net/gh/liaowu-alex/ComfyUI-VideoUpscaleHandFix@38108e9270159194ebcb45e66788330abdef508c/detail.zh-CN.gif)

[5.6 秒 MP4](https://github.com/liaowu-alex/ComfyUI-VideoUpscaleHandFix/blob/38108e9270159194ebcb45e66788330abdef508c/detail.zh-CN.mp4) · [手势片段](https://github.com/liaowu-alex/ComfyUI-VideoUpscaleHandFix/blob/fd64b2225973554c371043363a0d0b14f945d4a1/hand-gesture.mp4) · [近景工作流 JSON](https://github.com/liaowu-alex/ComfyUI-VideoUpscaleHandFix/blob/fd64b2225973554c371043363a0d0b14f945d4a1/hand-detail.json)

两次处理都从同一份轻微失焦的输入开始。白框标出取景区域，中间与右侧对同一处细节再放大 1.6 倍展示。此例只比较手部纹理。

近景改编自 S. Perquin 的 [Finger-counting in Dutch](https://commons.wikimedia.org/wiki/File:Finger-counting_in_Dutch.webm)，经裁剪、降采样、模糊和增强，沿用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可。

</details>

## 功能

- 支持 5 种超分辨率模型，含适合视频的轻量模型。详见[节点实现](nodes/video_upscale_hand_fix.py)。
- 用 MediaPipe Hand Landmarker 在原帧中定位最多两只手。
- 先锐化手部细节，再用双边滤波减少噪点。
- 对增强区域的边缘做高斯羽化，减轻接缝。
- 自动下载模型，记录下载进度和超时信息。
- 自动选择 MPS、CUDA 或 CPU。MPS 初始化或推理失败时改用 CPU。
- 缓存模型和检测器，处理后续帧时复用。

## 安装

使用运行 ComfyUI 的 Python 环境（3.10 或更高版本）。在 ComfyUI 根目录下执行以下命令。

```bash
cd custom_nodes
git clone https://github.com/liaowu-alex/ComfyUI-VideoUpscaleHandFix.git
cd ComfyUI-VideoUpscaleHandFix
python -m pip install -r requirements.txt
```

依赖：`opencv-python`、`mediapipe>=0.10`、`realesrgan`、`basicsr`、`gfpgan`、`facexlib`、`scipy`。

> 新版 torchvision 已移除 `torchvision.transforms.functional_tensor`，节点会自动处理兼容问题。

重启 ComfyUI，在 `video` 分类中搜索 **Video Upscale Hand Fix**。首次运行时，节点会按需下载模型。

- Real-ESRGAN 模型 → `ComfyUI/models/upscale_models/`
- MediaPipe 手部模型 `hand_landmarker.task` → `ComfyUI/models/mediapipe/`

## 使用

可以直接导入上面的[舞蹈工作流](#工作流)。如果已安装 VideoHelperSuite，也可以使用 [VHS 工作流](workflow_upscale_hand_fix.json)。VHS 示例默认输出 16 fps，请改成源视频的帧率，并将音频直接接入视频合成节点。

```
VHS_LoadVideo ──IMAGE──> VideoUpscaleHandFix ──IMAGE──> VHS_VideoCombine
```

**做动作迁移前，先选一小段手势明显的视频试跑。** 用同一个姿态提取器分别处理原片、仅放大 2 倍的版本和放大 2 倍后开启 `hand_enhance` 的版本。对照相同帧，检查有没有漏检、手指错位或骨骼抖动。

快速动作或遮挡可能让手部增强时有时无，造成闪烁。局部滤镜无法补回被遮挡的手指。

## 参数说明

### 输入
| 参数 | 类型 | 默认 | 说明 |
|---|---|---|---|
| `images` | IMAGE | — | 视频帧序列 `(N, H, W, 3)`，float32 [0,1] |

### 模型与放大
| 参数 | 类型 | 默认 | 范围 | 说明 |
|---|---|---|---|---|
| `model` | 下拉 | `RealESRGAN_x2plus` | 见下表 | 选择超分辨率模型 |
| `scale_factor` | INT | 2 | 1-4 | 输出放大倍数；`1` 跳过整帧放大，仍可开启手部增强 |
| `tile_size` | INT | 256 | 0-512（步进 64） | 分块大小；`0` 不分块（通常需要更多显存） |

#### 5 个可选模型

| 名称 | 架构 | 参数量 | 适合 |
|---|---|---|---|
| `RealESRGAN_x2plus` | RRDB-23 | 16.7M | 通用 2x，质量稳定 |
| `RealESRGAN_x4plus` | RRDB-23 | 16.7M | 通用 4x |
| `RealESRGAN_x4plus_anime_6B` | RRDB-6 | 4.5M | 动漫，真人慎用 |
| `realesr-animevideov3` | SRVGG-16 | **0.62M** | 视频专用，速度极快 |
| `realesr-general-x4v3` | SRVGG-32 | **1.21M** | **真人视频首选** |

> 真人舞蹈推荐顺序：`realesr-general-x4v3` > `realesr-animevideov3` > `RealESRGAN_x2plus`

### 手部增强
| 参数 | 类型 | 默认 | 范围 | 说明 |
|---|---|---|---|---|
| `hand_enhance` | BOOL | True | — | 是否增强手部；不露手的视频建议关闭 |
| `hand_boost_strength` | FLOAT | 0.5 | 0.0-2.0 | 手部锐化强度；超过 1.2 易出光晕 |
| `denoise_strength` | FLOAT | 0.3 | 0.0-1.0 | 双边滤波去噪强度，过高会抹平细节 |
| `hand_padding_ratio` | FLOAT | 0.35 | 0.0-1.0 | 手部检测框外扩比例；切到指尖时调大 |
| `feather_ratio` | FLOAT | 0.12 | 0.0-0.5 | 羽化融合宽度；看到接缝时调大 |

### 输出
| 参数 | 类型 | 说明 |
|---|---|---|
| `images` | IMAGE | 放大后的帧序列 |

## 调参速查

| 你想要 | 配置 |
|---|---|
| **快速预览** | `model=realesr-animevideov3, scale_factor=2, hand_enhance=False, tile_size=0` |
| **质量优先（真人）** | `model=realesr-general-x4v3, scale_factor=2, hand_enhance=True, hand_boost_strength=0.6, denoise_strength=0.3, tile_size=256` |
| **强调手部细节** | `model=realesr-general-x4v3, scale_factor=2, hand_enhance=True, hand_boost_strength=0.8, denoise_strength=0.2, tile_size=128` |
| **运动模糊场景** | `model=realesr-general-x4v3, scale_factor=2, hand_enhance=True, hand_boost_strength=0.3, denoise_strength=0.5` |

| 现象 | 调整 |
|---|---|
| 手指被裁掉 | `hand_padding_ratio` ↑ 到 0.5+ |
| 增强溢出到衣服/脸 | `hand_padding_ratio` ↓ 到 0.2 |
| 手部边缘有接缝 | `feather_ratio` ↑ 到 0.2 |
| 增强效果太弱 | `feather_ratio` ↓ 到 0.05 |
| 皮肤过于平滑，有塑料感 | 调低 `denoise_strength` |
| 出现暗边光晕 | `hand_boost_strength` ↓ 到 0.5 以下 |

## 设计取舍

**为什么不用生成式模型修手？**

舞者的手快速移动时，逐帧生成的手指形状和朝向可能不一致，导致画面抖动。本节点在整帧放大之后，只对检测到的手部区域做局部滤波和融合。各帧独立处理，不跟踪手部轨迹。

**为什么在原帧上检测手部？**

在原帧上运行 MediaPipe 可以减少计算量。节点将检测框按放大倍数映射到输出帧，在对应区域应用滤镜。

模型权重来自 [Real-ESRGAN 官方发布页](https://github.com/xinntao/Real-ESRGAN/releases)。

## 技术架构

```
原帧 (H,W,3, RGB) ─┬─> Real-ESRGAN ─> 放大帧 (sH,sW,3, BGR)
                   │
                   └─> MediaPipe ────> 手部检测框列表
                                              │
                                              ▼
                            裁剪 → 锐化 → 双边滤波
                                              │
                                              ▼
                                    高斯羽化融合
                                              │
                                              ▼
                                          最终帧
```

## 性能参考（Apple M4 / MPS）

| 配置 | 处理速度（576×320 输入 → 1152×640） |
|---|---|
| `realesr-animevideov3` + `tile_size=0` + `hand_enhance=False` | ~0.3s/帧 |
| `realesr-general-x4v3` + `tile_size=256` + `hand_enhance=True` | ~1.5s/帧 |
| `RealESRGAN_x2plus` + `tile_size=256` + `hand_enhance=True` | ~3s/帧 |

## 许可

[项目元数据](pyproject.toml)中声明代码采用 MIT 许可。模型权重遵循 [Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN/blob/master/LICENSE) 与 [MediaPipe](https://github.com/google-ai-edge/mediapipe/blob/master/LICENSE) 各自的许可协议。
