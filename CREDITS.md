# 署名与第三方致谢

## 本发布包

- **工作流署名作者 / 发布者：M3**
- 署名范围：本发布版的工作流编排整理、参数与提示词配置、说明文档、以及 M3 实跑产生的预览图/预览视频。
- 版本：v2.0.1（2026-12-28）。本版只修改作者元数据与文档，不改变运行逻辑。

## 上游模板与运行环境

- **Comfy-Org / Krea-2 官方工作流模板**：本工作流的 Krea-2 子图（Text to Image）及节点 `LoRA Trigger Words and Settings`、`Model Links`、`Note: Krea-2` 源自 ComfyUI 的 Krea-2 官方模板。相关名称、链接与说明保留在工作流内，版权归原作者。
  - <https://huggingface.co/Comfy-Org/Krea-2>
  - <https://docs.comfy.org/tutorials/image/krea/krea-2>
- **ComfyUI**：本地推理引擎与前端，版权归 Comfy-Org / ComfyUI 贡献者。
  - <https://github.com/comfyanonymous/ComfyUI>
  - <https://www.comfy.org/>

## 第三方模型与 LoRA（不随本包分发）

以下资产仅以文件名在工作流中被引用，本发布包**不包含、不再分发**其权重；请从各自原始发布页获取并按原作者许可使用。

| 资产 | 用途 | 原始来源 / 说明 |
|---|---|---|
| Krea-2（`krea2_raw_bf16.safetensors`）及配套 `qwen3vl_4b_bf16.safetensors`、`qwen_image_vae.safetensors` | 静帧底模、文本编码、图像 VAE | Comfy-Org/Krea-2 官方仓库 |
| **AURORAL Nostalgia · 极光旧梦 v1.3**（`krea2_auroral_nostalgia_v1.3.safetensors`，完整 r128） | 电影感光影 LoRA，强度 0.6 | 作者 AURORAL793；官方免费发布：<https://github.com/AURORAL793/AURORAL-Nostalgia-v1.3/releases/tag/v1.3>（Hugging Face 镜像 `wangyunf/AURORAL-Nostalgia-v1.3`）；许可见其仓库 |
| `krea2_afterlight_v1.safetensors` | 氛围光感 LoRA，强度 0.25 | 第三方 Krea-2 LoRA，版权归原作者，请从原始模型页获取 |
| `krea2_cinematic_shot.safetensors` | 电影镜头 LoRA，强度 0.5 | 第三方 Krea-2 LoRA，版权归原作者，请从原始模型页获取 |
| **MiniMax H3 FL2VA**（`minimax_h3_fl2va_pruned_int8_convrot.safetensors`）及 `qwen3vl_32b_minimax_h3_int8_convrot.safetensors`、`minimax_h3_video_vae_fp16.safetensors` | H3 图生视频 / 首尾帧条件、文本编码、视频 VAE | Comfy-Org/MiniMax-H3 官方仓库：<https://huggingface.co/Comfy-Org/MiniMax-H3>；模型与权重版权归 MiniMax 及相应发布者 |
| Qwen3-VL 系列文本/多模态编码器 | 为 Krea-2 / H3 提供文本条件 | 归 Qwen / 阿里巴巴及相应发布者；以所用模型页面许可为准 |

## 说明

- 本包未声明对第三方模板、模型、LoRA 的所有权，也未替第三方授予额外许可。
- “M3” 署名不等于对第三方资产的再授权；如需公开再分发权重，请另行确认其各自许可证。
