<div align="center">

<img src="skills/movie-companion/references/logo.png" alt="电影搭子.skill logo" width="156" />

# 电影搭子.skill · MovieCompanion

**陪你聊刚刚看见的故事，不抢先讲下一幕。**

[English](README.md) · **简体中文**

[![Codex Skill](https://img.shields.io/badge/Agent-Codex_Skill-2563eb)](skills/movie-companion/SKILL.md)
[![Python](https://img.shields.io/badge/字幕工具-Python_标准库-3776AB)](skills/movie-companion/scripts/movie_sync.py)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

[快速开始](#快速开始) · [边界与隐私](#边界与隐私) · [开发与试跑](#开发与试跑)

</div>

一个人看电影看到一半，遇到「看悬疑片脸盲问AI怕剧透」、没听清一句对白里的典故，或者单纯想吐槽一句「这一幕太窒息了」，去搜百科容易被瞬间剧透结局，直接问 AI 又怕它顺嘴聊出后面的反转。

电影搭子是一个防剧透 AI 陪看电影的观影朋友。你把合法取得的 SRT（`.srt`）或 VTT（`.vtt`）字幕交给它，顺手同步一下屏幕上的播放时间；每次聊天前，配套的本地脚本会根据经过的时间和播放倍速估算进度，按默认 8秒缓冲做字幕截断，只把已经看过的台词递给模型，不需要你频繁截屏。

<img src="docs/no-spoiler-cutoff.zh-CN.webp" width="610" alt="电影放到 20 分 12 秒：AI 只拿到 20:04 之前结束的三句字幕，后面的字幕先不给，避免剧透" />

<sub>用一小段自编字幕实际算出的截断结果。</sub>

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

<a href="docs/playback-boundary.svg"><img src="docs/playback-boundary.svg" width="610" alt="字幕、播放时间与安全上下文的工作流示意图，非播放器截图" /></a>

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

## 常见问题

**辅助脚本需要装第三方库吗？**
不需要。`movie_sync.py` 只用 Python 标准库，能读取 SRT 和 VTT 字幕。

**一条字幕跨过安全时间算哪边？**
看结束时间。播放到第 20 秒、默认留 8 秒余量时，第 12 秒结束的字幕可以进入；从第 11 秒持续到第 13 秒的字幕先不传。

**下载的字幕比我看的版本快几秒，怎么办？**
用 `start` 的 `--safety-lag` 调大缓冲，或者照播放器上的时间重新同步。

**暂停、回看或改倍速之后要做什么？**
暂停时告诉搭子 `暂停`；继续、跳转、回看或改倍速时说 `开始观看 00:28:10` 这样的时间，并说明新的倍速。

**这样就一定不会剧透吗？**
不能保证。字幕过滤是确定性的，但时间偏差、字幕错版，或者模型动用预训练记忆，依然可能带来剧透风险。

**它能读 Netflix 之类平台的画面吗？**
不能。它只读字幕，不碰视频流，也不会读取播放器内部进度；普通对白字幕里没写到的画面细节它看不到。

## 许可证

本仓库采用 MIT License，版权所有 (c) 2026 Vincent Zhong，详见 [LICENSE](LICENSE)。

## 相关项目

[Yuzhang Zhong](https://github.com/yuzhang-zhong) 维护的其他双语日常与媒体 Agent Skills：

- [liuzi-kitchen](https://github.com/yuzhang-zhong/liuzi-kitchen)：面向海外留学生与独居人群的清冰箱备餐、买菜估算与厨房救场 Skill。
- [HowToGetAlong](https://github.com/yuzhang-zhong/HowToGetAlong)：人际关系与沟通指南及配套 Skill。
- [socialmedia-gpthalf](https://github.com/yuzhang-zhong/socialmedia-gpthalf)：把社媒帖子的 C2PA 来源证据、写作模式和读者反应分开判断的工具。
