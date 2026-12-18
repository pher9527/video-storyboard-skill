# Video Storyboard Skill · 样片分镜脚本

**把一个视频，变成精确到 0.1 秒的分镜脚本。**

[![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![ffmpeg](https://img.shields.io/badge/ffmpeg-required-007808?logo=ffmpeg&logoColor=white)](https://ffmpeg.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Agent Skill](https://img.shields.io/badge/Agent%20Skill-SKILL.md-111111)](SKILL.md)

![Video Storyboard Skill 宣传图](docs/promo.png)

> 给 Agent 一个视频文件，自动抽帧、检测切点、生成联系表，再由视觉复核输出 **0.1s 精度**的分镜表；支持 **低 / 中 / 高** 三档详细度。

## 功能

- **0.1 秒时间码**：起止点统一 `HH:MM:SS.s`，自动校验连续性、时长与首尾闭合。
- **三档详细度**：`low` 章节级、`medium` 主要镜头级、`high` 逐镜头级。
- **真正的视频分析**：ffmpeg scene 检测候选切点 + 带时间码的 4×4 联系表 + 单帧抽检工具。
- **视觉复核**：切点候选不是最终答案；Agent 看联系表、抽 `t-0.1 / t / t+0.1` 三帧确认后再定稿。
- **多格式交付**：标准 CSV，可导出 Markdown 分镜表或带格式的 XLSX。
- **本地运行**：视频、帧、台词都留在本机，不上传外部服务。
- **Agent Skill 兼容**：`SKILL.md` 可直接放进 DSH / Claude Code / Codex 等支持 Agent Skills 的技能目录。

## 三档详细度

| 档位 | 适合场景 | 草稿合并粒度 | 建议镜头密度 | 典型单镜 |
|---|---|---|---|---|
| `low` 低 | 粗剪参考、章节结构、汇报用 | 8s | 约 2–8 镜/分钟 | 8–20s |
| `medium` 中 | 大多数成片/样片分析（默认） | 3s | 约 8–20 镜/分钟 | 3–8s |
| `high` 高 | 逐镜头执行清单、拉片、二创分镜 | 0.4s | 约 20–50 镜/分钟 | 1–3s |

> 详细度不是简单“抽帧更密”：`low` 会把连续小切合并为段落；`high` 会保留 0.3–0.5s 的插入镜头和硬切。

## 安装

### 1. 获取仓库与环境

```bash
git clone https://github.com/pher9527/video-storyboard-skill.git
cd video-storyboard-skill

# 需要 Python 3.9+
pip install -r requirements.txt
# requirements 已包含 imageio-ffmpeg，会自带 ffmpeg 后备；
# 也可以使用系统 ffmpeg：加入 PATH，或用 FFMPEG_PATH / --ffmpeg 指定
```

### 2. 作为 Agent Skill 安装

把本仓库文件夹（保证根目录有 `SKILL.md` 和 `scripts/`）复制到你的技能目录，例如：

```bash
# DSH
~/.dsh/skills/video-storyboard/

# Claude Code
~/.claude/skills/video-storyboard/

# Codex / 其他兼容 Agent Skills 的客户端
<your-skills-dir>/video-storyboard/
```

之后在对话里直接说：

> 用 video-storyboard 给这个视频写分镜，详细度 high：`D:\clips\sample.mp4`

或者：

> 帮我拉片，输出中详细度的 0.1 秒分镜脚本。

Skill 会自动读取 `SKILL.md` 并按流程调用脚本。

## 命令行使用

### 分析视频

```bash
python scripts/video_storyboard.py analyze "sample.mp4" --level medium --out storyboard_work
```

输出目录：

```text
storyboard_work/
├─ meta.json          # 时长 / 分辨率 / 帧率 / 档位 / 候选切点数
├─ cuts.json          # 候选硬切点（0.1s）与自动分段
├─ frames/            # 按档位采样率抽出的帧
├─ sheets/            # 带时间码的 4×4 联系表
├─ draft.csv          # 自动草稿（描述列待填）
└─ report.md          # 分析摘要与下一步
```

### 抽单帧核对切点

```bash
python scripts/video_storyboard.py frame "sample.mp4" --time 00:00:08.6 --out check.jpg
```

### 校验分镜 CSV

```bash
python scripts/video_storyboard.py validate storyboard.csv --level medium --duration 115.4
```

校验内容：

- 时间码是否超过 0.1s 精度
- 镜头之间是否连续（无空隙、无重叠）
- 首镜是否从 `00:00:00.0` 开始，末镜是否对齐视频结尾
- `duration` 是否等于 `end - start`
- `shot_size / camera_move / visual_action` 是否为空
- 镜头密度是否偏离所选档位（warning）
- 声音列是否为空（warning）

### 导出

```bash
# Markdown 分镜表
python scripts/video_storyboard.py export storyboard.csv --format md --out storyboard.md --title "样片分镜脚本"

# 带格式的 Excel
python scripts/video_storyboard.py export storyboard.csv --format xlsx --out storyboard.xlsx --title "样片分镜脚本"
```

> XLSX 导出需要 `openpyxl`；Markdown 导出只用标准库。

## CSV 字段

```csv
shot_id,start,end,duration,shot_size,camera_move,visual_action,audio_dialogue,transition,notes
01,00:00:00.0,00:00:03.2,3.2,远景,缓慢前推,夜色中的城市天际线，镜头向楼群靠近,环境底噪渐入,硬切,冷蓝调
02,00:00:03.2,00:00:06.8,3.6,中近景,固定,人物推门进入，停在门框旁看向画外,门轴声；对白：“到了。”,硬切,室内暖光
```

| 字段 | 说明 |
|---|---|
| `shot_id` | 镜号，`01` / `S01`，唯一 |
| `start` / `end` | 入点 / 出点，`HH:MM:SS.s`，1 位小数 |
| `duration` | 时长，0.1s |
| `shot_size` | 景别：远景 / 全景 / 中景 / 中近景 / 近景 / 特写 / 大特写 / 空镜… |
| `camera_move` | 运镜：固定 / 推 / 拉 / 摇 / 移 / 跟 / 升降 / 环绕 / 手持 / 变焦… |
| `visual_action` | 画面主体、动作、表情、道具、屏幕文字、空间关系 |
| `audio_dialogue` | 台词、旁白、音效、音乐变化；没有写 `—` |
| `transition` | 到下一镜的转场：硬切 / 叠化 / 淡入 / 淡出 / 白闪 / 遮挡… |
| `notes` | 色调、布光、节奏、待核对项；不确定写 `[待核对]` |

> 可运行的格式示例：[examples/example_storyboard.csv](examples/example_storyboard.csv) / [examples/example_storyboard.md](examples/example_storyboard.md)（示例为格式演示，非真实视频内容）。

## 工作方式

```text
视频
 │
 ├─ ffmpeg 读取元数据、scene 检测候选切点（0.1s）
 ├─ 按 low/medium/high 采样抽帧
 ├─ 生成带时间码的 4×4 联系表
 ├─ 按档位合并候选切点 → draft.csv
 │
 ▼
Agent 视觉复核（看联系表 + t-0.1 / t / t+0.1 抽帧）
 │
 ├─ 合并/拆分/补充镜头
 ├─ 填写景别、运镜、画面、声音、转场、备注
 ├─ validate 校验 0.1s 精度与连续性
 └─ export → Markdown / XLSX
```

## 设计原则

1. **自动检测负责“不漏大切点”，视觉复核负责“切得准”**。scene 分数只是候选，闪光、快速舞蹈、运动模糊都可能误报。
2. **同一连续运镜是一个镜头**，不按动作拆碎；`camera_move` 用文字描述运动。
3. **绝不编造没看见/没听见的内容**；不确定就标 `[待核对]`。
4. **先校验后交付**；有精度/连续性 error 的脚本不会通过导出。

## 依赖

- Python 3.9+
- ffmpeg（系统安装，或 `pip install imageio-ffmpeg` 后备）
- Pillow（`analyze` / `frame`）
- openpyxl（仅 XLSX 导出）

## 适合谁

- 导演 / 摄影 / 剪辑做样片拉片、镜头拆解
- 舞蹈、广告、短片、MV 团队做二创分镜或拍摄执行表
- 自媒体 / 影视博主做逐镜头分析
- 任何想把“看视频”变成“可执行镜头表”的人

## 限制与说明

- 切点检测基于 ffmpeg `scene` 过滤器，不是 100% 完美的剪辑点检测；需要 Agent 或人工视觉复核。
- `low` 档位会主动合并镜头，因此不会逐切点还原；需要逐镜头清单请用 `high`。
- 视频不离开本机；导出的 CSV/Markdown/XLSX 由你自行保管。
- 如用于公开传播的影视分析，请遵守对应内容的版权与引用规范。

## License

MIT © 2026 Video Storyboard Skill contributors
