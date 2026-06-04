---
name: video-suite
description: "【剪辑总控】视频剪辑、剪映/CapCut、CLI-Anything 剪映 harness、FFmpeg、Remotion 讲解动画、字幕、本地化、素材下载、素材理解、影视长素材解构、音乐踩点、shot_plan/shot_point、文案/录音/空镜合成、关键词素材整理、粗剪、精剪和顺序素材交付的总入口。"
---

# Video Suite

Use this suite for anything related to video editing and production: JianYing/CapCut automation, CLI-Anything harnesses for editors, FFmpeg processing, Remotion explainers, subtitles, localization, source-driven editing, script-driven editing, media downloading, and video workflow design.

Archived Codex specialist skills:

`<CODEX_HOME>\skills.archive\active-2026-05-25\video\`

Archived external agent skills:

`<AGENTS_HOME>\skills.archive\active-2026-05-25\video\`

Specialists:

- `jianying-editor-skill`：剪映/JianYing 草稿生成、素材导入、字幕、配乐、导出自动化参考。
- `cli-anything`：用于把剪映、Kdenlive、Shotcut 等 GUI 剪辑软件包装成 CLI harness。
- `ffmpeg`：视频/音频转码、压缩、抽音频、尺寸调整和媒体预处理。
- `video-editing`：AI 辅助视频剪辑流程，从原始素材到成片精修。
- `videocut-subtitle`：字幕生成、校对和烧录。
- `social-hotspot-video-editing`：社会热点视频脚本、素材、字幕和剪辑流程。
- `video-editing-orchestrator`：视频剪辑总控，统筹下载、转录、字幕、素材理解、粗剪、精剪和渲染。
- `video-kit-downloader`：公共素材下载和失败链接整理。
- `video-workflow`：视频工作流设计。
- `video-Zebra-china`：外语视频中文化、本地化、中文字幕和中文配音流程。

When a task clearly matches one specialist, read that archived `SKILL.md` and follow its workflow. For JianYing/CapCut automation, prefer `jianying-editor-skill`; if the user asks for a durable command-line interface, combine it with `cli-anything`.

## Integrated Video-Editing Principles

Absorb useful ideas from `znyupup/ai-video-editing-skill`, `znyupup/knowledge-explainer-skill`, `znyupup/pro-video-composer`, `linyqh/NarratoAI`, `luoluoluo22/jianying-editor-skill`, `GVCLab/CutClaw`, `Routhleck/video-auto-cut`, `SamurAIGPT/Clip-Anything`, and `cdaein/supercut` into the same core workflow. Do not bolt them on as separate entry modes.

Global reference/backend library:

`<VIDEO_TOOLS_ROOT>`

Downloaded external backends:

- `<VIDEO_TOOLS_ROOT>\27_NarratoAI`
- `<VIDEO_TOOLS_ROOT>\28_jianying-editor-skill`
- `<VIDEO_TOOLS_ROOT>\29_CutClaw`
- `<VIDEO_TOOLS_ROOT>\30_video-auto-cut`
- `<VIDEO_TOOLS_ROOT>\31_Clip-Anything`
- `<VIDEO_TOOLS_ROOT>\32_supercut`

Project-local backend copies may also exist under `<project>\tools\external\CutClaw` and `<project>\tools\external\HyperFrames`. Prefer a project-local copy when it exists and contains project-specific dependencies or cached outputs; otherwise use the global reference/backend path.

Treat these as optional backends and method libraries, not merely reading material. When the user asks for film/anime commentary, long-footage editing, music-synchronized montage, character/object montage, prompt-based moment search, or JianYing draft handoff, prefer running or adapting the relevant backend before reimplementing missing capabilities.

License boundary:

- `NarratoAI` is Modified MIT - Non-Commercial Use Only. Use it as a non-commercial research/backend reference unless the user has appropriate permission.
- `jianying-editor-skill` and `Clip-Anything` are MIT.
- `CutClaw`, `video-auto-cut`, and `supercut` did not include a standalone LICENSE file in the cloned repositories. Prefer external invocation and workflow-level adaptation rather than copying source.

### Backend Routing

| Need | Prefer | Bridge output |
|---|---|---|
| Film/short-drama/anime narration from long source | `27_NarratoAI` + local material workflow | `文案/`, `字幕/`, `粗剪/narratoai_*`, `shot_point.json` |
| JianYing/CapCut draft, subtitles, voiceover, BGM, export | `28_jianying-editor-skill` | JianYing draft plus project-local script and manifest |
| Hours-long montage, music sync, character/object/location reel | `29_CutClaw` | `分镜/shot_plan.json`, `粗剪/shot_point.json`, reviewer report |
| Mechanical scene splitting, audio activity, OCR/source-subtitle hints | `30_video-auto-cut` | `分析/scene_segments.json`, `asset_tags.json` |
| Transcript/query based prompt clipping | `31_Clip-Anything` | candidate ranges merged into `shot_point.json` |
| Gemini visual prompt moment search / supercut | `32_supercut` | timestamp text, cliplist, rendered preview, `shot_point.json` |

### Material Understanding

Treat every project as eventually material-driven, even when it starts from a script. Before cutting, build a real material view:

- Inventory all video, image, audio, subtitle, and document assets.
- Extract representative frames or thumbnails from videos.
- Transcribe speech when speech affects selection, timing, or meaning.
- Tag assets by visible objects, actions, setting, cleanliness, source type, likely use, and unusable defects.
- Detect obvious duplicates, shaky/noisy sections, source subtitles, platform UI, talking heads, review/presenter shots, bad crops, and low-resolution clips.
- Keep structured indexes such as `assets_index.json`, `asset_tags.json`, or CSV equivalents so later rough cuts are not rebuilt from memory.
- For long footage and film/TV material, follow the CutClaw-style deconstruction pattern: split video into shots/scenes, sample representative frames, generate captions, attach subtitles/dialogue when available, and cache all analysis so future edits can reuse it.

### Edit Planning And Composition

Make rough cuts and shot lists as editable recipes, not one-off renders:

- Split script or source material into scenes with intended meaning, visual keywords, duration, and priority.
- Align narration or existing voice tracks with ASR when audio exists; use the timing to guide scene lengths.
- Map every scene to candidate assets and note why the asset matches.
- Generate a storyboard table or lightweight HTML preview when the user needs to review many scenes.
- Render rough MP4s only after the decision table/recipe exists.
- Validate with `ffprobe` and sampled frames; check timing, blank frames, bad crops, subtitle overlap, reused assets, and keyword mismatch.
- Preserve a runnable recipe: decisions CSV/JSON, concat list, generated card props, source offsets, and output paths.
- Borrow CutClaw's `shot_plan` and `shot_point` separation:
  - `shot_plan`: the narrative purpose, scene type, visual target, rhythm, duration, and why a shot is needed.
  - `shot_point`: the exact source file, in/out timestamp, crop, speed, transition, audio/silence handling, and replacement candidates.
- For film editing, support both object-centric instructions such as "find all shots of a character/object/location" and narrative-driven instructions such as "build a breakup-to-reunion emotional arc".
- Treat the first rough cut as a hypothesis. Run a reviewer pass that checks story continuity, emotional progression, shot variety, rhythm, music alignment, dialogue conflicts, and whether any selected shot is visually weak or semantically lazy.

### Explainer Visuals

Upgrade PPT-like cards into actual explainer assets when they carry meaning:

- Use static cards only as placeholders, labels, or quick review aids.
- Use HTML/CSS/JS, HyperFrames, Remotion/React, Canvas, GSAP, Lottie, or Three.js style animated components for timelines, maps, supply chains, price/quantity bars, comparisons, process flows, risk labels, formulas, and cause-effect diagrams.
- Keep generated explainers reusable: store source markdown/props/component notes, rendered MP4s, and screenshots.
- Mix explainer clips with real footage; do not let abstract cards replace concrete material when concrete material exists.
- For premium explainers, target the feel of a running interface, dashboard, control system, evidence viewer, or data product. Avoid one-slide-at-a-time PPT aesthetics.

### Material Cleanup

When useful footage is visually dirty, repair it before discarding it:

- Crop/zoom to remove watermarks, subtitles, comment boxes, and platform UI.
- Use blurred-matte backgrounds when a clean center crop would otherwise leave empty edges.
- Use this project's subtitles or lower-third design to cover source subtitles only when it still looks intentional.
- Prefer clean upstream footage, but keep strong keyword matches when cleanup makes them acceptable.
- For cinematic or social-platform aspect ratios, use content-aware cropping principles: identify the main subject/action, choose a crop ratio such as 16:9, 9:16, 1:1, or 4:5, and record crop decisions in the recipe so they can be changed later.

### Music And Rhythm Editing

When the target video depends on music, rhythm, or cinematic pacing, borrow CutClaw's music-aware editing approach:

- Analyze the music before cutting: beats, downbeats, energy shifts, verse/chorus/drop, quiet sections, and phrase boundaries.
- Build timeline segments from the music structure instead of forcing shots onto arbitrary durations.
- Align action changes, emotional turns, title hits, B-roll switches, and montage cuts to beat or phrase changes when it helps the style.
- Do not over-cut dialogue-heavy or knowledge-explainer videos only because beats exist; let narration clarity override music.
- Keep a `music_segments.json` or equivalent table with start/end, energy, intended shot density, and notes.

### Film And Long-Footage Workflow

For films, TV episodes, vlogs, documentaries, event footage, or hours-long source material, use a CutClaw-inspired but project-local workflow:

1. Deconstruct source footage into shots, scenes, captions, subtitles, characters/objects/locations, and audio/music segments.
2. Cache analysis outputs under the project so repeated edits do not reprocess the same long files.
3. Convert the user's editing intent into `shot_plan`: story beats, characters, emotions, visual motifs, rhythm, duration, and must-avoid material.
4. Convert `shot_plan` into `shot_point`: exact source timestamps, crop ratios, speed changes, transitions, and backup candidates.
5. Render a rough cut from the recipe.
6. Run reviewer checks before calling it done: narrative coherence, visual variety, shot cleanliness, music sync, subtitle/dialogue conflicts, pacing, repeated material, and weak semantic matches.
7. Preserve all intermediate artifacts so the user can manually refine the edit in JianYing/CapCut or another editor.

### Full NarratoAI Backend

Use the downloaded NarratoAI project when the task is specifically Chinese film/TV/anime/short-drama narration and the user wants an end-to-end commentary pipeline rather than only a rough FFmpeg edit.

Best-fit tasks:

- Long source material needs subtitle/plot extraction, narration writing, voiceover, subtitles, and rough render in one workflow.
- Short-drama or anime commentary where each narration line compresses several consecutive actions, motives, and reactions.
- Experiments comparing this suite's project-local `shot_plan`/`shot_point` flow with a productized WebUI workflow.

Local project path:

`<VIDEO_TOOLS_ROOT>\27_NarratoAI`

Setup/run command:

```powershell
cd "<VIDEO_TOOLS_ROOT>\27_NarratoAI"
pip install -r requirements.txt
Copy-Item config.example.toml config.toml
streamlit run webui.py --server.maxUploadSize=2048
```

Useful modules to study or adapt:

- `app/services/SDE/short_drama_explanation.py`: subtitle-to-plot and short-drama narration analysis.
- `app/services/prompts/`: prompt registry for documentary and short-drama narration/editing.
- `app/services/fun_asr_subtitle.py`: Fun-ASR upload, polling, and SRT conversion.
- `app/services/clip_video.py`: timestamp-driven clip extraction with hardware/software FFmpeg fallback.
- `app/services/voice.py`, `audio_merger.py`, `subtitle.py`, `merger_video.py`: TTS, voice timeline, subtitles, and final merge.
- `app/services/jianying_task.py`: JianYing draft export ideas.

Bridge NarratoAI outputs back into this suite:

- Store generated plot/script as `文案/narratoai_script.json` and a cleaned human script as `文案/script.md`.
- Convert selected timestamps into `粗剪/shot_point.json`, preserving NarratoAI's original timestamp and narration text.
- Copy generated SRT/ASS into `字幕/`.
- Put rendered preview clips under `粗剪/narratoai_clips/` and merged previews under `粗剪/`.
- If exporting to JianYing, keep the project-local script that created the draft and a manifest under `粗剪/jianying/`.

Operational rule:

Because NarratoAI is non-commercial licensed, do not merge its source into first-party scripts for public/commercial reuse. Prefer invoking it as an external backend, or reimplement only workflow ideas with clean project-local code.

### JianYing / CapCut Draft Backend

Use the downloaded upstream `jianying-editor-skill` when the output should become an editable JianYing/CapCut draft, or when a workflow needs native-style subtitles, voiceover, BGM, transitions, keyframes, smart zoom, web-to-video, or automated export.

Local upstream path:

`<VIDEO_TOOLS_ROOT>\28_jianying-editor-skill`

Important pieces:

- `scripts/jy_wrapper.py` and `scripts/core/`: `JyProject` wrapper and media/text/VFX operations.
- `scripts/draft_inspector.py`: draft listing, summary, and structure inspection.
- `scripts/asset_search.py`, `cloud_manager.py`, `sync_jy_assets.py`: JianYing cloud assets, music, filters, text styles, effects.
- `scripts/universal_tts.py`: local/system/cloud TTS helper.
- `scripts/smart_rough_cut.py`, `smart_zoomer.py`, `web_recorder.py`: rough-cut helpers, screen-recording, and zoom automation.
- `scripts/auto_exporter.py`: export automation; note upstream says stable auto export depends on JianYing 5.9 or lower.

Rules when using this backend:

- Keep business scripts in the user's current project, not inside the skill repository.
- Always validate that the draft folder exists, `project.save()` completed, and expected video/audio/subtitle tracks exist.
- Use it after `shot_point.json` or a script/asset manifest is already stable; do not use JianYing draft generation as the first analysis step.

### Full CutClaw Backend

Use the bundled CutClaw project as an intact backend when the task benefits from its complete pipeline. Do not reduce it to a summary when the user wants the whole toolchain.

Best-fit tasks:

- Film/TV montage from one or more long source files.
- Music-synchronized edits, emotional trailers, character reels, object/location montages, or cinematic B-roll cuts.
- One-instruction edits where the user provides video, music, and a style/narrative instruction.
- Projects where missing shot detection, ASR, beat detection, reviewer agents, or smart cropping would weaken the result.

Local project path:

`<VIDEO_TOOLS_ROOT>\29_CutClaw`

Native CutClaw structure:

- `resource/video/`: source `.mp4` or `.mkv` files.
- `resource/audio/`: music `.mp3` or `.wav` files.
- `resource/subtitle/`: optional `.srt` files to skip or guide ASR.
- `src/`: deconstruction, audio analysis, screenwriter/editor/reviewer pipeline.
- `render/`: rendering from `shot_plan` and `shot_point`.
- `app.py`: Streamlit UI.
- `local_run.py`: CLI pipeline.

Setup requirements:

- Python 3.12 environment.
- `pip install -r requirements.txt` inside the CutClaw folder.
- `ffmpeg` available in `PATH`.
- API configuration for LiteLLM-backed video/audio/agent models when cloud models are used.
- GPU/NVDEC is recommended for long footage, but CPU fallback is acceptable for smaller tests.

UI run command:

```powershell
cd "<VIDEO_TOOLS_ROOT>\29_CutClaw"
streamlit run app.py
```

CLI run command:

```powershell
cd "<VIDEO_TOOLS_ROOT>\29_CutClaw"
python local_run.py --Video_Path "resource/video/input.mp4" --Audio_Path "resource/audio/music.mp3" --Instruction "editing instruction"
```

Manual render command:

```powershell
cd "<VIDEO_TOOLS_ROOT>\29_CutClaw"
python render/render_video.py --shot-plan "Output/<video_audio>/shot_plan_*.json" --shot-json "Output/<video_audio>/shot_point_*.json" --video "resource/video/input.mp4" --audio "resource/audio/music.mp3" --output "output/final.mp4" --crop-ratio "9:16" --no-labels --render-hook-dialogue
```

Important CutClaw config knobs:

- `--config.VIDEO_FPS 2`: sampling FPS for preprocessing.
- `--config.MAIN_CHARACTER_NAME "Name"`: protagonist for character-centric edits.
- `--config.ASR_BACKEND litellm` or `whisper_cpp`: ASR backend.
- `--config.AUDIO_MIN_SEGMENT_DURATION 3.0` and `--config.AUDIO_MAX_SEGMENT_DURATION 5.0`: music segment lengths.
- `--config.AUDIO_DETECTION_METHODS downbeat,pitch,mel_energy`: music structure signals.
- `--config.PARALLEL_SHOT_MAX_WORKERS 4`: parallel shot selection.
- `--config.AUDIO_TOTAL_SHOTS 50`: target number of shots.

Bridge CutClaw outputs back into this workflow:

- Copy or reference CutClaw `shot_plan_*.json` as `分镜/shot_plan.json`.
- Copy or reference CutClaw `shot_point_*.json` as `粗剪/shot_point.json`.
- Put rendered previews under `粗剪/`.
- Export used source clips into `素材/粗剪顺序素材/` when the user will manually edit.
- Write a reviewer summary under `粗剪/reviewer_report.md`.
- Preserve CutClaw's own cache/output folders so repeated film edits do not reprocess the same source.

Operational rule:

If a full CutClaw run is blocked by missing dependencies, missing API keys, GPU/runtime issues, or platform limitations, do not silently fall back to a weaker hand-rolled version. Record the blocker, preserve what was completed, and ask whether to install/configure the missing dependency or continue with the local lightweight workflow.

### Scene Splitting And Prompt Moment Search Backends

Use these as narrow backends for material understanding and clip discovery:

- `<VIDEO_TOOLS_ROOT>\30_video-auto-cut`: reference for PySceneDetect scene cuts, Spleeter-based voice/music activity, PaddleOCR source-subtitle checks, and face-cover heuristics.
- `<VIDEO_TOOLS_ROOT>\31_Clip-Anything`: reference for Whisper transcript extraction plus LLM selection of complete conversational ranges.
- `<VIDEO_TOOLS_ROOT>\32_supercut`: Gemini-based visual prompt timestamp search and FFmpeg cliplist rendering.

Use `video-auto-cut` ideas when source material lacks subtitles or a lightweight scene index is needed before VLM analysis. Use `Clip-Anything` or `supercut` when the user's instruction is query-shaped, such as "find every scene where the character looks betrayed" or "make a montage of doors opening".

Bridge outputs:

- Save mechanical cuts as `分析/scene_segments.json`.
- Save prompt-matched candidates as `分析/prompt_hits.json`.
- Promote accepted candidates into `粗剪/shot_point.json`.
- Keep generated `timestamps.txt`, clip lists, or preview MP4s under `粗剪/prompt_search/`.

Operational rule:

Do not treat prompt-search rendered clips as final edits. They are candidate retrieval results; run the normal reviewer pass before final rough cuts.

### Full HyperFrames / HTML-Video Backend

Use the bundled HyperFrames project when the user wants premium explanation animation, dashboard-style videos, HTML-to-video, data visualization videos, or when a reference looks like a running web interface rather than a slide deck.

Known local project path:

`<PROJECT_ROOT>\tools\external\HyperFrames`

Best-fit tasks:

- HTML/data-dashboard style explainer animation.
- Animated evidence panels, label scanners, timelines, process consoles, map routes, comparison matrices, UI walkthroughs, and data boards.
- Videos where charts, UI states, screenshots, code, product pages, or documents should look like a real interactive system.
- Agent-authored video compositions that need deterministic MP4 rendering.

Primary rule:

Do not make rough PPT cards when an HTML/Canvas/GSAP/HyperFrames-style composition would express the idea better. A polished explainer should feel like a working interface or motion-graphics system, not a decorated static slide.

Manual commands:

```powershell
cd "<PROJECT_ROOT>\tools\external\HyperFrames"
npx hyperframes init my-video
cd my-video
npx hyperframes preview
npx hyperframes render
```

Requirements:

- Node.js >= 22.
- FFmpeg.
- Use project-local assets and output rendered MP4s back into `粗剪/generated_explainers/` or `素材/粗剪顺序素材/`.

Animation quality gates:

- Each explainer must declare its visual model before generation: dashboard, evidence viewer, map, timeline, label scanner, comparison matrix, process console, editor UI, or system overview.
- Each explainer should have at least three visual layers: environment/background, information structure, and animated emphasis.
- Use concrete assets whenever possible: screenshots, labels, menus, maps, packaging, source frames, charts, code, product pages, or UI recordings.
- Use motion for meaning: scan, flow, reveal, selection, sorting, routing, filtering, state transition, or comparison.
- Avoid repeated identical layouts across many script beats.
- If the result looks like simple PPT, reject it and redesign the visual model before rendering.

### Manual Handoff

When the user will manually edit, treat the rough cut as exploration and the ordered asset folder as the real deliverable:

- Copy every used asset in actual timeline order into one folder.
- Name files like `001-标签.ext`, `002-标签.ext`.
- Duplicate repeated assets by occurrence so the folder can be followed linearly.
- Include a manifest with order, shot id, clip id, source path, source offset, script cue, visual keyword, and notes.
- Do not spend time polishing the rough MP4 if the user needs a better material bin.

## Hotspot Commentary Workflow

For Chinese social-hotspot commentary videos, use this lean workflow unless the user gives a different process. This is one workflow inside video-suite, not the boundary of the skill.

1. Use `https://tophub.today/hot` 的“榜中榜” as the default hotspot source. Do not overbuild hotspot aggregation when the user will choose the direction.
2. After the user picks a topic, research first, then decide the angle and title. For Zhihu-sourced topics, prioritize answers, images, data points, industry-chain details, and grounded language from the source material.
3. Write scripts with concrete evidence and natural phrasing. Avoid empty abstraction, oily titles, and repetitive rhetorical templates such as excessive “不是……而是……” structures.
4. Split the script into visual keywords before searching for footage. Treat keyword-to-picture match as the first rule; cleanliness is the second rule.
5. Search/download both videos and still images. Use video for fish ponds, factories, packaging lines, cold shelves, cooking, delivery, stores, logistics, and people/actions. Use screenshots/stills for labels, ingredient lists, menus, product pages, data, maps, packaging, and static evidence.
6. Avoid obvious second-creation talking-head or review footage in the timeline. If a source contains useful product, packaging, cooking, shelf, or scene footage, crop around the useful picture rather than using the presenter.
7. Dirty footage can be rescued when the visual keyword is strong:
   - crop/zoom to remove platform watermarks and source subtitles;
   - use a blurred-matte background with the clean crop centered;
   - place this project's subtitles over the source subtitle area when appropriate.
