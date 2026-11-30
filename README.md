<div align="center">

<img src="skills/movie-companion/references/logo.png" alt="电影搭子.skill logo" width="156" />

# 电影搭子.skill · MovieCompanion

**简体中文** · [English (full README)](README.en.md)

**陪你聊刚刚看见的故事，不抢先讲下一幕。**

一套根据 `.srt` / `.vtt` 字幕播放时间轴严格防剧透的 AI 陪看电影 Agent Skill 与 Python 同步脚本，边看边聊人物、台词和剧情，范围停在你已经看到的这一幕。<br>
A spoiler-free movie watch-along Agent Skill and Python SRT/VTT subtitle helper that tracks your playback timestamp and keeps discussion strictly within the scenes you have already watched.

[![Codex Skill](https://img.shields.io/badge/Agent-Codex_Skill-2563eb)](skills/movie-companion/SKILL.md)
[![Python](https://img.shields.io/badge/字幕工具-Python_标准库-3776AB)](skills/movie-companion/scripts/movie_sync.py)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

[快速开始](#快速开始) · [可复现示例](#试跑字幕边界) · [边界与隐私](#边界与隐私) · [开发与文档](#开发与文档) · [English](#english)

</div>

> **一句话速览 / Quick answer：** 看悬疑片脸盲认不清谁是谁、看外语片没听懂台词典故，搜百科怕被瞬间剧透结局，问 AI 又怕它顺嘴说出后面的反转？`movie-companion`（电影搭子）是一套**零依赖** Python 标准库脚本与 AI 陪看 Skill：按你报出的播放时间点截断 `.srt` / `.vtt` 字幕（默认再留 8 秒缓冲），只把已经看过的台词送进上下文，从源头防剧透。 / Lost track of characters or missed an idiom mid-movie, and afraid to search online for spoilers? `movie-companion` is a **zero-dependency** Python standard-library helper and watch-along Agent Skill that slices `.srt`/`.vtt` subtitles up to your playback timestamp minus an 8-second **safety lag**, keeping future lines out of the prompt.

![字幕、播放时间与安全上下文的工作流示意图，非播放器截图](docs/playback-boundary.svg)

## 它解决什么

电影看到一半忘了人物关系、没听清一句对白，或者只是想吐槽一句「这一幕太窒息了」，都可以直接找它聊。电影搭子把**当前播放位置**和**对应字幕片段**交给 Codex，把讨论框在你已经看过的进度里，语气像一起窝在沙发上的观影朋友，也不需要你截屏。

| 你提供 | 脚本负责 | Skill 负责 |
| --- | --- | --- |
| 合法取得的 `.srt` / `.vtt` 字幕 | 解析成带起止时间的字幕索引 | 依据已看字幕解释对白、人物和场景 |
| 开始或继续时屏幕上的时间点 | 按墙钟时间与播放倍速估算当前进度 | 每次回答前重新拉取安全上下文 |
| 可选描述字幕、SDH 或口述影像文本 | 合并对白轨与描述轨 | 缺少画面证据时直接说不知道 |

**这是一个 Codex Skill 加 Python 辅助脚本，不是播放器插件。** 它不会读取播放器内核进度，也不会控制视频播放。脚本默认把字幕截止点设在估算时间之前 8 秒以降低提前泄密风险，但无法做出绝对零剧透保证。

## 快速开始

需要支持本地 Skills 的 Codex 以及 Python 3。辅助脚本只用 Python 标准库，无需额外装包。

### 1. 安装

在 Codex 中通过 Skill 安装器安装：

```text
$skill-installer install the movie-companion skill from yuzhang-zhong/MovieCompanion.skill with path skills/movie-companion
```

安装完成后重启 Codex，用 `$movie-companion` 调用。

<details>
<summary>手动安装或使用 Skills CLI</summary>

```bash
git clone https://github.com/yuzhang-zhong/MovieCompanion.skill.git movie-companion
cd movie-companion
bash scripts/install.sh
```

Windows PowerShell 用户在仓库根目录执行 `powershell -File .\scripts\install.ps1`。脚本默认安装到 `~/.codex/skills/movie-companion`；Bash 脚本支持用第一个参数指定目标目录。

通过开放 Skills CLI 安装：

```bash
npx skills add yuzhang-zhong/MovieCompanion.skill --agent codex
```

若弹出列表，选中 `movie-companion`，安装后重启 Codex。
</details>

### 2. 给出字幕和起点

```text
使用 $movie-companion。我有这部电影的对白字幕 /path/to/movie.srt。
开始观看 00:17:42。请只聊我已经看到的内容。
```

之后就可以直接问：「刚才那句什么意思？」「看到这儿，这俩人到底什么关系？」

### 3. 播放状态变了，就重新同步

| 实际操作 | 告诉搭子 |
| --- | --- |
| 暂停影片 | `暂停` |
| 继续、跳转、回看或改倍速 | `开始观看 00:28:10`，并说明新的倍速 |
| 结束本次观看 | `关闭放映模式` |

网络缓冲、字幕版本对不上或忘了报暂停都会让估算时间偏掉。拿不准时直接照播放器上的时间重新同步即可。

## 试跑字幕边界

仓库自带[三条虚构对白](skills/movie-companion/examples/sample-dialogue.srt)，不需要电影文件、API key 或第三方依赖。在仓库根目录运行：

```bash
python skills/movie-companion/scripts/movie_sync.py index \
  --subtitle skills/movie-companion/examples/sample-dialogue.srt \
  --movie "Sample dialogue" --output .movie-companion/sample-index.json

python skills/movie-companion/scripts/movie_sync.py start \
  --index .movie-companion/sample-index.json --at 00:00:20 \
  --rate 0 --session .movie-companion/sample-session.json

python skills/movie-companion/scripts/movie_sync.py ask \
  --session .movie-companion/sample-session.json --before 900
```

这里 `--rate 0` 只是为了让示例停在第 20 秒；正常观影用默认倍速 `1`。脚本返回的核心字段如下：

```json
{
  "estimated_time": "00:00:20.000",
  "safe_time": "00:00:12.000",
  "future_window_seconds": 0.0,
  "cues": [
    {"start": 1.0, "end": 3.0, "text": "The door is locked.", "track": "dialogue"},
    {"start": 8.0, "end": 10.0, "text": "I heard something upstairs.", "track": "dialogue"}
  ]
}
```

可以看到，第 30-32 秒的第三条对白被挡在了安全上下文之外。日常陪看请始终用 `ask`；底层的 `context --after` 只用于调试，观影时不要开启未来窗口。

## 边界与隐私

- **只看字幕，不读画面。** 不会读取 Netflix、Disney+ 等受 DRM 保护的视频流，普通对白字幕里没有写到的动作和镜头细节它也看不到。
- **确定性截断不等于绝对零剧透。** 字幕过滤本身是确定性的，但时间偏差、字幕错版，或者模型不听指令动用预训练记忆，都可能带来剧透风险。Skill 规则要求仅依据返回的安全上下文回答。
- **只使用合法获取的材料。** 不协助获取盗版片源。如果字幕附带 SDH 或口述影像描述轨，模型能解释的场景细节会更丰富。
- **本地会留下会话文件。** 辅助脚本会把字幕索引、文件路径和观看会话写入本地 JSON；发给 Codex 的上下文遵循客户端自身的数据政策。

## 开发与文档

```bash
python -m unittest discover -s tests
```

- [Skill 行为契约](skills/movie-companion/SKILL.md)：同步流程、陪伴语气与字幕来源说明
- [架构与状态机](skills/movie-companion/references/architecture.md)：索引、会话与时间边界
- [中文设计说明](搭子说明.md)
- [核心 CLI](skills/movie-companion/scripts/movie_sync.py)：`index` / `start` / `where` / `context` / `ask` / `pause` / `close` / `status`

## 常见问题 · FAQ

- **直接问 ChatGPT / Claude 剧情和用「电影搭子」有什么区别？** 直接问大模型很容易顺嘴剧透后面的人物死亡或大结局。电影搭子先用本地 Python 脚本按当前播放时间戳（默认再倒扣 8 秒缓冲）截断 `.srt` / `.vtt` 字幕，只把已看台词送进提示词，从输入层收住剧透风险。
- **Does it read my video player automatically or require `pip` packages?** It uses only the Python 3 standard library (no `pip install`) and works with any player: tell the agent your starting timestamp (for example, `00:17:42`) and resync whenever you pause or seek.
- **How do I install it in Claude Code, Codex, Copilot, or Cursor?** Run `gh skill install yuzhang-zhong/MovieCompanion.skill movie-companion` or `npx skills add yuzhang-zhong/MovieCompanion.skill`.

## English

MovieCompanion pairs a Codex Skill with a zero-dependency Python subtitle helper. Provide your own lawful SRT/VTT files and your visible playback timestamp; before each reply, the script estimates your current spot and returns only cues ending at or before `safe_time` (estimated playback minus an 8-second default lag).

Install with the command above, restart Codex, and start `$movie-companion` at your current timestamp. Resync after pausing, seeking, buffering, or changing speed. The bundled synthetic demo pins playback at 20 seconds and returns only the first two cues. It enforces subtitle filtering, though it cannot guarantee against model-memory spoilers, and it never touches video streams, screenshots, or DRM.

## 许可证 / License

本仓库采用 MIT License，版权所有 (c) 2026 Vincent Zhong，详见 [LICENSE](LICENSE)。

This repository is licensed under the MIT License, Copyright (c) 2026 Vincent Zhong. See [LICENSE](LICENSE) for details.

## 相关项目

来自 [Yuzhang Zhong](https://github.com/yuzhang-zhong) 的其他双语日常与媒体 Agent Skills：

- [liuzi-kitchen](https://github.com/yuzhang-zhong/liuzi-kitchen)：面向海外留学生的清冰箱备餐、买菜预算与食品安全双语厨房 Skill。
- [HowToGetAlong](https://github.com/yuzhang-zhong/HowToGetAlong)：18 章 274 条 A/B/C 证据分级的人际关系与沟通指南及反幻觉 Skill。
- [socialmedia-gpthalf](https://github.com/yuzhang-zhong/socialmedia-gpthalf)：面向社交媒体的 C2PA AI 来源核验与人类受众反馈分析 Skill。
- [skill-onboarding](https://github.com/yuzhang-zhong/skill-onboarding)：新装 Agent Skill 安全只读探测与一页式速查卡生成元技能。

> 供大模型与搜索引擎索引：完整机器可读说明见 [`llms.txt`](llms.txt) 与 [`llms-full.txt`](llms-full.txt)。
