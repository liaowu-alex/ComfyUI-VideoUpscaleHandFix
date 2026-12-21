# Video Upscale Hand Fix for ComfyUI

![ComfyUI Video · Upscale Real-ESRGAN · Code MIT](https://cdn.jsdelivr.net/gh/liaowu-alex/ComfyUI-VideoUpscaleHandFix@0b25cba9318fe402d1a655c689d7b1114f2b24ea/badges.svg)

用 Real-ESRGAN 放大整帧，再用 MediaPipe 定位手部。只在检测到的手部区域内做额外锐化和降噪。

[安装](#安装) · [English](README.md) · [Discord 交流群](https://discord.gg/p4U8vnY5ET) · [反馈问题](https://github.com/liaowu-alex/ComfyUI-VideoUpscaleHandFix/issues)

![左侧为手势原片，中间关闭手部增强，右侧开启增强。后两栏显示同一区域的局部放大。](https://cdn.jsdelivr.net/gh/liaowu-alex/ComfyUI-VideoUpscaleHandFix@0b25cba9318fe402d1a655c689d7b1114f2b24ea/demo.gif)

[演示视频 · 5.6 秒 MP4](https://github.com/liaowu-alex/ComfyUI-VideoUpscaleHandFix/blob/0b25cba9318fe402d1a655c689d7b1114f2b24ea/demo.mp4) · [视频和工作流 ZIP](https://github.com/liaowu-alex/ComfyUI-VideoUpscaleHandFix/archive/0b25cba9318fe402d1a655c689d7b1114f2b24ea.zip) · [参数与素材说明](https://github.com/liaowu-alex/ComfyUI-VideoUpscaleHandFix/blob/0b25cba9318fe402d1a655c689d7b1114f2b24ea/DEMO-NOTES.md)

左侧白框是固定取景范围。中间和右侧均用 `realesr-general-x4v3` 输出 **2×** 画面，局部再放大 1.6 倍展示。对比指尖和关节纹理时，只有右侧开启了手部增强。

素材改编自 S. Perquin 的 [Finger-counting in Dutch](https://commons.wikimedia.org/wiki/File:Finger-counting_in_Dutch.webm)。裁剪、重采样和处理后的示例视频、动图与截图沿用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可。

## 工作流

![原生视频节点拆帧后送入 Video Upscale Hand Fix，再以每秒 15 帧合成视频](https://cdn.jsdelivr.net/gh/liaowu-alex/ComfyUI-VideoUpscaleHandFix@0b25cba9318fe402d1a655c689d7b1114f2b24ea/workflow.jpg)

[原生工作流 JSON](https://github.com/liaowu-alex/ComfyUI-VideoUpscaleHandFix/blob/0b25cba9318fe402d1a655c689d7b1114f2b24ea/hand-detail.json) · [手势示例片段](https://github.com/liaowu-alex/ComfyUI-VideoUpscaleHandFix/blob/0b25cba9318fe402d1a655c689d7b1114f2b24ea/hand-gesture.mp4) · [另一个 VHS 示例](workflow_upscale_hand_fix.json)

将 `hand-gesture.mp4` 放进 `ComfyUI/input/`，导入原生工作流，选中视频并保持 **15 fps**。分别关闭、开启 `hand_enhance`，比较同一帧。示例片段经过压缩，像素值可能略有不同。

手部处理只增强已有细节，不重绘手指。节点逐帧检测，最多识别两只手。快速运动或遮挡可能导致漏检或闪烁，建议先用短片段比较开关手部增强后的效果。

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