8. Replace static PPT-like cards with Remotion-style animated explainers when the idea deserves it: timelines, supply chains, before/after comparisons, price changes, maps, data bars, risk labels, or process flows.
9. Rough cuts are a thinking tool, not the final handoff. Use them to validate narration order, visual keyword coverage, and material gaps.
10. For user-led manual editing, deliver an ordered material folder after rough-cut exploration. Copy every used asset in actual timeline order into one folder and name files like `001-标签.ext`, `002-标签.ext`. Include a CSV manifest with order, source path, clip id, shot id, script cue, and notes.

## Explainer Animation Guidance

When a rough cut needs generated cards, avoid treating them as dead PPT slides by default.

- Use simple static cards only for temporary placeholders, labels, and quick review.
- Use Remotion/React-style components for key concepts: animated timeline, map route, supply chain path, decision tree, price/quantity bars, comparison table, before/after, cause-effect graph, risk scale, or process diagram.
- Keep generated explainers as reusable assets in `粗剪/generated_cards` or a project Remotion folder, and record their source markdown/props so they can be re-rendered.
- If the final edit is manual, export the explainer segments as normal ordered assets too.

Reference standard:

`分析/BV1HhGo6aE7v-参考视频动画分析.md`

For premium explainer visuals, do not generate same-looking title cards with text swapped. Build a visual system:

