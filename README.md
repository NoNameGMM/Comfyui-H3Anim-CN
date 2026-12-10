# H3Anim for ComfyUI（中文版）

H3Anim 是一个 ComfyUI 自定义节点，用 MiniMax H3 生成短角色动画，并把结果转换成**带透明通道、对齐稳定**的序列帧，以及可直接用于游戏的精灵图集。

视频生成、抠像、选帧、稳定对齐、预览与导出全部集成在同一个节点界面 **H3Anim 单节点工作室** 中。本分支界面已完成中文化：下拉框显示中文，但配置内部仍保存英文键，旧工作流可以直接打开。

## 功能特性

- 以角色参考图生成视频（Ref2VA），或用首帧/尾帧做图生视频（FL2VA），首帧=末帧可强制首尾循环。
- 内置 51 条动画预设（50 条动作模板 + 1 条自定义占位）：八向行走 / 八向奔跑 / 四向待机 / 四向战斗 / 互动动作 / 视觉小说表情，另有 6 种画风、4 种背景，也可手写提示词。
- 三种抠像方式：外部遮罩、可选的 AI 抠像模型（如 BiRefNet）、颜色键控；可调键控容差、边缘柔和度、溢色 / 光晕抑制、Alpha 腐蚀 / 膨胀。
- 工作室里挑选、排序、复制、微调逐帧偏移，实时预览播放。
- 自动稳定：脚底基线 + 躯干中心，或包围盒 + 躯干中心；可统一角色身高、指定方形单元与列数。
- 导出单帧 PNG、精灵图集 PNG、图集 JSON，并自动维护合并的动画清单。
- 生成历史保存在磁盘，最多保留最近 12 条，可随时重新载入继续编辑（读取时不占显存）。

## 界面概览

| 标签页 | 主要功能 |
| --- | --- |
| **生成** | 模型 / LoRA、动画预设、画风与背景注入、提示词、尺寸、时长、步数、采样器、稀疏注意力、种子 |
| **抠像** | AI 抠像模型、键控模式、自定义颜色、边缘与 Alpha 细化；可对已缓存视频重新抠像而无需重新生成 |
| **工作室** | 播放器（循环序列 / 乒乓 / 循环全部）、原始逐帧选择、序列排序与偏移微调、接缝混合 |
| **导出** | 稳定锚点、留白 / 单元尺寸 / 列数、输出根目录、是否导出单帧、是否覆盖同名文件 |
| **历史** | 最近生成的缩略图列表，可载入或删除 |

## 环境要求

- 可正常运行的 ComfyUI，且带原生 MiniMax H3 支持：参考图生视频需要 `MiniMaxH3ReferenceToVideo`，图生视频还需要 `MiniMaxH3ImageToVideo`。
- 已安装兼容的 MiniMax H3 模型文件：
  - 扩散模型放在 `ComfyUI/models/diffusion_models/`（或旧的 `models/unet/`）
  - 文本编码器放在 `ComfyUI/models/text_encoders/`
  - 视频 VAE 放在 `ComfyUI/models/vae/`
- 可选：安装 `ComfyUI-GGUF` 后，`.gguf` 量化的扩散模型 / 文本编码器也能直接在下拉里选择。
- 可选：LoRA 文件放在 `ComfyUI/models/loras/`。
- 可选：AI 抠像模型（放在 `ComfyUI/models/background_removal/`）。只用颜色键控或外部遮罩时不需要。

模型文件请自行安装，并遵守模型发布方的许可与使用条款。本节点不附带任何模型权重。

## 安装

把仓库克隆到 ComfyUI 的 `custom_nodes` 目录：

```bash
cd ComfyUI/custom_nodes
git clone https://github.com/NoNameGMM/Comfyui-H3Anim-CN.git
```

安装后重启 ComfyUI。节点本身不需要额外安装 Python 包，它只调用 ComfyUI 自带节点和已安装依赖；如果环境里有 OpenCV，抠像会自动使用更精确的边界连通判断。

重启后节点位于 **H3Anim** 分类下，显示名为 **H3Anim 单节点工作室**（内部类名 `H3AnimOneNode`）。

## 使用步骤

1. 启动 ComfyUI，添加 **H3Anim 单节点工作室** 节点。
2. 在 **生成** 页选择 H3 扩散模型、文本编码器和视频 VAE。
3. 选择 **参考图生视频** 并接最多三张角色参考图，或选择 **首帧生视频** 并接首帧（尾帧可选）。
4. 选择分类与动画预设、画风、背景，或直接在「合成提示词」里手写。按需设置尺寸、时长、步数、采样器与种子。
5. 点击 **生成**。节点会生成并解码视频，然后把帧交给工作室。
6. 在 **抠像** 页选择遮罩 / AI 抠像 / 颜色键控，并微调边缘与 Alpha 参数。调好后可点「对缓存片段重新抠像」，不会重新跑 H3。
7. 在 **工作室** 页预览原始帧，挑选用于动画的帧、调整偏移，设置帧率与图集布局。
8. 在 **导出** 页填写资源名与动作名，导出所需文件。默认输出到：

   ```text
   ComfyUI/output/H3Anim/<资源名>/
   ```

9. 需要重做或换动作时，在 **历史** 页载入最近的生成结果继续编辑。

## 输入与输出

可选输入：

| 输入 | 用途 |
| --- | --- |
| `ref_image_1`–`ref_image_3` | 参考图生视频用的角色 / 参考图 |
| `first_frame` | 首帧生视频的起始图 |
| `last_frame` | 首帧生视频的可选结束图 |
| `external_mask` | 用于透明度的外部遮罩，优先于所选键控 / AI 抠像方式 |

