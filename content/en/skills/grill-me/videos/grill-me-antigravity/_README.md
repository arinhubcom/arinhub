# Video: grill-me in Antigravity

This folder holds the production prompt for an 85–105 second YouTube Short in English. The Short shows the `/grill-me` command in Antigravity, Google's AI app, through three everyday demos on a phone. An AI agent reads the prompt and builds the whole video. The Czech version lives in `content/cs/skills/grill-me/videos/grill-me-antigravity/`.

## Files

| File | What it holds |
| --- | --- |
| 🧭 [`_prompt.md`](_prompt.md) | The task and the order to read the parts in |
| 📌 [`_facts-and-specs.md`](_facts-and-specs.md) | Checked facts, video size, colors, fonts, safe zones |
| 🎬 [`_capture.md`](_capture.md) | Sample files and the phone recording of the demos |
| 🎙️ [`_audio-and-script.md`](_audio-and-script.md) | Voice, subtitles, and the script of six scenes |
| ✅ [`_qa-checklist.md`](_qa-checklist.md) | Checks to run before the video counts as done |

## Workflow

```mermaid
flowchart TD
    A("Check tool versions:<br/>agent-browser,<br/>Antigravity, edge-tts,<br/>ffmpeg") --> B("Build demo_workspace/<br/>with<br/>make_workspace.py")
    B --> C("Open it in Antigravity;<br/>turn on Remote Control")
    C --> D("Start Chrome, sign in<br/>by hand, then set<br/>device iPhone 14")
    D --> E{"Signed in, session<br/>reachable, and the<br/>first take shows<br/>a card that a tap<br/>can answer?"}
    E -- yes --> F("Record demos 1 to 3<br/>with tap; rebuild<br/>the workspace before<br/>every take")
    E -- no --> G("Fallback: build the<br/>HTML/CSS phone chat;<br/>keep the draft scripts")
    F --> H("Rewrite Voiceover<br/>and Subtitles of<br/>scenes 3 to 5<br/>from the clips")
    H --> I("Generate voice and<br/>word timing with<br/>edge-tts")
    G --> I
    I --> J("Trim each clip to<br/>its scene's<br/>measured length")
    J --> K("Compose in<br/>hyperframes: captions,<br/>tap ripples, sound")
    K --> L("Render<br/>grill-me-short.mp4")
    L --> M("Run the QA checklist")
```

1. Check that each tool has the version the prompt needs.
2. Build the sample folders from a script, never from your own files.
3. Open the sample folders in Antigravity and turn on Remote Control.
4. Open Chrome in an emulated iPhone 14 view and sign in to Google.
5. Choose the path: record the real app, or build a look-alike phone chat when sign-in fails, no Remote Control session is reachable, or no card shows that a tap can answer.
6. Record each demo with taps, starting from fresh sample files every time.
7. Rewrite the demo scenes so the voice says only what the clips show.
8. Turn the script into speech and word-by-word subtitle timing.
9. Cut each clip to the length of its spoken scene.
10. Put clips, captions, taps, and sound together.
11. Render the video file.
12. Run the checklist before you call the video done.
