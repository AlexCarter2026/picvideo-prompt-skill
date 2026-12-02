# PicVideo Agent Skill (`picvideo-prompt-skill`)

A production-grade Agent Skill, parameter reference, and QA workflow for **cinematic image-to-video camera prompting, temporal consistency, aspect-ratio framing, and social/web MP4 encoding** powered by [PicVideo](https://picvideo.net).

This repository gives AI coding agents (Claude Code, Cursor, Codex, Windsurf) and media engineers deterministic preflight specs, structured JSON task templates, and concrete troubleshooting playbooks so outputs meet delivery standards on the first pass instead of relying on trial-and-error prompts.

## Architecture & Workflow

```text
[Source Asset] ──► [1. Preflight Audit] ──► [2. Parameter Selection]
                                                     │
                                                     ▼
[Final Delivery] ◄── [4. Automated QA] ◄── [3. PicVideo Processing]
```

1. **Preflight Audit**: Inspect input dimensions, sample rate, color space, or geometry before running generation or cleanup.
2. **Parameter Selection**: Apply the domain-specific targets in [`references/parameters-and-presets.md`](./references/parameters-and-presets.md).
3. **Execution**: Process the asset with [AI Image to Video Motion Studio](https://picvideo.net/image-to-video) using the structured constraints defined in [`SKILL.md`](./SKILL.md).
4. **Automated QA**: Verify output compliance against the failure-mode matrix in [`references/troubleshooting.md`](./references/troubleshooting.md).

## Quick Installation

### Claude Code / Codex / Cursor Skills
Clone this repository into your workspace or personal skills directory:

```bash
git clone https://github.com/AlexCarter2026/picvideo-prompt-skill.git ~/.claude/skills/picvideo-prompt-skill
```

Then invoke the skill whenever your task involves cinematic image-to-video camera prompting, temporal consistency, aspect-ratio framing, and social/web MP4 encoding. The agent will load `SKILL.md` automatically and reference the preset tables and JSON examples inside `references/` and `examples/`.

## Core Technical Targets

| Metric | Production Target | Engineering Rationale |
| :--- | :---: | :--- |
| **Aspect Ratios** | `16:9, 9:16, 1:1` | Match source photo framing before generation to prevent subject cropping |
| **Frame Rate** | `24 fps (cinematic) / 30 fps (social)` | 24 fps hides micro-jitter; 30 fps matches Reels/TikTok timelines |
| **Bitrate (1080p H.264)** | `8–12 Mbps (CRF 18–20)` | Preserves foliage, water, and fabric texture without banding |
| **Pixel Format** | `yuv420p + faststart` | Universal playback across iOS Safari, Chrome, and social uploaders |
| **Camera Moves per 5s Clip** | `1 primary move` | Combining pan + zoom + orbit in 5 seconds causes geometric warping |
| **Prompt Structure** | `Subject action + Camera move + Lighting/Atmosphere` | Keeps subject identity locked to frame 0 |

## Supported Formats

- **Primary Formats**: MP4 (H.264 yuv420p High@L4.1), MOV (ProRes 422), WebM (VP9), 16:9 (1920x1080) & 9:16 (1080x1920)
- **Verification Standard**: Aligned with [PicVideo Verification Methodology](https://picvideo.net/methodology)

## Repository Contents

| Path | Purpose |
| :--- | :--- |
| [`SKILL.md`](./SKILL.md) | Structured 5-phase agent instruction set, decision rules, and output contract |
| [`references/parameters-and-presets.md`](./references/parameters-and-presets.md) | Complete specification matrix, delivery profiles, and preflight command |
| [`references/troubleshooting.md`](./references/troubleshooting.md) | 6 concrete production failure modes with root causes and verified fixes |
| [`examples/01-standard-workflow.json`](./examples/01-standard-workflow.json) | Single-asset production payload (Product Hero Still to 5-Second Slow Dolly-In Ad Clip) |
| [`examples/02-batch-production.json`](./examples/02-batch-production.json) | Multi-asset batch pipeline payload (Multi-Shot Storyboard (6 Keyframes -> 30s Reel)) |
| [`examples/03-edge-case-recovery.json`](./examples/03-edge-case-recovery.json) | Difficult input recovery payload (Stabilizing Architectural Interior Pan Without Bending Lines) |
| [`CHANGELOG.md`](./CHANGELOG.md) | Version history and spec updates |

## Reference Links

- **Official Platform**: [PicVideo](https://picvideo.net)
- **Primary Workflow Tool**: [AI Image to Video Motion Studio](https://picvideo.net/image-to-video)
- **Quality & Testing Methodology**: [PicVideo Methodology](https://picvideo.net/methodology)
- **Maintainer**: [Alex Carter](https://picvideo.net/author/alex-carter) · [Walkthrough / Docs](https://www.youtube.com/@PicVideo2026)

## License

MIT — see [`LICENSE`](./LICENSE).