- First decide the visual model for each script beat: evidence viewer, dashboard, map, supply-chain console, comparison matrix, timeline, label scanner, risk panel, editing UI, or final system overview.
- Give every explainer at least three layers: background/system layer, information-structure layer, and animated emphasis layer.
- Embed concrete evidence whenever possible: screenshots, labels, menus, maps, packaging, data tables, product pages, source frames, or UI recordings.
- Use animation to show operation, scan, flow, reveal, comparison, selection, or status changes; avoid decorative entrance motion only.
- Keep text short and structural: labels, metrics, nodes, statuses, and numbers. Let narration carry full sentences.
- Do not reuse one card frame for many concepts. Shared visual language is fine; identical layout is not.
- Before generating, create a visual-model table that maps each script beat to its animation type, evidence assets, motion behavior, and intended viewer takeaway.

## Downloading And Failure Handling

Use the shared downloader:

```powershell
PowerShell -ExecutionPolicy Bypass -File "<VIDEO_KIT_SCRIPT>" "VIDEO_URL" -OutputDir "PROJECT_DIR\素材"
```

If one backend fails, try an appropriate alternative (`yt-dlp`, `you-get`, `gallery-dl`, or `f2`). If platform protection blocks the download, append a concise record to `PROJECT_DIR\人工下载队列.md` with the link, intended script cue, desired picture, and failure reason.

## Project Output Expectations

For a full video workflow, prefer producing these editable artifacts before any final render:

- `文案/`: script and title/angle notes.
- `分镜/`: storyboard, shot table, or storyboard preview.
- `分析/`: source notes, data points, transcripts, asset tags, and QA notes.
- `素材/`: raw downloads, screenshots, cleaned clips, generated explainers, and eventually one ordered handoff folder.
- `粗剪/`: rough cut decisions, generated card/explainer props, QA frames, rough MP4s, and runnable recipes.
- `人工下载队列.md`: links blocked by platform restrictions.

When the user says the rough cut is only for ideas or they will manually assemble the video, prioritize the ordered handoff folder over polishing a rough MP4.


