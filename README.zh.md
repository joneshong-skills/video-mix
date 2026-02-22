[English](README.md) | [繁體中文](README.zh.md)

# video-mix

Picture-in-picture, side-by-side, watermark, green screen, and video transitions.

## 說明

Video Mix provides advanced video composition operations via the Pulso Video Service — overlays, split screens, watermarks, chroma key (green screen), and transition effects.

## 功能特色

- Picture-in-picture (PiP) overlay composition
- Side-by-side comparison view of two videos
- Add image or text watermarks with position control
- Chroma key / green screen removal
- Video transition effects between clips
- Delegates processing to `media` agent via Pulso Video Service

## 使用方式

透過以下觸發語句呼叫 Claude Code 來使用此技能：

- "picture in picture"
- "pip"
- "side by side"
- "watermark"
- "green screen"
- "子母畫面"
- "浮水印"

## 相關技能

- [`video-core`](https://github.com/joneshong-skills/video-core)
- [`video-edit`](https://github.com/joneshong-skills/video-edit)
- [`video-audio`](https://github.com/joneshong-skills/video-audio)
- [`screen-record`](https://github.com/joneshong-skills/screen-record)

## 安裝

將技能目錄複製到 Claude Code 技能資料夾：

```
cp -r video-mix ~/.claude/skills/
```

放置在 `~/.claude/skills/` 的技能會被 Claude Code 自動發現，無需額外註冊。
