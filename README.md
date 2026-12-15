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
<summary>Spoiler-safe subtitles · 防剧透陪看电影 SRT 字幕与无剧透问答</summary>

### Spoiler-safe subtitles & Python SRT slicer without dependencies

**MovieCompanion** is a spoiler-aware, spoiler-free film and movie watchalong assistant skill, offline subtitle parser, and **Python SRT slicer without dependencies** for Claude Code, Codex, Copilot, and Cursor. Give this local Python tool a `.srt` or `.vtt` (WebVTT) file to split **spoiler-safe subtitles** at an entered or supplied timestamp so the spoiler-aware film watchalong assistant only uses dialogue already watched and never searches a full plot synopsis.

- **Offline SRT & WebVTT parser tool with an eight-second buffer:** `movie_sync.py` is a local Python tool and **Python SRT slicer without dependencies** for trimming and offline subtitle slicing without installing third-party packages. It parses both SRT comma timestamps and WebVTT dot timestamps, with an hour field for any film over one hour. Before each Claude Code turn, the slicer cuts **spoiler-safe subtitles** with the last eight seconds left out as an eight-second safety buffer before your current playback playhead cutoff, so early captions that sometimes show a line before the actor says it stay away from chat. To filter WebVTT cues before an overlapping cue gives away a plot reveal, if a current subtitle cue starts before the safe playback cutoff and ends after it, the filter tool and **Python SRT slicer without dependencies** drop that overlapping cue, stopping WebVTT cues ahead of or past the playhead from leaking.

### Midmovie watchalong recap: ask about a character without seeing a later reveal

- **Midmovie film plot recap, clarification, and offset:** Run a spoiler-aware midmovie watchalong recap in Claude Code to explain scenes and answer movie questions without future spoilers or reading ahead in a synopsis: **ask about a character without seeing a later reveal** (*"Who is that character again?"*), **ask about a character without seeing a later reveal** when called at the station without spoiling, explain why people at the table are upset without telling what happens after this scene, explain character relationships from the first forty minutes, give a film recap of scenes already watched and what you know up to minute twelve when watching with a friend who missed the opening, or check dialogue lookup at one hour without reading ahead. Watch a film with subtitles and ask English clarification when you didn't catch the name said a minute ago, or **ask about a character without seeing a later reveal** after rewinding playback to an earlier scene: if you skipped back a few minutes, answer from that point and ignore everything past or ahead; if SRT starts early after skipping or downloaded streaming subtitles have an offset a few seconds ahead of the version you are watching or timestamp entered, raise `--safety-lag` (no zero-spoiler guarantee). As a spoiler-free watch-along AI movie companion, it slices local SRT or WebVTT cues at your current playback timestamp with a default 8-second lag so early captions never give away upcoming lines.

| Offline slicing & hour field | Current cutoff & leaking guard | Watchalong recap & missed lines |
| --- | --- | --- |
| Only use current watched cues: local recap assistant slicing for streaming files with an hour field | Eight-second buffer stops cues from leaking after skipping or rewinding playback again | Answer questions again without spoilers, explain plot, or search missed lines without synopsis |

| 观影无依赖时间轴切片与字幕截取 | 八秒缓冲与回退进度以后限制范围 | 看到哪聊到哪、理清人物与怎么问 |
| --- | --- | --- |
| 不装第三方库做字幕截取与时间轴切片，统一时分秒、小数点、混用毫秒与一小时以上时间戳格式准备看片字幕 | 默认八秒缓冲做字幕截取与时间轴切片，去掉提前出现字幕，手动更新或回退进度以后限制范围只看、只传前文，笔记随着进度更新 | 看到哪聊到哪、问剧情不剧透、名字忘了怎么问与理清人物，支持迟到补剧情、按时查找耳语原声及解释个眼神与笑什么 |

### 防剧透陪看电影 SRT 字幕与观影离线解析问答

- **原生 Python 离线解析与无依赖字幕截取：** 作为适配 Codex 与 Claude Code 的观影 **防剧透陪看电影 SRT 字幕** 技能（观影陪看只传已看过的已播段落），`movie_sync.py` 支持离线解析、无依赖字幕截取、时间轴切片与按时查找，做到 Python 无依赖截取 SRT、不装第三方库给聊天助手准备看片字幕与离线切字幕。脚本用原生 Python 同时读 SRT 和 WebVTT 两种字幕，同时完成时分秒与小数点离线解析，统一混用毫秒时间码与一小时以上时间戳格式。
- **留八秒缓冲、安全截断与回退限制回顾范围：** **防剧透陪看电影 SRT 字幕** 默认启用八秒缓冲并留八秒做安全截断（按当前观影进度往前留八秒截断，让 WebVTT 只保留已播段落）。针对跨过截止时间的字幕处理（“WebVTT 一条字幕跨过安全截止线要不要整条扔掉”或“有一条字幕前半段在安全时间以内，后半段超出了，切字幕的时候能不能把整条都排除？”）整条截断只保留安全段；若字幕老是比演员开口早一点，离当前进度不到八秒的字幕先从聊天里去掉；若我下载的字幕比我看的这个版本快三秒左右，要怎样调整才能保证不会先看到后面的台词（提前三秒截止时间），调大 `--safety-lag` 或更新进度戳即可；播放器倒回上一幕或回退进度以后更新进度戳即可限制回顾范围，让观影问答仅看、只看已播台词，笔记随着进度更新。
- **看到哪聊到哪、查刚才台词解释与不查全片简介：** 观影陪看实现看到哪聊到哪、电影看到一半问剧情不剧透、中途问人物身份不查全片简介（不查全片简介也不搜索完整剧情）：支持人物回顾（名字忘了怎么问、仅看已播字幕理清人物关系、看到四十分钟梳理人物关系、给迟到朋友无剧透补剧情与回顾）与按时查找、查刚才台词不看后文（查刚才耳语分秒台词不看后文、原声字幕看不懂用中文解释当前已播台词），直接把字幕文件和现在的播放时间发给你，只用我已经听到的台词来回答解释。常见问答：“有没有只用 Python 就能按时间切字幕的办法，我这台电脑不方便装第三方库？”、“我看到有人在餐厅喊他另一个名字，能根据之前的台词帮我回忆一下这个称呼在哪出现过吗？”、“已经看到中场了，我能不能只发一个播放时间，让你用前面的字幕简单列一下谁认识谁？”、“片头回忆和现在的画面来回切，我有点看糊涂了，能按我看到的这一段捋一下时间顺序吗？”、“这一句我每个字都懂但没听出笑点，能不能结合前面已经说过的台词讲讲他们在笑什么？”、“这一幕没有台词，只有两个人交换了个眼神，你能只根据前面说过的话讲讲可能是什么意思吗？”

Read [README.en.md](README.en.md).

</details>

## 许可证

本仓库采用 MIT License，版权所有 (c) 2026 Vincent Zhong，详见 [LICENSE](LICENSE)。

## 相关项目

[Yuzhang Zhong](https://github.com/yuzhang-zhong) 维护的其他双语日常与媒体 Agent Skills：

- [liuzi-kitchen](https://github.com/yuzhang-zhong/liuzi-kitchen)：面向海外留学生与独居人群的清冰箱备餐、买菜估算与厨房救场 Skill。
- [HowToGetAlong](https://github.com/yuzhang-zhong/HowToGetAlong)：人际关系与沟通指南及配套 Skill。
- [socialmedia-gpthalf](https://github.com/yuzhang-zhong/socialmedia-gpthalf)：把社媒帖子的 C2PA 来源证据、写作模式和读者反应分开判断的工具。
