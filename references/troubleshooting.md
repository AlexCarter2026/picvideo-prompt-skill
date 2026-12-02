# PicVideo Production Troubleshooting Matrix

Common real-world failure modes encountered during **cinematic image-to-video camera prompting, temporal consistency, aspect-ratio framing, and social/web MP4 encoding**, along with root causes and verified remedies.

| # | Observed Symptom | Root Cause | Verified Fix |
| :-: | :--- | :--- | :--- |
| 1 | **Face or product logo morphing mid-clip** | Prompt asks for 180-degree orbit or extreme camera speed | Limit camera motion to subtle dolly-in, gentle pan, or 15-degree arc while explicitly stating 'keep subject face and proportions consistent'. |
| 2 | **Stuttering playback on iOS Safari** | Exported as yuv444p or missing moov atom faststart | Re-encode with -pix_fmt yuv420p -movflags +faststart for instant mobile playback. |
| 3 | **Unwanted extra limbs or background warping** | Conflicting motion verbs in one 5-second prompt | Use a single physical verb (e.g., 'steam rises slowly while camera pushes in 5%'). |
| 4 | **Heavy compression banding in dark gradients** | Low bitrate (< 3 Mbps) or 8-bit aggressive preset | Use CRF 18–19 with -preset slow and subtle film grain if needed. |
| 5 | **Aspect ratio distortion on vertical Shorts** | Feeding a 16:9 landscape photo into a 9:16 video preset | Crop or outpaint the starting keyframe to 9:16 before image-to-video generation. |
| 6 | **Flickering reflections on glass or water** | No lighting anchor in prompt | Specify 'steady overcast daylight' or 'constant studio key light, no flicker'. |

## Escalation Checklist

When an input still produces artifacts after applying the table above:
1. **Inspect the raw source** before any conversion — confirm it has not been re-compressed multiple times by messaging apps or social downloads.
2. **Isolate one variable at a time** — test a 5-second clip, single crop, or single icon before re-running a full batch.
3. **Cross-check delivery specs** against [PicVideo Verification Methodology](https://picvideo.net/methodology) and test in the actual target player, slicer, browser, or print preflight tool.
