---
name: video-mix
description: Advanced video mixing - picture-in-picture, side-by-side comparison, watermark, green screen, transitions. Triggers on "picture in picture", "pip", "side by side", "watermark", "green screen", "子母畫面", "雙畫面", "浮水印", "去背".
version: 0.2.0
tools: Bash, sandbox_execute
---

# Video Mixing Operations

Provides advanced video composition operations via Pulso Video Service (port 8842).

## Agent Delegation

All video mixing processing delegates to the `media` agent (Haiku, maxTurns=10).
Main context handles user interaction and parameter clarification only.

```
Main context (parse request, clarify params)
  └─ Task(subagent_type: media, prompt: "[specific operation]...")
```

For batch operations, spawn parallel media agents (one per file).

## Status

**This skill is under development.**

The Video service currently focuses on core operations. Advanced mixing features like picture-in-picture, green screen keying, and complex transitions will be added in future versions.

## Planned Capabilities

- **Picture-in-Picture**: Overlay one video on another
- **Side-by-Side**: Compare two videos side by side
- **Watermark**: Add image/text watermark
- **Green Screen**: Chroma key compositing
- **Transitions**: Fade, wipe, dissolve between clips
- **Multi-track**: Layer multiple videos/images

## Current Workarounds

For now, you can achieve some mixing effects using:
- **video-edit** skill: Concatenate with fade transitions
- **video-core** skill: Resize + manual composition via ffmpeg CLI
- External tools: DaVinci Resolve, Final Cut Pro, etc.

## Service

- Base URL: http://localhost:8842
- Health: http://localhost:8842/api/video/health
- Docs: http://localhost:8842/api/video/docs

## Sandbox Optimization

When mixing features are implemented, batch composition operations will benefit from sandbox execution:

- **Multi-file composition**: Batch API calls for PIP, watermark, and side-by-side operations across multiple video pairs.
- **Parameter calculation**: Compute overlay positions, scaling factors, and timing offsets for complex compositions in one call.

Principle: **Batch API calls + parameter computation → sandbox; creative composition decisions → LLM.**

## Roadmap

Priority features for next release:
1. Picture-in-Picture (PIP) with position control
2. Watermark addition (image + text)
3. Side-by-side comparison
4. Green screen keying
5. Crossfade transitions