节点输出：

| 输出 | 内容 |
| --- | --- |
| `frames_rgba` | 对齐后的带 Alpha 序列帧 |
| `alpha_mask` | 对齐序列帧的 Alpha 遮罩 |
| `sprite_sheet` | 打包好的精灵图集 |
| `loop_video` | 由所选帧合成的预览视频 |
| `atlas_json` | 图集元数据（JSON 字符串） |
| `raw_frames` | 抠像与工作室编辑之前的解码帧 |

## 导出文件

导出页默认写出精灵图集 PNG、图集 JSON，并更新合并清单 `<资源名>_animations.json`。清单格式与 [`Animationstest/mina_animations.json`](Animationstest/mina_animations.json) 一致。也可以额外导出对齐后的单帧 PNG，或生成一份左右镜像的动作副本。

典型输出结构：

```text
ComfyUI/output/H3Anim/<资源名>/
├─ <资源名>_<动作>_sheet.png      # 精灵图集
├─ <资源名>_<动作>_atlas.json     # 图集元数据
└─ <资源名>_animations.json       # 合并清单（索引该资源下所有动作）
```

图集 JSON 的 `meta` 记录帧率、帧数、行列数、单元尺寸、稳定模式等；`frames` 为每帧的矩形、来源帧、偏移与锚点（脚底基线模式下 `pivot.y = 1.0`）。镜像导出时动作名里的方向会自动互换（如 `walk_right` → `walk_left`）。

## 示例素材

`Animationstest/` 里是一套 Mina 测试动画：精灵图集、每个动作的图集 JSON、合并清单以及 `test.mp4`。它们只用于展示导出格式，运行节点并不需要这些文件。

- [观看示例视频](Animationstest/test.mp4)
- [浏览示例图集与清单](Animationstest/)
- [查看合并清单](Animationstest/mina_animations.json)

![Mina 挥手图集](Animationstest/mina_wave_sheet.png)

## 附加工具

### 演示页 `index.html`

仓库根目录的 `index.html` 是一个独立的动画预览 / 展示页（Afterglow 主题），会读取 Mina 的图集来播放走路、待机、互动等动作。

该页面按相对路径从 `Animationstest/` 读取图集，直接在仓库根目录双击 `index.html` 即可打开；若用静态服务器，请把仓库根目录作为站点根目录。如果你把 `index.html` 移动到 `Animationstest/` 目录里，把脚本开头的 `SHEET_DIR` 改成 `""` 即可。

### 八方向合成脚本 `Converter.py`

把同一动作的 8 个方向图集合成为一个 360° 旋转的 GIF 与 WebP（需要 Pillow 和 numpy，ComfyUI 环境已自带）。默认输入目录是脚本所在目录，所以通常要显式指定 `--input`：

```bash
python Converter.py --input path/to/8dir_export --output path/to/8dir_export/mina_spin.gif --fps 12 --scale 1.0 --spin-frames 0
```

注意：脚本按文件名里的方向关键字抢占 8 个槽位，目录里最好只放同一组 8 张图集。示例目录 `Animationstest/` 混有 walk / idle / 表情等多套动画，直接指过去会出现不同动作被混剪（先被扫描到的会占住槽位）。

| 参数 | 说明 |
| --- | --- |
| `--input` | 含 `*_atlas.json` 与对应图集的目录 |
| `--output` | 输出文件路径（默认 `<前缀>_walk_8dir_spin.gif`，同时生成同名 `.webp`） |
| `--fps` | 覆盖图集里的帧率 |
| `--scale` | 整体缩放倍数，`0.5` 为半尺寸 |
| `--spin-frames` | `0` = 每个方向播完整走一圈；`N` = 每 N 帧换一个方向 |
| `--loop` | GIF 循环次数，`0` 为无限循环 |

方向靠文件名识别（`forward` / `_s`、`forward_right` / `_se`……），缺失方向会提示并跳过。

### 自定义预设 `presets.json`

`presets.json` 分三部分：`styles`（画风注入）、`backdrops`（背景注入）、`animations`（动画模板）。每个动画条目包含 `category`、`tag_words`、`tag_compass`、`duration_sec`、`cyclic`、`template`、`label`（界面显示名，可省略）。

模板里可用的占位符：`{SUBJECT_TAG}`、`{STYLE_LINE}`、`{DESC_STYLE}`、`{BACKDROP}`、`{LOOP_RULE}`。改完后在生成页点 **🔄 重载预设** 即可生效，无需重启。`label` 只是显示名，`key` 一旦改动会让旧工作流找不到对应预设。

## 常见问题

- **模型下拉框是空的**：确认模型放在正确的 ComfyUI 模型目录，然后重启 ComfyUI。
- **提示缺少 MiniMax H3 节点**：把 ComfyUI 更新到包含原生 MiniMax H3 节点的版本。
- **界面还是英文**：浏览器强制刷新（`Ctrl+F5`）；若刚更新过 Python 文件，需要重启 ComfyUI。
- **预设下拉里还是旧名称**：点生成页的 **🔄 重载预设**（`presets.json` 是每次请求实时读取的）。
- **抠不出透明背景或边缘很脏**：换一种键控颜色 / 背景，接入外部遮罩，或选择已安装的 AI 抠像模型并适当调整容差与溢色抑制。
- **生成太慢或显存不足**：降低输出分辨率或时长，或调整采样步数与稀疏注意力参数。

## 许可证

Apache-2.0，详见 [`LICENSE`](LICENSE)。

本项目是 [Ercelcan/Comfyui-H3Anim](https://github.com/Ercelcan/Comfyui-H3Anim) 的中文分支，界面与文档在此基础上做了本地化。
