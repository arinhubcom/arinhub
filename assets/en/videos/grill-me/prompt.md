# TASK: Create a 85–105 s YouTube Short about the `/grill-me` command using `hyperframes`, `edge-tts`, and `agent-browser`

You are a Senior Motion Designer and AI Automation Engineer. Your goal is to capture, assemble, and render a dynamic vertical video (YouTube Short, target 85–105 seconds, hard cap `< 120.0 s`) in English that introduces the `/grill-me` command to **everyday, non-technical users** working over a local folder of their own files. Show 3 practical demos recorded in the mobile view of the Antigravity Remote Control web app (`https://antigravity.google.com`) without spending script time explaining remote control mechanics—keep 100% of the narrative focused on `/grill-me` and say it is built into Antigravity, and that other AI tools can get it for free through `skills.sh`.

Work inside this folder (`assets/en/videos/grill-me/`); every relative path below starts here. Never commit `demo_workspace/`, raw recordings, or rendered video files, and keep the signed-in browser profile outside the repository. The Czech version of this video is specified in `assets/cs/videos/grill-me/prompt.md`.

---

## 0. FACTS THIS PROMPT RELIES ON (verified 2026-11-29)

- Antigravity has a built-in `/grill-me` command ([docs](https://antigravity.google/docs/commands/grill-me/)) in the Antigravity App, CLI, IDE, and IDE extensions:
  - It explores the files first and asks only what the files cannot answer.
  - It asks **one question at a time**; each answer shapes the next question.
  - In the App, each question is a card above the message box: numbered answers, the recommended one first and marked `(Recommended)`, then `Other (write your answer)`, **Skip**, and **Submit**. The close button (**X**) cancels the interview.
  - When no open question remains, the agent continues with the task using the answers.
- For other AI tools, the same idea ships as the free (MIT) `grill-me` skill in [`mattpocock/skills`](https://github.com/mattpocock/skills), installed through `skills.sh`: `npx skills add mattpocock/skills --skill grill-me grilling` (its `grill-me` only calls `grilling`, so install both). It behaves differently (a numbered round of questions, answered by typing), so never show it in the Antigravity demos.
- Antigravity Remote Control: enable it in the desktop app (Settings > Application > Enable Remote Control) or run `agy --remote-control` in the workspace, then open `https://antigravity.google.com` signed in with the same Google Account ([docs](https://antigravity.google/docs/remote-control)).
- Not verified: whether the Remote Control web app on a phone shows the `/grill-me` question card exactly as the desktop App does. Check it in the first capture; if it differs, show what the phone really shows.

---

## 1. VIDEO SPECS & SAFE ZONES

- **Engine:** `hyperframes` skill (HTML/CSS/GSAP rendered to MP4). Set `data-width="1080" data-height="1920" data-fps="60"` (9:16 vertical) on the root composition; the default is 1920×1080 at 30 fps.
- **Duration:** Target `85–105 s`, hard cap `< 120.0 s`.
- **Target Audience:** Everyday computer users (freelancers, families, office workers) managing folders of documents, receipts, PDFs, and photos—zero developer jargon.
- **Visual Style:** Sleek, approachable dark-mode aesthetic (`#090A0F` background with warm subtle glow, `#F97316` primary accent for `/grill-me`, `#38BDF8` secondary UI accent, `#22C55E` for the recommended answer).
- **Typography:** Use Inter (body and captions) and JetBrains Mono (`/grill-me`, `skills.sh`, commands). The fonts bundled with `hyperframes` hold only basic Latin, so ship `.woff2` files in `assets/fonts/` with `@font-face`, so typographic punctuation (`’`, `—`, `…`) renders even offline or in a cloud render.
- **Safe Zones:** Use Google's official vertical overlay ([YouTube vertical video ads safe zone](https://services.google.com/fh/files/misc/youtubesafezoneoverlay_vertical_final.png), linked from [Google Ads Help](https://support.google.com/google-ads/answer/13547298)). Measured on the 1080×1920 file, the safe box is `x 48–887`, `y 289–1246` (840×958 px): margins top `289`, bottom `673`, left `48`, right `192`. YouTube publishes no separate pixel table for organic Shorts, so treat this stricter box as the rule.
  - Keep every caption, readable UI text, badge, and card inside the safe box.
  - Captions: a band anchored to the bottom of the safe box, `y 1040–1226`, max 2 lines, max width `800px` (`x 68–868`), font size ≥ `56px`, high-contrast backing plate.
  - Phone frame: its body may extend outside the safe box, but the text a viewer must read (typed prompt, question card, recommended answer, completion message) stays inside `x 48–887`, `y 289–1020`; zoom the recording to get it there.

---

## 2. DUMMY WORKSPACE & MOBILE DEMO CAPTURE (`agent-browser`)

Use `agent-browser` 0.45 or newer (`agent-browser --version`; 0.6 records WebM only and has no `--fps` or `--cursor`). Read `agent-browser skills get core` first. Record `60 fps` H.264 clips `demos/demo1.mp4`, `demos/demo2.mp4`, `demos/demo3.mp4` of the Antigravity Remote Control web app running `/grill-me` on the dummy workspace. Use the Fallback Rule only when steps 1–3 are done and no signed-in Remote Control session is reachable. Generate the voiceover (section 3) before trimming the clips, because each clip is fitted to its scene's measured length.

### Step-by-Step Capture Workflow:

1. **Create Safe Dummy Folders First:** Never record over private user files. Create `demo_workspace/` with three English sample folders. Every file must really hold the fact its demo shows, because the agent reads the files; use only fictitious names, suppliers, and amounts, never a real company or person.
   - `Receipts_2026/`
     - `electricity_invoice.pdf`: invoice from a fictitious supplier, amount in USD.
     - `store_receipt_1.jpg` and `store_receipt_copy.jpg`: the same receipt twice (the one duplicate).
     - `hosting_invoice.pdf`: invoice with the amount in EUR (the one euro document).
     - `internet_invoice.pdf`: invoice in USD.
   - `Downloads/`
     - `vacation_blurry_1.jpg` and `vacation_blurry_2.jpg`: two visibly blurred photos (for example, Gaussian blur).
     - `vacation_beach.jpg`: a sharp photo.
     - `contract_scan.pdf` and `lease_scan.pdf`: two scanned-looking contracts.
     - `old_installer.dmg`: a small dummy file.
   - `Apartment_Renovation/`
     - `bathroom_budget.xlsx`: bathroom budget with no buffer row.
     - `tradespeople_schedule.txt`: tradespeople list with the dates missing for two of them.
     - `flooring_contract.pdf`: flooring contract with a fixed date and price.
2. **Prepare Antigravity:** Use Antigravity 2.26.0 or newer, open `demo_workspace/` as the workspace, and turn on Remote Control (section 0). Do not install the `skills.sh` skill there; the built-in command is the one to show.
3. **Open a Sharp, Signed-In Browser:** A 390×844 capture at scale 1 is too soft for a 1080×1920 frame, `--auto-connect` cannot add launch flags to a running Chrome, and Google may block sign-in in a browser that automation launched. Start your own Chrome with a real device scale, a debugging port, and a profile outside the repository; sign in to Google there by hand; then attach `agent-browser` to it and pass `--cdp 9222` on every command:
   ```bash
   google-chrome --force-device-scale-factor=3 --remote-debugging-port=9222 --user-data-dir="$HOME/.cache/grill-me-short/chrome-profile" https://antigravity.google.com
   agent-browser --cdp 9222 set viewport 390 844 3
   ```
   - Pick the workspace instance in the instance switcher.
   - Hide personal email addresses, instance or host names, and system user paths with injected CSS before recording; re-check after every navigation.
4. **Record the 3 Demos:**
   ```bash
   agent-browser --cdp 9222 record start ./demos/demo1.mp4 --fps 60 --cursor
   # Use `agent-browser snapshot -i` to find the message box ref, submit the demo prompt, and wait for the first question card.
   # For each card: hold ~1.5 s, tap the (Recommended) answer, then tap Submit.
   agent-browser --cdp 9222 record stop
   ```
   - Check that `record stop` does not report `"capture": "screenshots"`; if it does, the device scale does not match and the clip is not true 60 fps.
   - **Pacing & Trimming:** Use `ffmpeg` to trim long thinking spinners, but **keep a `1.2–1.5 s` reading hold** on each question card and on each tap.
   - **Fitting a Scene:** A demo has several cards, one after another; keep the 1–3 cards the voiceover names and cut the rest. Fit each trimmed clip to its scene's voiceover: speed up typing and streaming parts (max 2×) or cut them when the clip is longer; hold the last frame when it is shorter. Never speed up a reading hold.
   - **Fallback Rule:** If no signed-in Remote Control session on `demo_workspace/` is reachable, build a reusable HTML/CSS mobile chat component inside `hyperframes` that follows the documented App card: question title, numbered answers with the `(Recommended)` one first, `Other (write your answer)`, **Skip** and **Submit**, a message box below, and animated touch tap ripples. Use a generic header labelled "Antigravity" with no copied logos or artwork. Structure it so real `demos/demo1.mp4`–`demo3.mp4` files override the simulation when present.

---

## 3. DUAL-TEXT AUDIO & SUBTITLE SYNC (`edge-tts`)

1. Install `edge-tts` 7.x (`pip install edge-tts`, or run it with `uvx`) and `ffmpeg`.
2. Synthesize **only the `Voiceover` string** of each scene with the Python API, voice `en-US-AndrewNeural` (warm, conversational), rate `+0%`, and word timing: `edge_tts.Communicate(text, "en-US-AndrewNeural", rate="+0%", boundary="WordBoundary")`; feed each `WordBoundary` chunk to `edge_tts.SubMaker` and save `sceneX.mp3` plus `sceneX.srt`.
   - The `edge-tts` CLI cannot do this: `--write-subtitles` always writes SRT (even into a `.vtt` file) and times whole sentences only. Convert SRT to VTT with `ffmpeg` if a tool needs VTT.
3. **Strict Dual-Text Mapping Rule:**
   - **`Voiceover`** spells some words out for natural speech—**NEVER render `Voiceover` strings on screen.**
   - **`Subtitles`** is the same text with each spoken token replaced by its written form—render **ONLY `Subtitles`** on screen.
   - Token map (the only differences between the two strings; match without regard to letter case, as `Grill me` starts some sentences):

     | Voiceover (spoken) | Subtitles (written) | Spoken words |
     | ------------------ | ------------------- | ------------ |
     | `grill me` | `/grill-me` | 2 |
     | `skills dot S H` | `skills.sh` | 4 |

   - **Timestamp Alignment:** Never map words by array index. Merge the word cues of each multi-word token into one display token (start of its first word, end of its last word), then group display tokens into readable 3–6 word phrase chunks.
4. Measure each scene's audio with `ffprobe` and drive the `hyperframes` timeline from those durations, with a `0.3 s` pause between scenes.

---

## 4. MANDATORY SCRIPT & SCENE BREAKDOWN (~89 s MEASURED, <120 s CAP)

*(Rule: In every scene below, send `Voiceover` to `edge-tts` and render `Subtitles` on screen.)*

Scene times below come from a test run with `edge-tts` 7.3.1, `en-US-AndrewNeural`, `+0%` (voiceover 84.6 s, plus 5 × 0.3 s pauses and the 2.5 s summary card = 88.6 s). At `+5%` the total drops below 85 s, under the target, so keep `+0%`. Re-measure; never hard-code them.

### Scene 1: The Hook (~0.0 s – 10.3 s)

- **Voiceover:** *"Most people can't tell an AI exactly what they want. Then they're surprised when it does something completely different. The grill me command flips that around: first, it interviews you."*
- **Subtitles:** *"Most people can't tell an AI exactly what they want. Then they're surprised when it does something completely different. The /grill-me command flips that around: first, it interviews you."*
- **Visuals:** Chaotic floating icons of PDFs, photos, and receipts get messed up by a "bad prompt", then rewind and snap into order as `/grill-me` lights up the center of the screen with a warm orange glow.

### Scene 2: How `/grill-me` Works & Where to Get It (~10.6 s – 27.3 s)

- **Voiceover:** *"Instead of writing a long, perfect request, you type one short sentence. Grill me looks through your files, finds what's unclear, and asks you questions, always with a recommended answer. It's built right into Antigravity, and other AI tools can get it free from skills dot S H."*
- **Subtitles:** *"Instead of writing a long, perfect request, you type one short sentence. /grill-me looks through your files, finds what's unclear, and asks you questions, always with a recommended answer. It's built right into Antigravity, and other AI tools can get it free from skills.sh."*
- **Visuals:** Clean animated diagram: a messy folder (`My_Files`) → `/grill-me` magnifying glass spotting missing details → one question card with the recommended answer first and a green highlight and the same `(Recommended)` marker the demo cards show → a tap on it. Then two badges pop in: **Antigravity** ("built in") and **`skills.sh`** ("for other AI tools").

### Scene 3: Demo 1 – Organizing Receipts & Invoices (~27.6 s – 43.7 s)

- **Voiceover:** *"Demo one: a folder of receipts and invoices for my accountant. I type grill me and say I want it tidied up. The agent finds one receipt saved twice and one invoice in euros. It asks how to name the files and whether to build a summary table. I just tap the recommended answer."*
- **Subtitles:** *"Demo one: a folder of receipts and invoices for my accountant. I type /grill-me and say I want it tidied up. The agent finds one receipt saved twice and one invoice in euros. It asks how to name the files and whether to build a summary table. I just tap the recommended answer."*
- **Visuals (`demos/demo1.mp4` in phone frame):** Typed prompt: `/grill-me tidy up the Receipts_2026 folder for my accountant`. Zoom onto the question cards, one at a time, for example:
  - Card 1: *How should I name the files?* — *1 (Recommended) YYYY-MM-DD_Supplier*, *2 Keep the original names*, *3 Other*.
  - Card 2: *Should I build a summary table and flag the euro invoice in it?* — *1 (Recommended) Yes, with amounts converted to USD*, *2 No*, *3 Other*.

  Hold 1.5 s on each card, then show the tap on the recommended answer and on **Submit**.

### Scene 4: Demo 2 – Safe Cleanup of Downloads & Family Photos (~44.0 s – 61.9 s)

- **Voiceover:** *"Demo two: an overflowing Downloads folder and vacation photos. Everyone worries that AI will delete something important. But grill me never acts blindly. First it asks what to do with the blurry photos and where to put the scanned contracts. And it recommends deleting nothing, just moving it all aside for review."*
- **Subtitles:** *"Demo two: an overflowing Downloads folder and vacation photos. Everyone worries that AI will delete something important. But /grill-me never acts blindly. First it asks what to do with the blurry photos and where to put the scanned contracts. And it recommends deleting nothing, just moving it all aside for review."*
- **Visuals (`demos/demo2.mp4` in phone frame):** Horizontal swipe to the second demo. Typed prompt: `/grill-me clean up my Downloads folder and vacation photos`. Zoom onto the cards, one at a time, for example:
  - Card 1: *What should I do with the blurry photos and the old installer?* — *1 (Recommended) Move them to a To_Review folder, delete nothing*, *2 Delete them*, *3 Other*.
  - Card 2: *Where should I put the scanned contracts?* — *1 (Recommended) Into a new Contracts folder*, *2 Leave them in Downloads*, *3 Other*.

  Hold 1.5 s on each card, then show the tap on the recommended answer and on **Submit**.

### Scene 5: Demo 3 – Actionable Overview from Renovation Contracts & Notes (~62.2 s – 76.8 s)

- **Voiceover:** *"Demo three: notes, budgets, and contracts for an apartment renovation. I want a clear plan. The agent asks about missing dates for the tradespeople and about a budget buffer. After my answers, it creates a clear overview document in the folder."*
- **Subtitles:** *"Demo three: notes, budgets, and contracts for an apartment renovation. I want a clear plan. The agent asks about missing dates for the tradespeople and about a budget buffer. After my answers, it creates a clear overview document in the folder."*
- **Visuals (`demos/demo3.mp4` in phone frame):** Typed prompt: `/grill-me turn the Apartment_Renovation folder into a budget and schedule overview`. Show the cards about the two missing dates and the budget buffer in quick succession, then the agent's message naming the overview file it created (show the real name and format from the capture, for example `Renovation_Overview.md`; never promise `.docx`), highlighted with a completion badge "All clear — document created".

### Scene 6: Outro & Call to Action (~77.1 s – 88.6 s)

- **Voiceover:** *"Stop trying to write the perfect request, and let it grill you first. Find grill me right inside Antigravity, or get it free from skills dot S H."*
- **Subtitles:** *"Stop trying to write the perfect request, and let it grill you first. Find /grill-me right inside Antigravity, or get it free from skills.sh."*
- **Visuals:** The 3 mobile screens pull back as a bold, high-contrast summary card animates into the center and holds for 2.5 s after the voiceover ends. Split the command into two lines before `--skill`, so its longest line (32 characters) fits the 840 px safe box at a JetBrains Mono size of at most `41px` (0.6 em per character: 32 × 0.6 × 41 ≈ 787 px):
  - `/grill-me`
  - Built into Antigravity
  - For other AI tools, via `skills.sh`:
  - `npx skills add mattpocock/skills`
    `--skill grill-me grilling`

---

## 5. EXECUTION & QA CHECKLIST

- Confirm `agent-browser --version` ≥ 0.45, Antigravity ≥ 2.26.0, `edge-tts` 7.x, and `ffmpeg` with `libx264`.
- Generate `sceneX.mp3` + word-level `sceneX.srt` from `Voiceover` (`+0%`), measure durations with `ffprobe`, and compute scene frame ranges so the total lands between 85 s and 105 s (hard cap `< 120.0 s`).
- Create `demo_workspace/` with files that hold the facts each demo shows; capture `demos/demo1.mp4`–`demo3.mp4` at viewport `390x844` with real device scale 3 (or use the HTML/CSS fallback).
- Check in the first capture that the phone shows the `/grill-me` question card; if it differs from the desktop App card, match the visuals and the fallback to what the phone shows.
- Check that every `Subtitles` string equals its `Voiceover` after the token map; any other difference is a bug.
- Check that no spoken token (`grill me`, `dot S H`, any letter case) appears in the rendered DOM; match whole phrases, because `/grill-me` contains `grill` and `skills.sh` contains `skills`.
- Mix voiceover at `-14 LUFS` with subtle UI sound effects (soft whooshes, gentle tap clicks) at `-28 LUFS`. Generate the effects with `ffmpeg` or use CC0 files, and list each source and license in `sfx/LICENSES.md`.
- Render `grill-me-short.mp4` via `hyperframes`, check with `ffprobe` that it is 1080×1920, 60 fps, and shorter than 120.0 s.
- Extract 6 keyframes (one per scene) with `ffmpeg`, overlay Google's vertical safe zone PNG on each, and check that captions and readable UI text sit inside the safe box and mobile text is readable.
