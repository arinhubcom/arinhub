# Execution and QA checklist

Part of the production prompt in [_prompt.md](_prompt.md).

## 5. EXECUTION & QA CHECKLIST

- Confirm `agent-browser --version` ≥ 0.45.0 (each dot-separated part compares as an integer, so 0.6.0 is older; upgrade as [_capture.md](_capture.md) says), Antigravity ≥ 2.26.0, `edge-tts` 7.x, and `ffmpeg` with `libx264`.
- Build `demo_workspace/` with `make_workspace.py`, with files that hold the facts each demo shows, and rebuild it and start a new Antigravity conversation before every take.
- Capture `demos/demo1.mp4`–`demo3.mp4` in the mobile view of `set device "iPhone 14"` (390×844, scale 3, touch) in a Chrome with real device scale 3, answering with `tap` (or use the HTML/CSS fallback).
- Check that each clip shows the web app's mobile layout and no mouse pointer.
- Check in the first capture that the phone shows the `/grill-me` question card; if it differs from the desktop App card, match the visuals and the fallback to what the phone shows.
- Check that scenes 3–5 were rewritten from the clips before TTS: every claim in their `Voiceover` matches a kept frame and its `demos/demoN.notes.md`.
- Generate `sceneX.mp3` + word-level `sceneX.srt` from `Voiceover` (`+5%`), measure durations with `ffprobe`, and compute scene frame ranges so the total lands between 85 s and 105 s (hard cap `< 120.0 s`).
- Check that every `Subtitles` string equals its `Voiceover` after the token map; any other difference is a bug.
- Check that no phonetic phrase (`gril mí`, `skils`, `tečka es há`, any letter case) appears in the rendered DOM; match whole phrases, because `/grill-me` and `vygrilovat` contain `gril`.
- Mix voiceover at `-14 LUFS` with subtle UI sound effects (soft whooshes, gentle tap clicks) at `-28 LUFS`. Generate the effects with `ffmpeg` or use CC0 files, and list each source and license in `sfx/LICENSES.md`.
- Render `grill-me-short.mp4` via `hyperframes`, check with `ffprobe` that it is 1080×1920, 60 fps, and shorter than 120.0 s.
- Check in the render that each tap ripple lands on the element it tapped, at the moment the tap changes it.
- Extract 6 keyframes (one per scene) into `keyframes/` with `ffmpeg`, overlay Google's vertical safe zone PNG on each, and check that captions and readable UI text sit inside the safe box, mobile text is readable, and Czech diacritics render.
- Check that `git status` lists no new file except sources you mean to commit (the prompt parts, `make_workspace.py`, the `hyperframes` composition, `assets/fonts/`, `sfx/LICENSES.md`); add a root `.gitignore` rule for any other generated file it lists.
