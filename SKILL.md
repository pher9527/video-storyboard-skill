---
name: video-storyboard
description: 从样片/视频生成精确到 0.1 秒的分镜脚本，支持低/中/高三档详细度。Use when the user gives a video and asks for 分镜脚本、镜头脚本、分镜表、拉片、样片分析、shot list、storyboard、scene breakdown, or wants cuts and camera coverage extracted from a sample video.
---

# Video Storyboard · 样片分镜脚本

把一个视频变成可执行的 **0.1 秒精度分镜脚本**。默认输出中文，支持 `low / medium / high` 三档详细度；所有分析都在本地完成，不上传视频。

## 输入

- 视频文件路径（必填）：本地样片、成片、舞蹈视频、广告片、短片均可。
- 详细度（可选）：`low`（低）/ `medium`（中）/ `high`（高）。未指定时用 **medium**。
- 输出格式（可选）：默认 Markdown；需要 Excel 时额外导出 XLSX。

如果用户没有给视频路径，先问路径；如果路径含空格，命令和文件名都要加引号。

## 核心规则

1. **时间码只用 0.1 秒精度**：格式 `HH:MM:SS.s`，例如 `00:00:08.6`。起止点都保留 1 位小数，不允许 `00:00:08.63`。
2. **时间轴必须闭合**：第一镜从 `00:00:00.0` 开始，最后一镜结束于视频末尾（按 0.1s 取整）；镜头之间不允许空隙或重叠。
3. **只写看得见的内容**：画面动作、景别、运镜、转场都必须来自抽帧/联系表；听不到或无法确认的声音写 `—` 或 `[待核对]`，不要编造台词或音乐信息。
4. **一个镜头 = 一段连续画面**：同一条连续运镜（推、拉、横移、摇、跟、环绕等）算一个镜头，用文字描述运动，不按每个动作拆成多镜。真正的新镜头来自硬切、叠化、淡入淡出、白闪、遮挡转场等。
5. **检测到的切点只是候选**：`analyze` 产出的 `cuts.json` / `draft.csv` 是起点，不是最终脚本。必须看联系表并抽帧核对边界，再决定保留、合并或补充切点。
6. **先校验再导出**：最终 CSV 必须通过 `validate`（0 errors）；有镜头密度 warning 时，根据用户选择的详细度判断是否合并/拆分。

## 详细度规则

| 档位 | 定位 | 采样/草稿合并 | 建议密度 | 处理规则 |
|---|---|---|---|---|
| `low` 低 | 章节/段落级 | 0.5 fps / 8s | 约 2–8 镜/分钟 | 只保留关键镜头和段落转折；连续小切合并成段；单镜通常 8–20s。 |
| `medium` 中 | 默认，主要镜头级 | 1 fps / 3s | 约 8–20 镜/分钟 | 每个主要机位/场景保留一镜；合并 0.5s 以下的碎片、闪切；单镜通常 3–8s。 |
| `high` 高 | 逐镜头级 | 2 fps / 0.4s | 约 20–50 镜/分钟 | 每个硬切、插入镜头、重要动作节点都保留；0.3–0.5s 的插入镜头也保留；单镜通常 1–3s。 |

档位是指导，不是硬性上限：舞蹈快剪、动作片可以更密；访谈、长镜头可以更疏。无论如何，时间码精度、连续性和“只写看见的内容”优先。

## 工作流

以下命令以仓库根目录为当前目录。Windows 用 `python`，macOS/Linux 用 `python3`；DSH 环境使用内置 Python。`ffmpeg` 需在 PATH 中，或设置环境变量 `FFMPEG_PATH`，或用 `--ffmpeg` 指定路径。

### 1. 分析视频

```bash
python scripts/video_storyboard.py analyze "样片.mp4" --level medium --out storyboard_work
```

产出：

- `storyboard_work/meta.json`：时长、分辨率、帧率、档位。
- `storyboard_work/cuts.json`：scene 检测的候选硬切点（已四舍五入到 0.1s）。
- `storyboard_work/frames/`：按采样率抽出的帧。
- `storyboard_work/sheets/sheet_XX.jpg`：带时间码的联系表（4×4 网格）。
- `storyboard_work/draft.csv`：按候选切点自动分段的草稿（描述列留空）。
- `storyboard_work/report.md`：本次分析摘要。

先读 `report.md` 和 `cuts.json`，再逐张查看联系表。视频很长时用 `--max-frames` 控制采样帧数。

### 2. 核对切点

对每个候选切点，或对画面中你怀疑有切点/转场的位置，抽 `t-0.1 / t / t+0.1` 三帧确认：

```bash
python scripts/video_storyboard.py frame "样片.mp4" --time 00:00:08.6 --out storyboard_work/check_8_6.jpg
```

判断标准：

- **硬切**：相邻帧主体、机位、背景或光线突然变化，取后一帧/前一帧的时间交界，四舍五入到 0.1s。
- **渐隐/叠化/白闪**：用“变化开始/结束”的 0.1s 边界，转场写入 `transition` 一列。
- **连续运镜**：即使画面变化很大，只要没有剪辑点，仍是一镜；在 `camera_move` 描述运动。
- **极短闪切**：`low/medium` 可并入相邻镜头；`high` 若构成独立画面/节奏点则单列，否则在 `notes` 说明。

