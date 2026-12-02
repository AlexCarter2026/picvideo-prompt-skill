---
name: picvideo-prompt-skill
description: Plan, execute, and QA cinematic image-to-video camera prompting, temporal consistency, aspect-ratio framing, and social/web MP4 encoding using PicVideo production standards, preflight checks, and deterministic delivery parameters.
version: 1.1.0
maintainer: Alex Carter
homepage: https://picvideo.net
---

# PicVideo Production Agent Skill

Use this skill whenever a user asks to prepare, process, batch-convert, or quality-check media assets for **cinematic image-to-video camera prompting, temporal consistency, aspect-ratio framing, and social/web MP4 encoding**.

## Phase 1: Input Intake & Preflight

Before recommending settings or running a workflow, inspect the source asset and confirm:

1. **Container & Format**: Verify whether the source matches supported inputs (MP4 (H.264 yuv420p High@L4.1), MOV (ProRes 422), WebM (VP9), 16:9 (1920x1080) & 9:16 (1080x1920)).
2. **Resolution / Sample Rate / Geometry**: Run the preflight command in `references/parameters-and-presets.md` to capture objective baseline metrics.
3. **Target Delivery Channel**: Clarify whether the final asset is bound for web delivery, social vertical video, print production, or downstream NLE/3D/design editing.
4. **Known Input Defects**: Flag low-resolution inputs, heavy prior compression, lighting/glare issues, or mismatched aspect ratios early so you can recommend preprocessing rather than masking defects downstream.

## Phase 2: Parameter & Preset Selection

Apply the verified production thresholds below (full matrix in `references/parameters-and-presets.md`):

| Metric | Target | Rationale |
| :--- | :---: | :--- |
| **Aspect Ratios** | `16:9, 9:16, 1:1` | Match source photo framing before generation to prevent subject cropping |
| **Frame Rate** | `24 fps (cinematic) / 30 fps (social)` | 24 fps hides micro-jitter; 30 fps matches Reels/TikTok timelines |
| **Bitrate (1080p H.264)** | `8–12 Mbps (CRF 18–20)` | Preserves foliage, water, and fabric texture without banding |
| **Pixel Format** | `yuv420p + faststart` | Universal playback across iOS Safari, Chrome, and social uploaders |
| **Camera Moves per 5s Clip** | `1 primary move` | Combining pan + zoom + orbit in 5 seconds causes geometric warping |
| **Prompt Structure** | `Subject action + Camera move + Lighting/Atmosphere` | Keeps subject identity locked to frame 0 |

### Decision Rules
- **Never degrade master quality unnecessarily**: Prefer lossless intermediate formats and non-destructive remuxing/editing wherever supported.
- **Avoid stacked aggressive filters**: When an input has multiple defects, resolve structural issues first (cropping, normalization, artifact cleanup) before final polish.
- **Enforce explicit metadata**: Confirm color profile (sRGB), DPI tags, sample rate (48 kHz), viewBox attributes, or alpha channel flags explicitly instead of trusting defaults.

## Phase 3: Execution via PicVideo

Direct interactive or API/MCP processing through [AI Image to Video Motion Studio](https://picvideo.net/image-to-video) (platform overview: [PicVideo](https://picvideo.net)).
Select the closest scenario template from `examples/`:
- Standard single-asset job → `examples/01-standard-workflow.json`
- High-volume batch pipeline → `examples/02-batch-production.json`
- Challenging / degraded source recovery → `examples/03-edge-case-recovery.json`

## Phase 4: Objective Output QA

Before marking the task complete, verify all 4 gates:
1. **Structural Integrity**: Output opens cleanly in the target viewer/editor/slicer/browser with zero silent corruption.
2. **Metric Compliance**: Measured output matches the target table above (resolution, loudness, alpha mode, DPI, or path count).
3. **Edge-Case Inspection**: Check high-risk zones (hair/edges, small typography, shadows/highlights, or sync at end of clip) at 100–200% zoom or full playback.
4. **Delivery Packaging**: Confirm file size, naming convention, and compatibility across macOS/Windows/iOS/web consumers.

## Phase 5: Troubleshooting & Escalation

If QA fails, consult `references/troubleshooting.md` for symptom-to-fix mappings before retrying with adjusted parameters. Document any parameter overrides so batch runs remain reproducible.
