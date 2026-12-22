<div align="center">

<img src="skills/movie-companion/references/logo.png" alt="MovieCompanion logo" width="156" />

# MovieCompanion · 电影搭子.skill

<a id="english"></a>
**Talk about the story you have just watched, without rushing into the next scene.**

**English** · [简体中文](README.zh-CN.md)

[![Codex Skill](https://img.shields.io/badge/Agent-Codex_Skill-2563eb)](skills/movie-companion/SKILL.md)
[![Python subtitle helper](https://img.shields.io/badge/Subtitle_helper-Python_stdlib-3776AB)](skills/movie-companion/scripts/movie_sync.py)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

[Quick start](#quick-start) · [Boundaries and privacy](#boundaries-and-privacy) · [Development and demo](#development-and-demo)

</div>

Midway through a film, it is easy to lose track of who someone is, miss a fast idiom, or just want to react to a tense scene. Looking things up online risks spoiling the ending on sight, and asking an AI directly often invites it to mention twists you have not reached yet.

MovieCompanion is built to feel like a friend watching on the sofa with you. Give it a lawfully obtained `.srt` or `.vtt` subtitle file and your current playback timestamp. Before each reply, a local helper estimates where you are based on elapsed time and playback speed, steps back 8 seconds as a safety buffer, and hands the model only the lines you have already seen, with no screenshots required.

<img src="docs/no-spoiler-cutoff.webp" width="610" alt="Twenty minutes 12 seconds into a film, the AI gets the three subtitle lines that ended before 20:04; later lines are held back to avoid spoilers" />

<sub>The cutoff the helper computed for a short made-up subtitle file.</sub>

This is a Codex Skill paired with a Python helper, not a media player plugin. It never reads your player's internal state or controls playback. The 8-second buffer cuts down on early subtitle leaks, though it is a practical safeguard rather than an absolute zero-spoiler guarantee. If you also provide SDH or audio-description subtitles, the companion can reference those cues too, and it says plainly when visual detail is missing.

[Test the subtitle cutoff](https://yuzhang-zhong.github.io/MovieCompanion.skill/#exhibit) · [Try a paused scene](https://yuzhang-zhong.github.io/MovieCompanion.skill/#start)

[Does a subtitle that crosses the cutoff count?](https://yuzhang-zhong.github.io/MovieCompanion.skill/#cutoff) At 00:00:20 with the default eight-second lag, an SRT or VTT cue ending at 00:00:12 qualifies. A cue running from 00:00:11 to 00:00:13 stays out of the usual watch-along context. The end time decides.

<a id="快速开始"></a>
## Quick start

You need Codex with local Skills enabled and Python 3. The helper script uses only the Python standard library.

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

<a href="docs/playback-boundary.svg"><img src="docs/playback-boundary.svg" width="610" alt="Conceptual workflow from subtitles and playback time to safe context, not a player screenshot" /></a>

| Playback action | Tell the companion |
| --- | --- |
| Pause | `暂停` |
| Resume, seek, replay, or change speed | `开始观看 00:28:10`, plus the new playback rate |
| End the session | `关闭放映模式` |

Buffering, a mismatched subtitle release, or forgetting to report a pause will cause the timer to drift. Whenever you are unsure, resync to the timestamp on screen.

<a id="边界与隐私"></a>
## Boundaries and privacy

- Subtitles only, no video access. It never reads DRM-protected streams from Netflix, Disney+, or similar platforms, and plain dialogue tracks miss unspoken visual details.
- Subtitle slicing is deterministic, yet it cannot promise zero spoilers. Time drift, mismatched subtitle editions, or a model leaking pretraining knowledge can still spoil a scene, even though the Skill instructs the agent to stick to the returned cues.
- Use lawfully obtained subtitle files only; this project does not help source pirated media.
- Local state files remain on disk. The helper writes subtitle indexes, file paths, and session logs to local JSON, and any context sent to Codex follows your client's data policy.

<a id="试跑字幕边界"></a>
<a id="开发与文档"></a>
## Development and demo

<details>
<summary>Try the synthetic subtitle boundary, run tests, and read the docs</summary>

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

`--rate 0` pins the demo clock at 20 seconds; normal playback defaults to rate `1`. Core fields from the output:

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

The third cue at 30 to 32 seconds stays outside the returned window. Always use `ask` while watching; `context --after` is for debugging and should not expose future lines during a film.

Run the unit tests:

```bash
python -m unittest discover -s tests
```

Documentation and entry points:
- [Skill behavior contract](skills/movie-companion/SKILL.md): sync flow, conversational tone, and subtitle guidance
- [Architecture and state machine](skills/movie-companion/references/architecture.md): indexes, sessions, and time bounds
- [Chinese design notes](搭子说明.md)
- [Core CLI](skills/movie-companion/scripts/movie_sync.py): `index` / `start` / `where` / `context` / `ask` / `pause` / `close` / `status`

</details>

## FAQ

**Does the helper script need any third-party Python packages?**
No. `movie_sync.py` uses only the Python standard library and reads both SRT and VTT subtitles.

**Does a subtitle that crosses the safe cutoff count?**
The end time decides. At 00:00:20 with the default eight-second lag, a cue ending at 00:00:12 is included, while a cue running from 00:00:11 to 00:00:13 stays out.

**My downloaded subtitles run a few seconds ahead of my video. What should I do?**
Raise the buffer with `--safety-lag` on `start`, or resync to the timestamp shown in your player.

**What do I do after pausing, rewinding, or changing speed?**
Tell the companion `暂停` when you pause. When you resume, seek, replay, or change speed, send `开始观看 00:28:10` with the on-screen time and the new playback rate.

**Is it guaranteed to be spoiler-free?**
No. Subtitle slicing is deterministic, but time drift, a mismatched subtitle edition, or a model drawing on pretraining knowledge can still spoil a scene.

**Can it see the video on Netflix or other streaming services?**
No. It reads subtitles only, never the video stream or the player's internal state, so visual details missing from the dialogue track are not available to it.

<a id="许可证--license"></a>
## License

MIT License, Copyright (c) 2026 Vincent Zhong. See [LICENSE](LICENSE).

## Related projects

More bilingual Agent Skills by [Yuzhang Zhong](https://github.com/yuzhang-zhong):

- [liuzi-kitchen](https://github.com/yuzhang-zhong/liuzi-kitchen): bilingual student cooking, fridge-cleanout, grocery-math, and cooking-rescue Skill.
- [HowToGetAlong](https://github.com/yuzhang-zhong/HowToGetAlong): interpersonal relationship and communication handbook plus Agent Skill.
- [socialmedia-gpthalf](https://github.com/yuzhang-zhong/socialmedia-gpthalf): separates C2PA origin evidence, style signals, and reader reactions on public social posts.
