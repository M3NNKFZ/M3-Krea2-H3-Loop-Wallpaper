# M3 · Krea2 → H3 无缝循环动态壁纸

**作者：M3**　｜　**版本：v2.0.1**　｜　**发布日期：2026-12-28**

一条在本地 ComfyUI 中完成的高质量「静帧 → 循环视频」工作流：先用 **Krea-2 RAW** 生成高清母版，再由 **MiniMax H3** 以首尾同帧锚点生成带声音提示词的循环动态壁纸（输出为静音 H.264 MP4）。

![M3 · Krea2 → H3 雪夜列车实跑预览](preview/cover.jpg)

▶ **[查看实跑循环视频（1344×768，124 帧 / 24fps，H.264，静音）](preview/demo.mp4)**

> 预览来自与本发布版**执行图完全相同**的完整实跑（v2.0.0，2026-12-25）。v2.0.1 仅更新作者署名与文档，不改变任何提示词、模型选择或采样参数。

## 流程概览

```text
Krea2 RAW bf16 + 3 个风格 LoRA
        │  52 步 · cfg 3.5 · euler/simple · 3864×2176
        ▼
高清静帧（PNG）
        │  ImageScale · lanczos · center
        ▼
1344×768 首帧 = 尾帧
        │  MiniMax H3 FL2VA · 20 步 · 124 帧 @24fps
        ▼
循环动态壁纸（静音 H.264 MP4，约 5.1667 秒）
```

## 包内容

| 路径 | 说明 |
|---|---|
| `workflows/M3_Krea2_H3循环壁纸_v2.0.1.json` | 可导入 ComfyUI 的工作流；`extra.author = "M3"` |
| `README.md` | 使用说明、参数、依赖与署名 |
| `CHANGELOG.md` | 版本记录 |
| `CREDITS.md` | 第三方模板、模型与 LoRA 署名 |
| `docs/验证报告.md` | 本次发布前的全面检测记录，以及同执行图的完整实跑证据 |
| `preview/cover.jpg` | 实跑母版压缩预览图 |
| `preview/demo.mp4` | 实跑 H3 成片（原样，未重编码） |
| `manifest.json` | 机器可读的发布元数据与文件校验值 |
| `SHA256SUMS.txt` | 文件级 SHA-256 校验清单 |

本包**不包含任何模型权重、LoRA 权重或可执行程序**；这些第三方资产请按下文清单自行获取。

## 环境要求

- **ComfyUI**：本次实测为 ComfyUI Desktop **v1.4.0**、内核 **0.50.0**、前端 **1.62.3**、Python 3.13.12、PyTorch **2.14.1+cu130**。成功解析后的 44 个后端节点全部属于 ComfyUI 内置模块，**不需要第三方自定义节点包**。建议使用不低于实测版本的较新 ComfyUI（需支持子图、Krea-2 与 MiniMax H3 节点）。
- **显卡**：实测 NVIDIA GeForce RTX 5060 Laptop GPU，8 GB 显存，Windows。流程依赖 ComfyUI 的动态显存加载/分载；8 GB 显存能完成，但 3864×2176 档耗时很长、显存余量很小。更大显存更从容。
- **磁盘**：仅模型文件约需 90 GB 量级空间，另留输出与缓存空间。

## 依赖清单（权重不随包分发）

将下列文件放到 ComfyUI 的 `models/` 对应目录（ComfyUI Desktop 使用 Shared 模型目录时放到共享目录）。文件名是工作流硬编码引用，**请保持原名**。

### Krea-2 静帧阶段

| 目录 | 文件名 | 作用 / 默认设置 |
|---|---|---|
| `models/diffusion_models/` | `krea2_raw_bf16.safetensors` | Krea-2 RAW bf16 底模 |
| `models/text_encoders/` | `qwen3vl_4b_bf16.safetensors` | 文本编码器，加载类型 `krea2` |
| `models/vae/` | `qwen_image_vae.safetensors` | 图像 VAE |
| `models/loras/` | `krea2_auroral_nostalgia_v1.3.safetensors` | 极光旧梦 v1.3（完整 r128），强度 **0.6** |
| `models/loras/` | `krea2_afterlight_v1.safetensors` | Afterlight，强度 **0.25** |
| `models/loras/` | `krea2_cinematic_shot.safetensors` | Cinematic Shot，强度 **0.5** |

Krea-2 底模、编码器与 VAE 的官方仓库：<https://huggingface.co/Comfy-Org/Krea-2>（镜像：<https://modelscope.cn/models/Comfy-Org/Krea-2>）。极光旧梦 v1.3 官方发布：<https://github.com/AURORAL793/AURORAL-Nostalgia-v1.3/releases/tag/v1.3>。`afterlight`、`cinematic_shot` 请从各自的原始模型发布页获取并遵守其许可。

### MiniMax H3 视频阶段

