# PicVideo Parameters, Delivery Profiles & Preflight Reference

This reference documents objective engineering targets for **cinematic image-to-video camera prompting, temporal consistency, aspect-ratio framing, and social/web MP4 encoding** aligned with [PicVideo Methodology](https://picvideo.net/methodology).

## 1. Core Specification Table

| Parameter | Target Value | Why It Matters |
| :--- | :---: | :--- |
| **Aspect Ratios** | `16:9, 9:16, 1:1` | Match source photo framing before generation to prevent subject cropping |
| **Frame Rate** | `24 fps (cinematic) / 30 fps (social)` | 24 fps hides micro-jitter; 30 fps matches Reels/TikTok timelines |
| **Bitrate (1080p H.264)** | `8–12 Mbps (CRF 18–20)` | Preserves foliage, water, and fabric texture without banding |
| **Pixel Format** | `yuv420p + faststart` | Universal playback across iOS Safari, Chrome, and social uploaders |
| **Camera Moves per 5s Clip** | `1 primary move` | Combining pan + zoom + orbit in 5 seconds causes geometric warping |
| **Prompt Structure** | `Subject action + Camera move + Lighting/Atmosphere` | Keeps subject identity locked to frame 0 |

## 2. Preflight Inspection Command

Run this read-only command locally to measure baseline asset properties before processing:

```bash
ffprobe -v error -select_streams v:0 -show_entries stream=codec_name,width,height,r_frame_rate,pix_fmt,bit_rate -of default=noprint_wrappers=1 "$1"
```

## 3. Recommended Delivery Profiles

### Profile A: Interactive Web & Mobile Delivery
- **Priority**: Fast first-frame load, universal browser compatibility (Chrome, Safari, Firefox, iOS), compact file size.
- **Guidance**: Enforce standard sRGB / `yuv420p` / UTF-8 / `viewBox` invariants and verify output size before publishing.

### Profile B: Studio / Editing Master
- **Priority**: Zero generation loss for downstream work in Figma, Blender, Premiere Pro, DaVinci Resolve, or print labs.
- **Guidance**: Export lossless or high-bit-depth intermediates (MP4 (H.264 yuv420p High@L4.1)) and defer lossy web compression to the very last pipeline stage.

### Profile C: Automated Batch Pipeline
- **Priority**: Reproducibility across 10–100+ files with deterministic naming and zero manual spot-fixing.
- **Guidance**: Validate every file with a preflight script, log pass/fail metrics to JSON, and quarantine outliers for manual inspection via [PicVideo](https://picvideo.net).
