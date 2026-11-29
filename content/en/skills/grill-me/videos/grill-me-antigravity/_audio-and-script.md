# Audio, subtitles and script

Part of the production prompt in [_prompt.md](_prompt.md).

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

## 4. MANDATORY SCRIPT & SCENE BREAKDOWN (~88 s MEASURED, <120 s CAP)

*(Rule: In every scene below, send `Voiceover` to `edge-tts` and render `Subtitles` on screen.)*

Scene times below come from a test run of these draft scripts with `edge-tts` 7.3.1, `en-US-AndrewNeural`, `+0%` (voiceover 84.0 s, plus 5 × 0.3 s pauses and the 2.5 s summary card = 88.0 s). At `+5%` the total drops below 85 s, under the target, so keep `+0%`. Re-measure; never hard-code them.

**Rewrite the demo scenes from the capture before TTS.** Scenes 3–5 are drafts: the real agent picks its own questions, wording, and recommendations.

- Rewrite `Voiceover` and `Subtitles` of scenes 3–5 so each claim matches the clip and its `demos/demoN.notes.md`: what the agent found, what it asked, what it recommended, and what it created.
- Never claim a question, recommendation, or result that no kept frame shows. When a draft claim is wrong (for example, the agent recommends deleting the installer), change the sentence, never the clip.
- Keep scenes 3–5 close to their draft length. After TTS, measure the total again; when it falls outside 85–105 s, rewrite scenes 3–5 longer or shorter, with facts from the clips only.
- Keep the token map of section 3 as the only difference between `Voiceover` and `Subtitles`.
- Update the typed prompt and the card examples in the scene's **Visuals** to what the clip shows.
- Keep the draft scripts unchanged when the Fallback Rule applies; if the total then falls outside 85–105 s, set the summary card hold anywhere from 1.5 s to 5 s to fit, and stop and report the measured scene durations if that is not enough.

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

### Scene 4: Demo 2 – Safe Cleanup of Downloads & Family Photos (~44.0 s – 61.4 s)

- **Voiceover:** *"Demo two: an overflowing Downloads folder and vacation photos. Everyone worries that AI will delete something important. But grill me never acts blindly. First it asks what to do with the blurry photos and where to put the scanned contracts. And it recommends deleting nothing, only moving files."*
- **Subtitles:** *"Demo two: an overflowing Downloads folder and vacation photos. Everyone worries that AI will delete something important. But /grill-me never acts blindly. First it asks what to do with the blurry photos and where to put the scanned contracts. And it recommends deleting nothing, only moving files."*
- **Visuals (`demos/demo2.mp4` in phone frame):** Horizontal swipe to the second demo. Typed prompt: `/grill-me clean up my Downloads folder and vacation photos`. Zoom onto the cards, one at a time, for example:
  - Card 1: *What should I do with the blurry photos and the old installer?* — *1 (Recommended) Move them to a To_Review folder, delete nothing*, *2 Delete them*, *3 Other*.
  - Card 2: *Where should I put the scanned contracts?* — *1 (Recommended) Into a new Contracts folder*, *2 Leave them in Downloads*, *3 Other*.

  Hold 1.5 s on each card, then show the tap on the recommended answer and on **Submit**.

### Scene 5: Demo 3 – Actionable Overview from Renovation Contracts & Notes (~61.7 s – 76.3 s)

- **Voiceover:** *"Demo three: notes, budgets, and contracts for an apartment renovation. I want a clear plan. The agent asks about missing dates for the tradespeople and about a budget buffer. After my answers, it creates a clear overview document in the folder."*
- **Subtitles:** *"Demo three: notes, budgets, and contracts for an apartment renovation. I want a clear plan. The agent asks about missing dates for the tradespeople and about a budget buffer. After my answers, it creates a clear overview document in the folder."*
- **Visuals (`demos/demo3.mp4` in phone frame):** Typed prompt: `/grill-me turn the Apartment_Renovation folder into a budget and schedule overview`. Show the cards about the two missing dates and the budget buffer in quick succession, then the agent's message naming the overview file it created (show the real name and format from the capture, for example `Renovation_Overview.md`; never promise `.docx`), highlighted with a completion badge "All clear — document created".

### Scene 6: Outro & Call to Action (~76.6 s – 88.0 s)

- **Voiceover:** *"Stop trying to write the perfect request, and let it grill you first. Find grill me right inside Antigravity, or get it free from skills dot S H."*
- **Subtitles:** *"Stop trying to write the perfect request, and let it grill you first. Find /grill-me right inside Antigravity, or get it free from skills.sh."*
- **Visuals:** The 3 mobile screens pull back as a bold, high-contrast summary card animates into the center and holds for 2.5 s after the voiceover ends. Split the command into two lines before `--skill`, so its longest line (32 characters) fits the 840 px safe box with card padding at a JetBrains Mono size of at most `38px` (0.6 em per character: 32 × 0.6 × 38 ≈ 730 px, leaving ~55 px per side for padding):
  - `/grill-me`
  - Built into Antigravity
  - For other AI tools, via `skills.sh`:
  - `npx skills add mattpocock/skills`
    `--skill grill-me grilling`
