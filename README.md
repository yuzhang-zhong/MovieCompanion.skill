<div align="center">

<img src="skills/movie-companion/references/logo.png" alt="电影搭子.skill logo" width="156" />

# 电影搭子.skill · MovieCompanion

**陪你聊刚刚看见的故事，不抢先讲下一幕。**

**简体中文** · [English](README.en.md)

[![Codex Skill](https://img.shields.io/badge/Agent-Codex_Skill-2563eb)](skills/movie-companion/SKILL.md)
[![Python](https://img.shields.io/badge/字幕工具-Python_标准库-3776AB)](skills/movie-companion/scripts/movie_sync.py)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

[快速开始](#快速开始) · [边界与隐私](#边界与隐私) · [开发与试跑](#开发与试跑)

</div>

一个人看电影看到一半，遇到「看悬疑片脸盲问AI怕剧透」、没听清一句对白里的典故，或者单纯想吐槽一句「这一幕太窒息了」，去搜百科容易被瞬间剧透结局，直接问 AI 又怕它顺嘴聊出后面的反转。

电影搭子是一个防剧透 AI 陪看电影的观影朋友。你把合法取得的 SRT（`.srt`）或 VTT（`.vtt`）字幕交给它，顺手同步一下屏幕上的播放时间；每次聊天前，配套的本地脚本会根据经过的时间和播放倍速估算进度，按默认 8秒缓冲做字幕截断，只把已经看过的台词递给模型，不需要你频繁截屏。

<a href="docs/playback-boundary.svg"><img src="docs/playback-boundary.svg" width="610" alt="字幕、播放时间与安全上下文的工作流示意图，非播放器截图" /></a>

这是一个 Codex Skill 加 Python 辅助脚本，不是播放器插件。它不会读取播放器内部进度，也不会控制影片播放；8 秒缓冲与字幕截断能大幅降低提前泄密的风险，但无法做出绝对零剧透保证。如果字幕附带 SDH 或口述影像描述轨，它可以一并参考，缺画面证据时则会直接说不知道。

[电影放到第 20 秒，AI 陪看能读到哪句字幕？](https://yuzhang-zhong.github.io/MovieCompanion.skill/zh/)

[一条字幕跨过安全时间算哪边？](https://yuzhang-zhong.github.io/MovieCompanion.skill/zh/#cutoff) 播放到第 20 秒，默认留 8 秒余量。第 12 秒结束的字幕可以进入；从第 11 秒持续到第 13 秒的字幕先不传。判断看结束时间。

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

## 边界与隐私

- 只读字幕，不碰视频流。工具不会读取 Netflix、Disney+ 等受 DRM 保护的画面，普通对白字幕里没写到的动作和镜头细节它也看不到。
- 字幕过滤是确定性的，但不等于绝对零剧透。时间偏差、字幕错版，或者模型不听指令动用预训练记忆，依然可能带来剧透风险，尽管 Skill 规则要求只依据返回的安全上下文作答。
- 请只使用合法获取的字幕材料，项目不协助获取盗版片源。
- 辅助脚本会把字幕索引、文件路径和观看会话写成本地 JSON 文件；发给 Codex 的上下文遵循客户端自身的数据政策。

<a id="试跑字幕边界"></a>
<a id="开发与文档"></a>
## 开发与试跑

<details>
<summary>用自带的合成字幕试跑时间边界、查看单元测试与文档</summary>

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

这里 `--rate 0` 只是为了让示例停在第 20 秒，正常观影默认倍速为 `1`。返回的核心字段如下：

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

第 30 到 32 秒的第三条对白被挡在了安全上下文之外。日常陪看请始终用 `ask`；底层的 `context --after` 只用于调试，观影时不要开启未来窗口。

运行单元测试：

```bash
python -m unittest discover -s tests
```

文档与入口：
- [Skill 行为契约](skills/movie-companion/SKILL.md)：同步流程、陪伴语气与字幕来源说明
- [架构与状态机](skills/movie-companion/references/architecture.md)：索引、会话与时间边界
- [中文设计说明](搭子说明.md)
- [核心 CLI](skills/movie-companion/scripts/movie_sync.py)：`index` / `start` / `where` / `context` / `ask` / `pause` / `close` / `status`

</details>

<details>
<summary>English overview & common scenarios</summary>

**MovieCompanion** (`movie-companion`) is a spoiler-aware, spoiler-free movie watchalong assistant skill and offline subtitle parser / SRT timestamp slicer for Codex, Claude Code, GitHub Copilot, and Cursor. Give it a lawfully obtained `.srt` or `.vtt` (WebVTT) file and split subtitles at a supplied time so the film companion only uses subtitles already played, only sees dialogue you have already heard, and never searches a full plot synopsis online.

- **Pure Python SRT & WebVTT slicing with an eight-second safety buffer:** `movie_sync.py` is a local Python tool for trimming and offline subtitle slicing without dependencies and without installing third-party packages. It parses both SRT comma timestamps (`01:12:04,500`) and WebVTT dot timestamps (`01:12:04.500`), including VTT cue timestamps with an hour field for films over one hour as well as `MM:SS` or `HH:MM:SS` `--at` inputs. Before each chat turn, it slices SRT subtitles or cuts a WebVTT file with the last eight seconds (`8s`) before your current playhead left out (`safe_time = estimated_time - 8s`), so captions that sometimes show a line right before the actor says it stay out of the chat. To cap subtitle context before an overlapping cue gives away a reveal, the filter checks `cue.end <= safe_time`: if a subtitle starts before the cutoff and ends after it, the tool leaves that overlapping cue out completely, preventing WebVTT cues past the playhead from leaking.
- **Midmovie plot recaps, character lookup, and rewinding or offset adjustments:** Ask movie questions without future spoilers or ask about a film without reading a synopsis: ask *"Who is that character again?"* without seeing their later reveal, tell who called a character when they get to the station without spoiling anything, explain why the people at the table are upset without telling what happens after this scene, explain character relationships using only the first forty minutes of dialogue, recap only scenes already watched and what you know up to minute twelve when watching with a friend who missed the opening, or check dialogue at one hour without reading ahead. Need film dialogue lookup or foreign-language clarification in English when you didn't catch the name someone said a minute ago? Search dialogue before your current timestamp to look up the line you just missed without seeing future lines. If you skipped back a few minutes or after rewinding playback to an earlier scene, re-run `start --at` so the watchalong assistant answers strictly from that point and ignores everything after it; if downloaded or streaming subtitles are offset from the timestamp you entered or start a few seconds ahead of the version you are watching after skipping, raise `--safety-lag` (for example to `11` or `15` seconds) or sync an earlier timestamp.
- **Honest spoiler & visual boundary:** Deterministic subtitle truncation with an eight-second safety buffer substantially reduces accidental early dialogue leaks, though timer drift, mismatched subtitle versions, or model pretraining memory mean it cannot guarantee absolute zero spoilers. Because it never touches DRM video streams, when a silent scene has no dialogue tracks it can only infer context from earlier spoken lines (or optional `--description` audio-description tracks) and states clearly what it cannot see.
- **中文常见场景与陪看问答（八秒缓冲、离线切字幕与防剧透边界）：**
  - **原生 Python 离线切字幕与时间码解析：** 作为同时适配 Codex 与 Claude Code 观影防剧透技能（用 Claude Code 陪看电影只传已看过的字幕段落），内置 `movie_sync.py` 支持 Python 字幕截取与字幕离线解析，真正做到 Python 无依赖截取 SRT 字幕、离线切字幕不装第三方库（无需联网或安装额外包就能给聊天助手准备看片字幕上下文）。脚本用原生 Python 同时读 SRT 和 WebVTT 两种字幕，自动完成 SRT 时间轴切片、字幕时分秒解析与 WebVTT 小数点处理，统一 SRT 和 WebVTT 混用时毫秒时间码，并支持一小时以上的电影字幕时间戳格式解析与 `MM:SS` 分秒输入。
  - **八秒缓冲、跨截止线整条排除与回退重同步：** 默认启用字幕八秒缓冲（按当前播放进度往前留八秒截取 SRT 字幕，遇到字幕提前出现留八秒缓冲，让 WebVTT 字幕只保留已播段落）。针对跨过截止时间的字幕处理（例如问“WebVTT 一条字幕跨过安全截止线要不要整条扔掉”或“有一条字幕前半段在安全时间以内，后半段超出了，切字幕的时候能不能把整条都排除？”），脚本严格按结束时间过滤，跨线整条不传；若字幕老是比演员开口早一点，离当前进度不到八秒的字幕先从聊天里去掉；若我下载的字幕比我看的这个版本快三秒左右，要怎样调整才能保证不会先看到后面的台词（即字幕比视频提前三秒防剧透截止时间怎么算），只需把 `--safety-lag` 调大（如设为 `11` 秒以上）或把观影问答进度戳手动更新调早即可。播放器倒回上一幕或回退进度以后，重新同步观影时间戳即可限制回顾范围，让问答只看更早的台词，观影笔记随着播放进度更新而不要提前点破悬念（注：8秒缓冲与确定性字幕截断能显著降低提前泄密风险，但因计时偏差、错版字幕或模型预训练记忆，无法保证绝对零剧透）。
  - **看到哪聊到哪、台词按时查找与人物关系梳理：** 支持剧情看到哪聊到哪、电影看到一半问剧情不剧透、影片对白解释不查全片简介、电影中途问人物身份不要搜索完整剧情简介：无论想做电影人物回顾（电影人物名字忘了怎么问、仅看已播字幕理清人物关系、电影看到四十分钟只用已播台词梳理人物关系，或给迟到的朋友无剧透补剧情），还是查刚才台词不看后面剧情（刚才耳语没听清按分秒查台词不读后文、原声电影字幕看不懂用中文解释当前这句），都可以直接把字幕文件和现在的播放时间发给你，只用我已经听到的台词来回答。常见实景提问包括：“有没有只用 Python 就能按时间切字幕的办法，我这台电脑不方便装第三方库？”、“我看到有人在餐厅喊他另一个名字，能根据之前的台词帮我回忆一下这个称呼在哪出现过吗？”、“已经看到中场了，我能不能只发一个播放时间，让你用前面的字幕简单列一下谁认识谁？”、“片头回忆和现在的画面来回切，我有点看糊涂了，能按我看到的这一段捋一下时间顺序吗？”、“这一句我每个字都懂但没听出笑点，能不能结合前面已经说过的台词讲讲他们在笑什么？”，以及“这一幕没有台词，只有两个人交换了个眼神，你能只根据前面说过的话讲讲可能是什么意思吗？”（无对白镜头仅依据前文已播台词推测，并如实说明看不到画面）。

Full English guide: Read [README.en.md](README.en.md).

</details>

## 许可证

本仓库采用 MIT License，版权所有 (c) 2026 Vincent Zhong，详见 [LICENSE](LICENSE)。

## 相关项目

[Yuzhang Zhong](https://github.com/yuzhang-zhong) 维护的其他双语日常与媒体 Agent Skills：

- [liuzi-kitchen](https://github.com/yuzhang-zhong/liuzi-kitchen)：面向海外留学生与独居人群的清冰箱备餐、买菜估算与厨房救场 Skill。
- [HowToGetAlong](https://github.com/yuzhang-zhong/HowToGetAlong)：人际关系与沟通指南及配套 Skill。
- [socialmedia-gpthalf](https://github.com/yuzhang-zhong/socialmedia-gpthalf)：把社媒帖子的 C2PA 来源证据、写作模式和读者反应分开判断的工具。