### 3. 建立最终时间轴

从 `draft.csv` 复制一份 `storyboard.csv`，按核对结果增删/合并镜头。必要时可手工创建 CSV，但列名必须保持：

```text
shot_id,start,end,duration,shot_size,camera_move,visual_action,audio_dialogue,transition,notes
```

字段要求：

- `shot_id`：`01`、`02`… 或 `S01`；唯一。
- `start` / `end`：`HH:MM:SS.s`，1 位小数。
- `duration`：`end - start`，1 位小数。
- `shot_size`：远景 / 全景 / 中景 / 中近景 / 近景 / 特写 / 大特写 / 插入镜头 / 空镜等。
- `camera_move`：固定 / 推 / 拉 / 摇（左/右/上/下）/ 移（左/右/前/后）/ 跟 / 升降 / 环绕 / 手持 / 变焦，可加“慢、微、快速、由…到…”。
- `visual_action`：主体、动作、表情、道具、服装、屏幕文字、空间关系。写具体动词，不写空话。
- `audio_dialogue`：台词、旁白、音效、音乐变化；没有就写 `—`。
- `transition`：到下一镜的转场：硬切 / 叠化 / 淡入 / 淡出 / 白闪 / 遮挡 / 匹配剪辑等。
- `notes`：布光/色调/节奏/史料/待核对项；没有写 `—`。不确定的信息用 `[待核对]` 标记。

### 4. 校验

```bash
python scripts/video_storyboard.py validate storyboard.csv --level medium --duration 115.4
```

`--duration` 填 `meta.json` 中的时长（秒）。校验会检查：

- 时间码是否超过 0.1s 精度（error）
- 镜头是否连续、无空隙/重叠（error）
- 第一镜是否从 0.0s 开始、最后一镜是否结束在视频末尾（error）
- `duration` 是否等于 `end-start`（error）
- `shot_size / camera_move / visual_action` 是否为空（error）
- 镜头密度是否在档位建议区间（warning，仅提示）
- 是否需要 `audio_dialogue`（warning）

有 error 必须修正；warning 可接受，但要判断是否符合档位意图。

### 5. 导出

```bash
python scripts/video_storyboard.py export storyboard.csv --format md --out storyboard.md --title "样片分镜脚本"
```

需要 Excel 时：

```bash
python scripts/video_storyboard.py export storyboard.csv --format xlsx --out storyboard.xlsx --title "样片分镜脚本"
```

`xlsx` 导出需要 `openpyxl`；`md` 导出只需要 Python 标准库（`analyze` 仍需 Pillow）。导出会自动再跑一次校验，有 error 会拒绝导出。

### 6. 交付

向用户说明：

- 使用的详细度与镜头数、总时长；
- Markdown / CSV / XLSX 文件路径；
- 哪些切点是高置信、哪些是 `[待核对]`；
- 如果镜头密度偏离建议区间，说明为什么（例如快剪/访谈/长镜头）。

默认交付 Markdown 表格；用户明确要表格/Excel 时再交 XLSX。不要在没有校验通过时声称“精确完成”。

## 输出示例

| 镜号 | 入点 | 出点 | 时长 | 景别 | 运镜 | 画面 / 动作 | 声音 / 台词 | 转场 | 备注 |
|---|---|---|---|---|---|---|---|---|---|
| 01 | 00:00:00.0 | 00:00:03.2 | 3.2 | 远景 | 缓慢前推 | 夜色中的城市天际线，镜头向楼群靠近 | 环境底噪渐入 | 硬切 | 冷蓝调 |
| 02 | 00:00:03.2 | 00:00:06.8 | 3.6 | 中近景 | 固定 | 人物推门进入，停在门框旁看向画外 | 门轴声；对白：“到了。” | 硬切 | 室内暖光 |

以上为格式示例，实际内容必须来自视频画面。

## 注意事项

- 联系表标签使用 `HH:MM:SS.s`；`frames/` 中的文件名也带时间，便于回查。
- 抽帧时间戳是四舍五入到 0.1s 的近似采样，**切点以 `cuts.json` + 逐帧核对为准**。
- 自动切点检测基于 ffmpeg scene 分数，舞蹈快剪/闪光/大面积运动可能产生误报或漏报；必须人工（视觉）复核。
- 视频很长（>5 分钟）时，先提高 `--max-frames` 或分段处理，避免联系表过密。
- `analyze` 不修改原视频；全部产物写入 `--out` 目录。
- 不把视频、帧或台词发送到外部服务；除非用户明确要求，且遵守其隐私/版权要求。
- 输出语言跟随用户；默认中文。台词、屏幕文字按原语言记录，必要时在 `notes` 翻译。
- 如果只需要“粗剪参考”，优先 `low`；需要镜头级执行清单，用 `high`；不确定时用 `medium`。

## 依赖

- Python 3.9+
- ffmpeg（PATH / `FFMPEG_PATH` / `--ffmpeg`；`pip install imageio-ffmpeg` 可作为后备）
- Pillow（联系表与抽帧缩略图）
- openpyxl（仅 XLSX 导出需要）
