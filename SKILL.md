---
name: video-suite
description: "【剪辑总控】含视频文案、分镜、素材检索/下载、素材分析、文案-素材匹配、粗剪方案、顺序素材包、剪映/CapCut 草稿、字幕、FFmpeg、影视/短剧/热点/外语视频中文本地化。"
---

# Video Suite

Use this skill as the main router for video work. Keep the active workflow centered on one chain:

`write script -> plan visuals -> search assets -> analyze assets -> map script to assets -> rough cut/review`

Specialized skills and external projects are supporting tools. Load them only when the current phase needs them.

## Main Workflow

1. Write or refine the script.
   - Decide angle, title, audience, rhythm, and the intended delivery format.
   - Save durable outputs under `文案/`, usually `script.md`, `title_angle.md`, and source notes.

2. Convert script lines into visual needs.
   - Split the script into short beats or line IDs.
   - For each line, define concrete visual keywords, evidence needs, emotion, priority, duration, and avoid-list.
   - Save as `分镜/shot_plan.json` or a reviewable table.

3. Search, download, or collect assets.
   - Search by visual need, not by vague topic words.
   - Track source URL, intended script cue, license/risk, and download failures.
   - Use `人工下载队列.md` when platform protection blocks automated download.

4. Analyze assets before cutting.
   - Inventory video, image, audio, subtitle, and document assets.
   - Extract frames/thumbnails, transcribe speech when relevant, and tag visible objects, action, setting, emotion, defects, source type, and likely use.
   - Save `分析/assets_index.json`, `分析/asset_tags.json`, transcripts, scene segments, and notes.

5. Match script to actual assets.
   - Generate `粗剪/shot_point.json`: exact source file, in/out timestamp, crop, speed, transition, audio handling, subtitle handling, cleanup note, match reason, and backup candidates.
   - If no asset fits a script beat, mark `missing_shots` instead of forcing a weak match.

6. Produce rough cut or manual handoff.
   - Render a rough MP4 only after the recipe exists.
   - When the user will edit manually, prioritize `素材/粗剪顺序素材/` plus a CSV/JSON manifest over polishing a preview.
   - For JianYing/CapCut, generate the draft after `shot_point.json` or a stable manifest exists.

7. Review before calling it done.
   - Check story continuity, visual-script match, shot variety, rhythm, music/dialogue conflict, subtitle overlap, dirty footage, repeated material, and weak semantic matches.
   - Save `粗剪/reviewer_report.md` or equivalent QA notes.

## Core Artifacts

- `文案/script.md`: final or working narration/script.
- `分镜/shot_plan.json`: narrative plan; what each script beat needs visually and why.
- `分析/assets_index.json`: what assets exist and what they can express.
- `粗剪/shot_point.json`: executable edit decisions using real files and timestamps.
- `粗剪/reviewer_report.md`: issues and fixes after rough-cut review.
- `素材/粗剪顺序素材/`: ordered handoff folder for manual editing.

### `shot_plan` Contract

Use `shot_plan` for intent, not exact files:

- `line_id`
- `script`
- `visual_need`
- `visual_keywords`
- `emotion`
- `duration_sec`
- `priority`
- `why_needed`
- `avoid`

### `shot_point` Contract

Use `shot_point` for executable edit decisions:

- `line_id`
- `source_file`
- `timestamp`
- `crop_ratio`
- `crop_note`
- `audio_handling`
- `subtitle_handling`
- `cleanup_note`
- `match_reason`
- `backup_candidates`

## Specialist Routing

Read only the specialist needed for the current phase.

| Need | Specialist |
|---|---|
| JianYing/CapCut draft, subtitles, voiceover, BGM, export | `<CODEX_HOME>\skills.archive\active-2026-05-25\video\jianying-editor-skill\SKILL.md` |
| GUI editor CLI harness | `<CODEX_HOME>\skills.archive\active-2026-05-25\video\cli-anything\SKILL.md` |
| Social-hotspot commentary workflow | `<CODEX_HOME>\skills.archive\active-2026-05-25\video\social-hotspot-video-editing\SKILL.md` |
| Download queue and public material downloader | `<CODEX_HOME>\skills.archive\active-2026-05-25\video\video-kit-downloader\SKILL.md` |
| Subtitle generation, correction, burn-in | `<AGENTS_HOME>\skills.archive\active-2026-05-25\video\videocut-subtitle\SKILL.md` |
| FFmpeg transform, extraction, concat, compression | `<AGENTS_HOME>\skills.archive\active-2026-05-25\video\ffmpeg\SKILL.md` |
| Foreign-video Chinese localization | `<CODEX_HOME>\skills.archive\active-2026-05-25\video\video-Zebra-china\SKILL.md` |
| Generic AI-assisted video editing | `<AGENTS_HOME>\skills.archive\active-2026-05-25\video\video-editing\SKILL.md` |

## Backend Routing

Treat these as optional engines behind the main workflow.

| Task | Prefer |
|---|---|
| Chinese film/TV/anime/short-drama narration pipeline | `<VIDEO_TOOLS_ROOT>\27_NarratoAI` |
| JianYing/CapCut editable draft | `<VIDEO_TOOLS_ROOT>\28_jianying-editor-skill` |
| Long-source deconstruction, music sync, character/object montage | `<VIDEO_TOOLS_ROOT>\29_CutClaw` |
| Lightweight scene splitting, OCR/source-subtitle hints, audio activity | `<VIDEO_TOOLS_ROOT>\30_video-auto-cut` |
| Transcript/query based clip search | `<VIDEO_TOOLS_ROOT>\31_Clip-Anything` |
| Visual-prompt moment search / supercut | `<VIDEO_TOOLS_ROOT>\32_supercut` |
| Premium HTML/data-dashboard explainer animation | `<PROJECT_ROOT>\tools\external\HyperFrames` |

## Working Rules

- Keep the main chain short. Do not start by enumerating every tool.
- Prefer evidence-backed visuals over generic B-roll.
- Dirty footage may be usable if the semantic match is strong and cleanup is practical; record cleanup decisions in `shot_point`.
- Do not invent timestamps. Use timestamps from subtitles, ASR, frame analysis, scene cuts, or verified candidate ranges.
- Do not treat prompt-search clips as final edits. Promote accepted candidates into `shot_point` and review them.
- For manual editing, ordered assets plus a manifest are often more valuable than a polished rough MP4.
- Preserve intermediate artifacts so the project can be revised without redoing analysis.

## Reference Files

- Full previous long-form routing and backend notes are preserved at `references/legacy-full-video-suite.md`. Read it only when a detailed backend command, license note, or older workflow is needed.
