---
name: quantified-video-prompt
description: Write AI video prompts as measurable blueprints — coordinates, percentages, seconds, angles — with frame-level acceptance checks. Use for image-to-video, short clips, and repeatable character shots.
---

# Quantified Video Prompt / 量化视频提示词

## Core principle / 核心原则
No adjectives, only measurements. Every word must convert to a coordinate, percentage, second, angle, or brightness difference — or be deleted.
提示词不写形容词，写施工图：坐标%、秒数、角度、亮度差；不能换算就删。
Example: "moody" → light azimuth + left/right face brightness difference % + background blur level. "Relaxed" → shoulder drop cm + breath cycle s + blink interval s.

## Measure first / 先量硬数据
1. Probe the source: duration, resolution, fps, codec, audio (ffprobe).
2. Find hard cuts with scene detection (ffmpeg). For long takes without cuts, pick a continuation frame at 8.0–9.5s with minimal motion and eyes open.
3. Overlay a 10% grid on keyframes; record head-top / eyes / chin as percentages. Compare background pixel shift to tell camera motion from subject motion.
4. First-frame de-risking: no watermark, no text, no closed eyes — step back ~0.2s for an eyes-open frame.

## Three templates / 三类模板
**A. Micro-physiology (near-static close-up):** subject coordinates %, light angle, brightness difference %, breath cycle s, blink interval s, hair sway mm, blur level, deliberate micro-flaws (single-eye blink, stray hair, light noise), duration s.
**B. One strong verb (one core action per segment):** start coordinates %, motion path, peak moment s, end coordinates %, camera move (fixed/push/pan + amplitude), occlusion-frame moment s.
**C. Hard cut:** cut moment s, occluder, segment-1 end frame = segment-2 first frame, each segment 3–5s, identical encode parameters for concat.

## Director checks / 导演式验收
- Confirm dialogue duration and camera move before generating; lock character with three-view turnaround; lock accent/voice.
- Relay segments by last-frame → first-frame; inspect first/middle/last frames of every segment.
- Acceptance: real playback check — no morphing artifacts, no watermark, eyes open on frame one, audio aligned, plain-English lowercase filenames.

## Platform boundaries / 平台边界
Single clip ≤10s (pre-trim longer), strip audio and re-lay it aligned, native caps (e.g. 720p/24fps) respected with upscale in post, avoid known artifact triggers (crossbody bags, large mirrors, >360° spinning skirts, complex hand close-ups, long lip-sync dialogue, large-group dance seams).

## Rework diagnosis / 返工诊断
Output: failure timeline, root cause pinned to a prompt line, line-level replacement, full revised prompt, platform-boundary warning. Change one variable at a time. "Try again" is not a diagnosis. / 单变量返工，根因定位到行，禁空话。

## Compliance / 合规
Original work only; label AI-generated content where the platform requires; no politics/military/illegal content; no impersonation; only use voices/faces you own or are licensed for. / 原创、AI标识、不冒充、肖像声音须授权。

## Disclaimer / 免责声明
Method guidance only. No guarantee of views, followers, or income. / 仅提供方法学习，不保证播放、涨粉或收益。
