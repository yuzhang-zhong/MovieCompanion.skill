# Security Policy

## Reporting a problem

Please open an issue at https://github.com/yuzhang-zhong/MovieCompanion.skill/issues.
If the details should not be public, open an issue that only asks for a private way to reach me and leave the details out. I'll reply there.

Fixes go to the `main` branch; only the latest version there is supported.

## What the plugin does on your machine

MovieCompanion is a Markdown skill plus one Python script, `skills/movie-companion/scripts/movie_sync.py`. The script uses only the Python standard library.

- **Reads:** the subtitle files (`.srt` / `.vtt`) you pass with `--subtitle` or `--description`, and the index and session JSON files it created earlier.
- **Writes:** a subtitle index (`<subtitle name>.movie-index.json` next to the subtitle, or the path you give with `--output`) and a watch session (`.movie-companion/watch-session.json` in the current folder, or the path you give with `--session` / `--state-dir`). Nothing else.
- **Network:** none. The script makes no network requests and sends no telemetry.
- **Shell commands:** none. It does not start other programs.
- **Install scripts:** `scripts/install.sh` and `scripts/install.ps1` copy the skill folder into `~/.codex/skills/movie-companion` (or a folder you name). They download nothing.

The subtitle lines the script returns are read by your coding agent, so they go wherever that agent sends its context, for example to the model provider you use. The plugin itself does not send them anywhere.

## Spoiler limits

The 8-second cutoff is a design limit, not a security boundary. Timing drift, wrong timestamps, or what the model already knows about a film can still reveal plot details.
