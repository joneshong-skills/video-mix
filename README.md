[English](README.md) | [繁體中文](README.zh.md)

# video-mix

Picture-in-picture, side-by-side, watermark, green screen, and video transitions.

## Description

Video Mix provides advanced video composition operations via the Pulso Video Service — overlays, split screens, watermarks, chroma key (green screen), and transition effects.

## Features

- Picture-in-picture (PiP) overlay composition
- Side-by-side comparison view of two videos
- Add image or text watermarks with position control
- Chroma key / green screen removal
- Video transition effects between clips
- Delegates processing to `media` agent via Pulso Video Service

## Usage

Invoke by asking Claude Code with trigger phrases such as:

- "picture in picture"
- "pip"
- "side by side"
- "watermark"
- "green screen"
- "子母畫面"
- "浮水印"

## Related Skills

- [`video-core`](https://github.com/joneshong-skills/video-core)
- [`video-edit`](https://github.com/joneshong-skills/video-edit)
- [`video-audio`](https://github.com/joneshong-skills/video-audio)
- [`screen-record`](https://github.com/joneshong-skills/screen-record)

## Install

Copy the skill directory into your Claude Code skills folder:

```
cp -r video-mix ~/.claude/skills/
```

Skills placed in `~/.claude/skills/` are auto-discovered by Claude Code. No additional registration is needed.
