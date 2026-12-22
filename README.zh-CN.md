# Video Upscale Hand Fix for ComfyUI

![ComfyUI Video · Upscale Real-ESRGAN · Code MIT](https://cdn.jsdelivr.net/gh/liaowu-alex/ComfyUI-VideoUpscaleHandFix@fd64b2225973554c371043363a0d0b14f945d4a1/badges.svg)

做舞蹈动作迁移时，全景里的手可能只有十几个像素。肩膀和手肘都跟上了，手指骨骼却会时有时无。把 **Video Upscale Hand Fix** 放在姿态提取之前，先放大画面，再增强检测到的手部区域。

[安装](#安装) · [English](README.md) · [Discord 交流群](https://discord.gg/p4U8vnY5ET) · [反馈问题](https://github.com/liaowu-alex/ComfyUI-VideoUpscaleHandFix/issues)

![左侧是低清舞蹈全景，方框跟随舞者的右手。中间是原片手部特写，右侧是放大增强后的同一区域。下方显示各自提取的手部骨骼。](https://cdn.jsdelivr.net/gh/liaowu-alex/ComfyUI-VideoUpscaleHandFix@fd64b2225973554c371043363a0d0b14f945d4a1/demo.gif)

[中文演示 · 9.2 秒 MP4](https://github.com/liaowu-alex/ComfyUI-VideoUpscaleHandFix/blob/fd64b2225973554c371043363a0d0b14f945d4a1/demo.zh-CN.mp4) · [视频和工作流 ZIP](https://github.com/liaowu-alex/ComfyUI-VideoUpscaleHandFix/archive/fd64b2225973554c371043363a0d0b14f945d4a1.zip) · [逐帧记录](https://github.com/liaowu-alex/ComfyUI-VideoUpscaleHandFix/blob/fd64b2225973554c371043363a0d0b14f945d4a1/detections.csv)

**看舞者伸出去的右手。** 第 36 帧，原片没有检出手部骨骼，处理后检出 21 个关键点。动作迁移时，这一帧就有了可供参考的手指位置。

这段舞蹈用降采样和轻微模糊模拟低清素材。97 帧中每帧分别检查左右手，合计 194 次。相同的检测器在原片上检出 **79 次**，仅放大 2 倍时检出 **166 次**，再开启手部增强后检出 **169 次**。

这次改善主要来自放大。检出次数只反映有多少帧能拿到手部关键点，手指位置是否准确、迁移后是否稳定还要看实际结果。[查看测试方法与参数](https://github.com/liaowu-alex/ComfyUI-VideoUpscaleHandFix/blob/fd64b2225973554c371043363a0d0b14f945d4a1/DEMO-NOTES.md)

舞蹈片段改编自 Wikimania 2022 的 [Bharatanatyam Dance Performance](https://commons.wikimedia.org/wiki/File:Wikimania_2022_-_Bharatanatyam_Dance_Performance.webm)。裁剪、模糊、放大并叠加骨骼后的演示沿用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可。

## 工作流

![舞蹈视频拆帧后接入 Video Upscale Hand Fix，输出的画面以每秒 15 帧合成并保存。](https://cdn.jsdelivr.net/gh/liaowu-alex/ComfyUI-VideoUpscaleHandFix@fd64b2225973554c371043363a0d0b14f945d4a1/workflow.jpg)

[工作流 JSON](https://github.com/liaowu-alex/ComfyUI-VideoUpscaleHandFix/blob/fd64b2225973554c371043363a0d0b14f945d4a1/dance-workflow.json) · [低清输入](https://github.com/liaowu-alex/ComfyUI-VideoUpscaleHandFix/blob/fd64b2225973554c371043363a0d0b14f945d4a1/dance-input.mp4) · [节点输出](https://github.com/liaowu-alex/ComfyUI-VideoUpscaleHandFix/blob/fd64b2225973554c371043363a0d0b14f945d4a1/dance-output.mp4)

将 `dance-input.mp4` 放入 `ComfyUI/input/`，导入 JSON 选中视频，保持 **15 fps**。示例工作流会保存增强后的视频。要做动作迁移，把节点的 `IMAGE` 输出接到姿态提取器，再把提取出的骨骼交给动作迁移工作流。

节点在输入帧上查找手部。如果没找到，仍会放大整帧，局部滤镜会跳过漏检的手。演示中的骨骼由后续的 MediaPipe 检测器生成。

<details>
<summary>手部近景对比 · 关闭与开启局部增强</summary>

![左侧是模拟轻微失焦的手势片段，中间仅放大 2 倍，右侧在同一倍率下开启手部增强。](https://cdn.jsdelivr.net/gh/liaowu-alex/ComfyUI-VideoUpscaleHandFix@fd64b2225973554c371043363a0d0b14f945d4a1/detail.gif)

[5.6 秒 MP4](https://github.com/liaowu-alex/ComfyUI-VideoUpscaleHandFix/blob/fd64b2225973554c371043363a0d0b14f945d4a1/detail.mp4) · [手势片段](https://github.com/liaowu-alex/ComfyUI-VideoUpscaleHandFix/blob/fd64b2225973554c371043363a0d0b14f945d4a1/hand-gesture.mp4) · [近景工作流 JSON](https://github.com/liaowu-alex/ComfyUI-VideoUpscaleHandFix/blob/fd64b2225973554c371043363a0d0b14f945d4a1/hand-detail.json)

两次处理都从同一份轻微失焦的输入开始。白框标出取景区域，中间与右侧对同一处细节再放大 1.6 倍展示。此例只比较手部纹理。

近景改编自 S. Perquin 的 [Finger-counting in Dutch](https://commons.wikimedia.org/wiki/File:Finger-counting_in_Dutch.webm)，经裁剪、降采样、模糊和增强，沿用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可。

</details>

## 功能

- 5 个可选 SR 模型（含视频专用的轻量 SRVGGNetCompact，0.6M / 1.2M 参数）
- MediaPipe HandLandmarker 检测手部 bbox
- 手部区域 unsharp mask 锐化 + bilateralFilter 去噪
- 高斯羽化 alpha 融合，减轻接缝
- 模型自动下载（带超时和进度日志）
- MPS / CUDA / CPU 自动选择，MPS 推理失败自动 fallback CPU
- 模型与 detector 模块级缓存，多帧复用

## 安装

使用 ComfyUI 自己的 Python 环境（3.10 或更高），从包含 ComfyUI 文件夹的目录开始。

```bash
cd ComfyUI/custom_nodes
git clone https://github.com/liaowu-alex/ComfyUI-VideoUpscaleHandFix.git
cd ComfyUI-VideoUpscaleHandFix
python -m pip install -r requirements.txt
```

依赖：`opencv-python`、`mediapipe>=0.10`、`realesrgan`、`basicsr`、`gfpgan`、`facexlib`、`scipy`。

> **torchvision 兼容性**：节点会自动给 `torchvision.transforms.functional_tensor` 打 shim，无需手动处理新版 torchvision 移除该模块的问题。

重启 ComfyUI。首次启用对应功能时，节点会自动下载缺少的模型。
- ESRGAN 模型 → `ComfyUI/models/upscale_models/`
- MediaPipe 手部模型 → `ComfyUI/models/mediapipe/`

## 使用

[工作流示例](workflow_upscale_hand_fix.json) 使用 VideoHelperSuite 的两个 VHS 节点。将示例中的输出帧率（默认 16 fps）改成源视频的帧率，音频直接接入合成节点。

```
VHS_LoadVideo ──IMAGE──> VideoUpscaleHandFix ──IMAGE──> VHS_VideoCombine
```

节点位于 ComfyUI 的 `video` 分类下。

## 参数说明

### 输入
| 参数 | 类型 | 默认 | 说明 |
|---|---|---|---|
| `images` | IMAGE | — | 视频帧序列 `(N, H, W, 3)`，float32 [0,1] |

### 模型与放大
| 参数 | 类型 | 默认 | 范围 | 说明 |
|---|---|---|---|---|
| `model` | 下拉 | `RealESRGAN_x2plus` | 见下表 | 选择 SR 模型 |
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
| `hand_boost_strength` | FLOAT | 0.5 | 0.0-2.0 | unsharp mask 锐化强度；超过 1.2 易出光晕 |
| `denoise_strength` | FLOAT | 0.3 | 0.0-1.0 | bilateralFilter 去噪强度；与锐化对抗 |
| `hand_padding_ratio` | FLOAT | 0.35 | 0.0-1.0 | 手部 bbox 外扩比例；切到指尖时调大 |
| `feather_ratio` | FLOAT | 0.12 | 0.0-0.5 | 羽化融合宽度；看到接缝时调大 |

### 输出
| 参数 | 类型 | 说明 |
|---|---|---|
| `images` | IMAGE | 放大后的帧序列 |

## 调参速查

| 你想要 | 配置 |
|---|---|
| **快速预览** | `model=realesr-animevideov3, scale=2, hand_enhance=False, tile=0` |
| **质量优先（真人）** | `model=realesr-general-x4v3, scale=2, hand_enhance=True, boost=0.6, denoise=0.3, tile=256` |
| **强调手部细节** | `model=realesr-general-x4v3, scale=2, hand_enhance=True, boost=0.8, denoise=0.2, tile=128` |
| **运动模糊场景** | `model=realesr-general-x4v3, scale=2, hand_enhance=True, boost=0.3, denoise=0.5` |

| 现象 | 调整 |
|---|---|
| 手指被裁掉 | `hand_padding_ratio` ↑ 到 0.5+ |
| 增强溢出到衣服/脸 | `hand_padding_ratio` ↓ 到 0.2 |
| 手部边缘有接缝 | `feather_ratio` ↑ 到 0.2 |
| 增强效果太弱 | `feather_ratio` ↓ 到 0.05 |
| 手部"塑料感" | `hand_boost_strength` ↓，`denoise_strength` ↑ |
| 出现暗边光晕 | `hand_boost_strength` ↓ 到 0.5 以下 |

## 设计取舍

**为什么不用生成式模型修手？**

真人舞蹈手部运动幅度大、速度快，diffusion / inpainting 类模型难以保证帧间一致性 — 同一只手在前后帧可能生成不同的指节数量或朝向，整段视频会出现明显抖动。本节点在整帧放大之后，只对检测到的手部区域做局部滤波和融合。各帧独立处理，不跟踪手部轨迹。

**手部检测在原帧而非放大帧上做**：MediaPipe 对小图也能检，省下放大帧的检测成本，bbox 再按比例 scale 到放大帧。

**Real-ESRGAN 模型权重源自 [xinntao/Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN) 官方 release**。

## 技术架构

```
原帧 (H,W,3, RGB) ─┬─> Real-ESRGAN ─> 放大帧 (sH,sW,3, BGR)
                   │
                   └─> MediaPipe ────> 手部 bbox 列表
                                              │
                                              ▼
                            crop -> unsharp -> bilateral
                                              │
                                              ▼
                                    高斯羽化 alpha blend
                                              │
                                              ▼
                                          最终帧
```

## 性能参考（Apple M4 / MPS）

| 配置 | 处理速度（576×320 输入 → 1152×640） |
|---|---|
| `realesr-animevideov3` + `tile=0` + `hand_enhance=False` | ~0.3s/帧 |
| `realesr-general-x4v3` + `tile=256` + `hand_enhance=True` | ~1.5s/帧 |
| `RealESRGAN_x2plus` + `tile=256` + `hand_enhance=True` | ~3s/帧 |

## 许可

代码使用 MIT。模型权重遵循 [Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN/blob/master/LICENSE) 与 [MediaPipe](https://github.com/google-ai-edge/mediapipe/blob/master/LICENSE) 各自的 license。