| 目录 | 文件名 | 作用 / 默认设置 |
|---|---|---|
| `models/diffusion_models/` | `minimax_h3_fl2va_pruned_int8_convrot.safetensors` | H3 FL2VA 视频扩散模型 |
| `models/text_encoders/` | `qwen3vl_32b_minimax_h3_int8_convrot.safetensors` | H3 文本/多模态编码器，类型 `minimax` |
| `models/vae/` | `minimax_h3_video_vae_fp16.safetensors` | H3 视频 VAE |

官方仓库：<https://huggingface.co/Comfy-Org/MiniMax-H3>。本工作流的 H3 为**静音输出**：没有接音频解码/编码分支；视频提示词里的声音段落只是文字描述，不会产生音轨。

> 提示：上游 Comfy-Org 模板中还有若干被旁路（bypass）的备用 LoRA 及子图默认占位值，它们不会出现在执行图里，无需安装。

## 快速开始

1. 安装/更新 ComfyUI，并按上表备齐模型文件；重启 ComfyUI。
2. 把 `workflows/M3_Krea2_H3循环壁纸_v2.0.1.json` 拖进 ComfyUI，或放到用户的 `workflows` 目录后在工作流列表中打开。
3. 确认没有任何“缺少模型”提示。默认工作流已启用 Krea-2 RAW 与三个 LoRA，`prompt_enhance = False`，可直接运行。
4. 点击 **运行**。默认同时输出静帧 PNG 和循环 MP4；输出编号由 ComfyUI 自动递增。
5. 想换主题/随机性：在子图大节点编辑 Krea-2 正向提示词，并分别更换 Krea-2 `seed` 与 H3 `noise_seed`；想固定复现实验参数则保持默认值。

### 默认参数

| 阶段 | 参数 | 默认值 |
|---|---|---|
| Krea-2 静帧 | 底模 / 精度 | `krea2_raw_bf16.safetensors` / bf16 |
| | LoRA（按顺序叠加） | 极光旧梦 v1.3 `0.6` → afterlight `0.25` → cinematic shot `0.5` |
| | 沉默开关 | `prompt_enhance = False`、`enable_lora = True` |
| | 分辨率 | ResolutionSelector：16:9、8.00 MP、步长 8 → **3864×2176** |
| | 采样 | `euler` + `simple`，**52 步**，CFG **3.5**，denoise 1.0 |
| | 种子 | **20261241**（fixed） |
| H3 循环视频 | 输入 | 同一张 Krea-2 图同时接 `first_frame` 与 `last_frame` |
| | 尺寸 / 帧数 / 帧率 | **1344×768**，时长 5.0 秒 → 自动换算 **124 帧 @24fps**（5.1667 秒） |
| | 采样 | `res_multistep` + `simple`，**20 步**，denoise 1.0，无加速 LoRA，CFG 蒸馏默认 1 |
| | 种子 | **20261216**（fixed） |
| | 输出 | `wallpaper/` 子目录，H.264 High / yuv420p / sRGB 8-bit，静音 MP4 |

### 输出位置

- 静帧前缀 `Krea2_turbo` → `ComfyUI-Shared/output/Krea2_turbo_XXXXX_.png`
- 视频前缀 `wallpaper/Krea2_H3_loop` → `ComfyUI-Shared/output/wallpaper/Krea2_H3_loop_XXXXX_.mp4`

## 实测性能与已知现象

- 在 RTX 5060 Laptop 8 GB 上的一次完整实测：总耗时 **8242.399 秒（2 小时 17 分 22.4 秒）**。其中 Krea-2 52 步采样约 1 小时 44 分；H3 阶段（加载、20 步采样、VAE 解码与编码）约 32 分 36 秒。不同硬件、驱动、显存分载状态会有差异。
- H3 输出固定保留解码后的全部 124 帧，**不要套用旧的固定裁尾帧数**。示例成片主体运动连续，但最后约 4 帧明显减速近乎静止后再回到首帧，循环点可能有轻微顿拍；这是采样结果特征，不是工作流执行错误。
- 若要发布自己生成的作品，请同时遵守各模型/LoRA 的许可与使用条款。

## 作者与致谢

- **工作流发布署名 / 整理与配置：M3**
- 底层 Krea-2 模板由 **Comfy-Org** 提供；原始模板说明与链接保留在工作流节点 `LoRA Trigger Words and Settings`、`Model Links`、`Note: Krea-2` 中。
- Krea-2、Qwen3-VL、MiniMax H3、极光旧梦（AURORAL Nostalgia）及其他 LoRA 的版权与署名归各自作者。详见 [CREDITS.md](CREDITS.md)。

> 本包仅包含工作流配置、文档与 M3 实跑预览，不包含或再分发任何第三方模型权重。除明确属于 M3 的工作流配置、文档与实跑预览外，第三方组件不因本包而改变其原有许可。
