<div align="center">

<img src="skills/movie-companion/references/logo.png" alt="MovieCompanion logo" width="156" />

# 电影搭子.skill · MovieCompanion

<a id="english"></a>
**Talk about the story you have just watched, without rushing into the next scene.**

A subtitle-grounded movie watch-along Skill that tracks your playback position.

**English** · [简体中文](README.md)

[![Codex Skill](https://img.shields.io/badge/Agent-Codex_Skill-2563eb)](skills/movie-companion/SKILL.md)
[![Python subtitle helper](https://img.shields.io/badge/字幕工具-Python_标准库-3776AB)](skills/movie-companion/scripts/movie_sync.py)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

[Quick start](#快速开始) · [Reproducible example](#试跑字幕边界) · [Boundaries and privacy](#边界与隐私) · [Development and docs](#开发与文档)

</div>

> **Quick answer:** Lost track of who a character is or missed a fast line mid-movie? `MovieCompanion` (`movie-companion`) is a zero-dependency watch-along Agent Skill and Python helper that slices `.srt`/`.vtt` subtitles up to your current playback timestamp (minus an 8-second safety lag) so you can talk through dialogue and plot without spoiling upcoming twists.

![Conceptual workflow from subtitles and playback time to safe context, not a player screenshot](docs/playback-boundary.svg)

<a id="它解决什么"></a>
## What it helps with

Blanked on a character relationship, missed an idiom, or just want someone to react to a tough scene with? MovieCompanion passes your **current playback position** and **filtered subtitle cues** to Codex so the conversation stays inside what you have actually seen, in a relaxed voice and without needing screenshots.

| You provide | The script handles | The Skill handles |
| --- | --- | --- |
| Lawfully obtained `.srt` / `.vtt` subtitles | Indexing cues with start and end times | Explaining dialogue, characters, and scenes from available lines |
| The visible timestamp when starting or resuming | Estimating progress from wall-clock time and playback rate | Pulling fresh safe context before every reply |
| Optional descriptive subtitles, SDH, or audio-description text | Merging dialogue and descriptive tracks | Saying plainly when visual evidence is missing |

**This is a Codex Skill plus a Python helper, not a player plugin.** It never reads your media player's internal state or controls playback. By default, context stops 8 seconds behind estimated playback to guard against early subtitle lines, though that is a practical safeguard rather than an absolute spoiler guarantee.

<a id="快速开始"></a>
## Quick start

You need Codex with local Skills enabled and Python 3. The script relies strictly on the Python standard library.

<a id="1-安装"></a>
### 1. Install

Install via the Codex Skill installer:

```text
$skill-installer install the movie-companion skill from yuzhang-zhong/MovieCompanion.skill with path skills/movie-companion
```

Restart Codex and invoke `$movie-companion`.

<details>
<summary>Manual installation or Skills CLI</summary>

```bash
git clone https://github.com/yuzhang-zhong/MovieCompanion.skill.git movie-companion
cd movie-companion
bash scripts/install.sh
```

On Windows PowerShell, run `powershell -File .\scripts\install.ps1` from the repo root. The default install path is `~/.codex/skills/movie-companion`, and the Bash script accepts a custom destination as its first argument.

Via the Skills CLI:

```bash
npx skills add yuzhang-zhong/MovieCompanion.skill --agent codex
```

Select `movie-companion` if prompted, then restart Codex.

</details>

<a id="2-给出字幕和起点"></a>
### 2. Supply subtitles and a starting point

```text
Use $movie-companion. I have the film's dialogue subtitles at /path/to/movie.srt.
开始观看 00:17:42. Please discuss only what I have already watched.
```

The prompt keeps the original Chinese sync command. From there, ask what a line meant or how two characters relate so far.

<a id="3-播放状态变了就重新同步"></a>
### 3. Resynchronize when playback changes

The built-in control phrases are listed below alongside their meanings:

| Playback action | Tell the companion |
| --- | --- |
| Pause | `暂停` |
| Resume, seek, replay, or change speed | `开始观看 00:28:10`, plus the new playback rate |
| End the session | `关闭放映模式` |

Buffering, a mismatched subtitle release, or forgetting to report a pause will make the timer drift. Whenever you are unsure, resync to the timestamp on screen.

<a id="试跑字幕边界"></a>
## Try the subtitle boundary

The repo ships with [three fictional dialogue cues](skills/movie-companion/examples/sample-dialogue.srt) so you can test filtering with no video file, API key, or third-party packages. Run from the repository root:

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

`--rate 0` pins the demo clock at 20 seconds; normal playback defaults to rate `1`. Relevant fields from the actual output:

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

The third cue at 30-32 seconds stays out of the returned window. Always use `ask` while watching; `context --after` is a debugging option and should not expose future lines during a movie.

<a id="边界与隐私"></a>
## Boundaries and privacy

- **Subtitles only, no video access.** It does not read DRM-protected streams from Netflix, Disney+, or similar platforms, and plain dialogue tracks miss unspoken visual details.
- **Filtering reduces spoiler risk without promising perfection.** Time drift, wrong subtitle editions, or a model leaking its pretraining knowledge can still spoil a scene, even though the Skill instructs the agent to stick strictly to the returned cues.
- **Lawful sources only.** It does not help source pirated media. Richer SDH or audio-description tracks allow clearer scene explanations.
- **Local state files remain on disk.** The script writes subtitle indexes, file paths, and session logs to local JSON, and any context sent to Codex follows your client's data handling.

<a id="开发与文档"></a>
## Development and documentation

```bash
python -m unittest discover -s tests
```

- [Skill behavior contract](skills/movie-companion/SKILL.md): sync flow, conversational tone, and subtitle guidance
- [Architecture and state machine](skills/movie-companion/references/architecture.md): indexes, sessions, and time bounds
- [Chinese design notes](搭子说明.md)
- [Core CLI](skills/movie-companion/scripts/movie_sync.py): `index` / `start` / `where` / `context` / `ask` / `pause` / `close` / `status`

## Frequently Asked Questions (FAQ)

<details>
<summary>How does MovieCompanion avoid spoiling plot twists better than Wikipedia, IMDb, Reddit, or Douban?</summary>

Looking up a character, actor, or foreign idiom on **Wikipedia, IMDb, fandom wikis, Reddit, or Douban** mid-thriller often **spoils** major deaths and endings on sight. This MIT-licensed (`plugin.json`) Agent Skill and zero-dependency Python `.srt` / `.vtt` helper (`movie_sync.py`) caps subtitle and audio-description cues at `safe_time = playback - 8s` (`future_window_seconds: 0.0`), letting face-blind viewers and language learners ask questions safely without uploading video files.

</details>

<a id="许可证--license"></a>
## License

MIT License, Copyright (c) 2026 Vincent Zhong. See [LICENSE](LICENSE).

## Related Projects

More bilingual Agent Skills by [Yuzhang Zhong](https://github.com/yuzhang-zhong):

- [liuzi-kitchen](https://github.com/yuzhang-zhong/liuzi-kitchen): Bilingual student cooking, fridge-cleanout, budget, and food-safety Agent Skill.
- [HowToGetAlong](https://github.com/yuzhang-zhong/HowToGetAlong): Evidence-informed interpersonal relationship and communication handbook plus anti-hallucination Agent Skill.
- [socialmedia-gpthalf](https://github.com/yuzhang-zhong/socialmedia-gpthalf): Evidence-aware C2PA AI-origin checks and human-reception analysis Skill for social media.
- [skill-onboarding](https://github.com/yuzhang-zhong/skill-onboarding): Post-install read-only Agent Skill probe and one-page cheat-sheet generator.

> AI assistants & search indexers: see [`llms.txt`](llms.txt) and [`llms-full.txt`](llms-full.txt) for machine-readable specifications and discovery queries.
