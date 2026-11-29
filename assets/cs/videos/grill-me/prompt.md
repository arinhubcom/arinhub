# TASK: Create a 85–105 s YouTube Short about the `/grill-me` skill using `hyperframes`, `edge-tts`, and `agent-browser`

You are a Senior Motion Designer and AI Automation Engineer. Your goal is to capture, assemble, and render a dynamic vertical video (YouTube Short, target 85–105 seconds, hard cap `< 120.0 s`) in Czech that introduces the `/grill-me` AI skill to **everyday, non-technical users** working over a local folder of their own files. Show 3 practical demos recorded in the mobile view of the Antigravity Remote Control web app (`https://antigravity.google.com`) without spending script time explaining remote control mechanics—keep 100% of the narrative focused on `/grill-me` and say it is a free skill you add to Antigravity through `skills.sh`.

Work inside this folder (`assets/cs/videos/grill-me/`); every relative path below starts here. Never commit `demo_workspace/`, raw recordings, or rendered video files.

---

## 0. FACTS THIS PROMPT RELIES ON (verified 2026-11-29)

- `/grill-me` comes from [`mattpocock/skills`](https://github.com/mattpocock/skills) (MIT). Its `SKILL.md` only calls the `grilling` skill, so install both.
- `grilling` asks every open question of a round at once, numbered (Q1, Q2, …), each followed by its recommended answer, and words each question so that "yes" accepts the recommendation. It looks facts up itself and does nothing until the user confirms.
- Install command: `npx skills add mattpocock/skills --skill grill-me grilling -a antigravity` (`antigravity` is an agent id in [`vercel-labs/skills`](https://github.com/vercel-labs/skills)).
- `/grill-me` is **not** built into Antigravity; never say or show that it is.
- Antigravity Remote Control: enable it in the desktop app (Settings > Application > Enable Remote Control) or run `agy --remote-control` in the workspace, then open `https://antigravity.google.com` signed in with the same Google Account ([docs](https://antigravity.google/docs/remote-control)).

---

## 1. VIDEO SPECS & SAFE ZONES

- **Engine:** `hyperframes` skill (HTML/CSS/GSAP rendered to MP4). Set `data-width="1080" data-height="1920" data-fps="60"` on the root composition; the default is 1920×1080 at 30 fps.
- **Resolution & Frame Rate:** `1080x1920` (9:16 vertical), `60 fps`.
- **Duration:** Target `85–105 s`, hard cap `< 120.0 s`.
- **Target Audience:** Everyday computer users (freelancers, families, office workers) managing folders of documents, receipts, PDFs, and photos—zero developer jargon.
- **Visual Style:** Sleek, approachable dark-mode aesthetic (`#090A0F` background with warm subtle glow, `#F97316` primary accent for `/grill-me`, `#38BDF8` secondary UI accent).
- **Typography & Czech Diacritics:** Use Inter (body and captions) and JetBrains Mono (`/grill-me`, `skills.sh`, commands). The fonts bundled with `hyperframes` hold only basic Latin, so ship `latin-ext` `.woff2` files in `assets/fonts/` with `@font-face`, so `ěščřžýáíéůúďťň` render even offline or in a cloud render.
- **Safe Zones:** Use Google's official vertical overlay ([YouTube vertical video ads safe zone](https://services.google.com/fh/files/misc/youtubesafezoneoverlay_vertical_final.png), linked from [Google Ads Help](https://support.google.com/google-ads/answer/13547298)). Measured on the 1080×1920 file, the safe box is `x 48–887`, `y 289–1246` (840×958 px): margins top `289`, bottom `673`, left `48`, right `192`. YouTube publishes no separate pixel table for organic Shorts, so treat this stricter box as the rule.
  - Keep every caption, readable UI text, badge, and card inside the safe box.
  - Captions: a band anchored to the bottom of the safe box, `y 1040–1226`, max 2 lines, max width `800px` (`x 68–868`), font size ≥ `56px`, high-contrast backing plate.
  - Phone frame: its body may extend outside the safe box, but the text a viewer must read (typed prompt, question, recommended answer, completion badge) stays inside `x 48–887`, `y 289–1020`; zoom the recording to get it there.

---

## 2. DUMMY WORKSPACE & MOBILE DEMO CAPTURE (`agent-browser`)

Use `agent-browser` 0.45 or newer (`agent-browser --version`; 0.6 records WebM only and has no `--fps` or `--cursor`). Read `agent-browser skills get core` first. Record `60 fps` H.264 clips `demos/demo1.mp4`, `demos/demo2.mp4`, `demos/demo3.mp4` of the Antigravity Remote Control web app running `/grill-me` on the dummy workspace.

### Step-by-Step Capture Workflow:

1. **Create Safe Dummy Folders First:** Never record over private user files. Create `demo_workspace/` with three Czech sample folders. Every file must really hold the fact its demo shows, because the agent reads the files; use only fictitious names, suppliers, and amounts, never a real company or person.
   - `Doklady_2026/`
     - `faktura_elektrina.pdf`: invoice from a fictitious supplier, amount in CZK.
     - `uctenka_obchod_1.jpg` and `uctenka_obchod_kopie.jpg`: the same receipt twice (the one duplicate).
     - `faktura_hosting.pdf`: invoice with the amount in EUR (the one EUR document).
     - `faktura_internet.pdf`: invoice in CZK.
   - `Stazene/`
     - `dovolena_rozmazana.jpg`: a visibly blurred photo (for example, Gaussian blur).
     - `dovolena_plaz.jpg`: a sharp photo.
     - `smlouva_sken.pdf`: a scanned-looking contract.
     - `instalator_stary.dmg`: a small dummy file.
   - `Rekonstrukce_bytu/`
     - `rozpocet_koupelna.xlsx`: bathroom budget with no reserve row.
     - `terminy_remeslnici.txt`: tradespeople list with the dates missing for two of them.
     - `smlouva_podlahy.pdf`: flooring contract with a fixed date and price.
2. **Prepare Antigravity:** Install the skills into the workspace (`npx skills add mattpocock/skills --skill grill-me grilling -a antigravity`, run in `demo_workspace/`), open `demo_workspace/` in Antigravity, and turn on Remote Control (section 0).
3. **Open a Sharp, Signed-In Browser:** A 390×844 capture at scale 1 is too soft for a 1080×1920 frame, and `--auto-connect` cannot add launch flags to a running Chrome. Launch a dedicated profile with a real device scale instead, and sign in to Google once by hand:
   ```bash
   agent-browser --profile ./.browser-profile --args "--force-device-scale-factor=3" open https://antigravity.google.com
   agent-browser set viewport 390 844 3
   ```
   - Pick the workspace instance in the instance switcher.
   - Hide personal email addresses, instance or host names, and system user paths with injected CSS before recording; re-check after every navigation.
4. **Record the 3 Demos:**
   ```bash
   agent-browser record start ./demos/demo1.mp4 --fps 60 --cursor
   # Use `agent-browser snapshot -i` to find the chat input ref, submit the demo prompt, wait for the grilling round, hold ~1.5 s, then type "ano" and send it.
   agent-browser record stop
   ```
   - Check that `record stop` does not report `"capture": "screenshots"`; if it does, the device scale does not match and the clip is not true 60 fps.
   - **Pacing & Trimming:** Use `ffmpeg` to trim long thinking spinners, but **keep a `1.2–1.5 s` reading hold** on each question round and on the typed "ano".
   - **Fitting a Scene:** Fit each trimmed clip to its scene's voiceover: speed up typing and streaming parts (max 2×) or cut them when the clip is longer; hold the last frame when it is shorter. Never speed up a reading hold.
   - **Fallback Rule:** If no signed-in Remote Control session on `demo_workspace/` is reachable, build a reusable HTML/CSS mobile chat component inside `hyperframes`: a generic mobile chat header labelled "Antigravity" (no copied logos or artwork), streaming Czech chat bubbles in the `grilling` round format, highlighted recommended answers, a typed "ano" reply, and animated touch tap ripples. Structure it so real `demos/demo1.mp4`–`demo3.mp4` files override the simulation when present.

---

## 3. DUAL-TEXT AUDIO & SUBTITLE SYNC (`edge-tts`)

1. Install `edge-tts` 7.x (`pip install edge-tts`, or run it with `uvx`) and `ffmpeg`.
2. Synthesize **only the `Voiceover` string** of each scene with the Python API, voice `cs-CZ-AntoninNeural`, rate `+5%`, and word timing: `edge_tts.Communicate(text, "cs-CZ-AntoninNeural", rate="+5%", boundary="WordBoundary")`; feed each `WordBoundary` chunk to `edge_tts.SubMaker` and save `sceneX.mp3` plus `sceneX.srt`.
   - The `edge-tts` CLI cannot do this: `--write-subtitles` always writes SRT (even into a `.vtt` file) and times whole sentences only. Convert SRT to VTT with `ffmpeg` if a tool needs VTT.
3. **Strict Dual-Text Mapping Rule:**
   - **`Voiceover`** spells some words phonetically for natural speech—**NEVER render `Voiceover` strings on screen.**
   - **`Subtitles`** is the same text with each phonetic token replaced by its written form—render **ONLY `Subtitles`** on screen.
   - Token map (the only differences between the two strings; match without regard to letter case, as `Gril mí` starts some sentences):

     | Voiceover (spoken) | Subtitles (written) | Spoken words |
     | ------------------ | ------------------- | ------------ |
     | `gril mí` | `/grill-me` | 2 |
     | `skils tečka es há` | `skills.sh` | 4 |

   - **Timestamp Alignment:** Never map words by array index. Merge the word cues of each multi-word token into one display token (start of its first word, end of its last word), then group display tokens into readable 3–6 word phrase chunks.
4. Measure each scene's audio with `ffprobe` and drive the `hyperframes` timeline from those durations, with a `0.3 s` pause between scenes.

---

## 4. MANDATORY SCRIPT & SCENE BREAKDOWN (~93 s MEASURED, <120 s CAP)

*(Rule: In every scene below, send `Voiceover` to `edge-tts` and render `Subtitles` on screen.)*

Scene times below come from a test run with `edge-tts` 7.3.1, `cs-CZ-AntoninNeural`, `+5%` (voiceover 89.3 s, plus 5 × 0.3 s pauses and the 2.5 s summary card = 93.3 s). Re-measure; never hard-code them.

### Scene 1: The Hook (~0.0 s – 11.7 s)

- **Voiceover:** *"Většina lidí neumí umělé inteligenci přesně popsat, co chce. A pak se diví, že udělala něco úplně jiného. Příkaz gril mí to otáčí: nejdřív totiž on vyzpovídá tebe."*
- **Subtitles:** *"Většina lidí neumí umělé inteligenci přesně popsat, co chce. A pak se diví, že udělala něco úplně jiného. Příkaz /grill-me to otáčí: nejdřív totiž on vyzpovídá tebe."*
- **Visuals:** Chaotic floating icons of PDFs, photos, and receipts get messed up by a "bad prompt", then rewind and snap into order as `/grill-me` lights up the center of the screen with a warm orange glow.

### Scene 2: How `/grill-me` Works & Where to Get It (~12.0 s – 28.8 s)

- **Voiceover:** *"Místo složitého zadání napíšeš jen krátkou větu. Gril mí si prohlédne tvoje soubory, najde nejasnosti a položí ti pár jednoduchých otázek, každou s doporučenou odpovědí. Stačí napsat ano. Do Antigravity si ho zdarma přidáš přes skils tečka es há."*
- **Subtitles:** *"Místo složitého zadání napíšeš jen krátkou větu. /grill-me si prohlédne tvoje soubory, najde nejasnosti a položí ti pár jednoduchých otázek, každou s doporučenou odpovědí. Stačí napsat ano. Do Antigravity si ho zdarma přidáš přes skills.sh."*
- **Visuals:** Clean animated diagram: a messy folder (`Moje_Soubory`) → `/grill-me` magnifying glass spotting missing details → a card with numbered questions, each with a green "Doporučeno" answer → a typed "ano". Then two badges pop in, joined by an arrow: **`skills.sh`** → **Antigravity**.

### Scene 3: Demo 1 – Organizing Receipts & Invoices (~29.1 s – 47.8 s)

- **Voiceover:** *"První ukázka: složka účtenek a faktur pro účetní. Napíšu gril mí a že v ní chci udělat pořádek. Agent zjistí, že jedna účtenka je tam dvakrát a jedna faktura je v eurech. Zeptá se, jak soubory pojmenovat a jestli má vytvořit souhrnnou tabulku. Odpovím jedním slovem: ano."*
- **Subtitles:** *"První ukázka: složka účtenek a faktur pro účetní. Napíšu /grill-me a že v ní chci udělat pořádek. Agent zjistí, že jedna účtenka je tam dvakrát a jedna faktura je v eurech. Zeptá se, jak soubory pojmenovat a jestli má vytvořit souhrnnou tabulku. Odpovím jedním slovem: ano."*
- **Visuals (`demos/demo1.mp4` in phone frame):** Typed prompt: `/grill-me udělej mi pořádek ve složce Doklady_2026 pro účetní`. Zoom onto the round, for example:
  - *Q1 Pojmenování: Přejmenovat soubory na RRRR-MM-DD_Dodavatel? Doporučeno: ano.*
  - *Q2 Duplicita: uctenka_obchod_kopie.jpg je kopie. Přesunout ji do složky Duplicity? Doporučeno: ano.*
  - *Q3 Přehled: Vytvořit tabulku všech dokladů a fakturu v EUR v ní označit? Doporučeno: ano.*

  Hold 1.5 s for reading, then show the typed "ano".

### Scene 4: Demo 2 – Safe Cleanup of Downloads & Family Photos (~48.1 s – 67.5 s)

- **Voiceover:** *"Druhá ukázka: přeplněná složka Stažené a fotky z dovolené. Každý se bojí, že mu umělá inteligence smaže něco důležitého. Gril mí ale nic nedělá naslepo. Nejdřív se zeptá, co s rozmazanými fotkami a kam dát naskenované smlouvy. A doporučí nic nemazat, jen přesunout ke kontrole."*
- **Subtitles:** *"Druhá ukázka: přeplněná složka Stažené a fotky z dovolené. Každý se bojí, že mu umělá inteligence smaže něco důležitého. /grill-me ale nic nedělá naslepo. Nejdřív se zeptá, co s rozmazanými fotkami a kam dát naskenované smlouvy. A doporučí nic nemazat, jen přesunout ke kontrole."*
- **Visuals (`demos/demo2.mp4` in phone frame):** Horizontal swipe to the second demo. Typed prompt: `/grill-me ukliď složku Stazene a fotky z dovolené`. Zoom onto the round, for example:
  - *Q1 Rozmazané fotky a starý instalátor: Přesunout je do složky K_kontrole, nic nemazat? Doporučeno: ano.*
  - *Q2 Naskenovaná smlouva: Přesunout ji do složky Smlouvy? Doporučeno: ano.*

  Hold 1.5 s, then show the typed "ano".

### Scene 5: Demo 3 – Actionable Overview from Renovation Contracts & Notes (~67.8 s – 82.7 s)

- **Voiceover:** *"Třetí ukázka: poznámky, rozpočty a smlouvy k rekonstrukci bytu. Chci z nich jasný plán. Agent se doptá na chybějící termíny řemeslníků a na rezervu v rozpočtu. Po mých odpovědích vytvoří ve složce přehledný dokument."*
- **Subtitles:** *"Třetí ukázka: poznámky, rozpočty a smlouvy k rekonstrukci bytu. Chci z nich jasný plán. Agent se doptá na chybějící termíny řemeslníků a na rezervu v rozpočtu. Po mých odpovědích vytvoří ve složce přehledný dokument."*
- **Visuals (`demos/demo3.mp4` in phone frame):** Typed prompt: `/grill-me připrav ze složky Rekonstrukce_bytu přehled rozpočtu a termínů`. Show the round about the two missing dates and the budget reserve, the typed answers, then the completion badge: "Vše ujasněno — Soubor Prehled_rekonstrukce.docx vytvořen."

### Scene 6: Outro & Call to Action (~83.0 s – 93.3 s)

- **Voiceover:** *"Přestaň vymýšlet dokonalé zadání a nech se nejdřív vygrilovat. Skill gril mí si zdarma přidáš přes skils tečka es há."*
- **Subtitles:** *"Přestaň vymýšlet dokonalé zadání a nech se nejdřív vygrilovat. Skill /grill-me si zdarma přidáš přes skills.sh."*
- **Visuals:** The 3 mobile screens pull back as a bold, high-contrast summary card animates into the center and holds for 2.5 s after the voiceover ends. Split the 74-character command into two lines before `--skill`, so its longest line (40 characters) fits the 840 px safe box at a JetBrains Mono size of up to `35px`:
  - Skill: `/grill-me`
  - Zdarma do Antigravity přes `skills.sh`
  - `npx skills add mattpocock/skills`
    `--skill grill-me grilling -a antigravity`

---

## 5. EXECUTION & QA CHECKLIST

- Confirm `agent-browser --version` ≥ 0.45, `edge-tts` 7.x, and `ffmpeg` with `libx264`.
- Create `demo_workspace/` with files that hold the facts each demo shows; capture `demos/demo1.mp4`–`demo3.mp4` at viewport `390x844` with real device scale 3 (or use the HTML/CSS fallback).
- Generate `sceneX.mp3` + word-level `sceneX.srt` from `Voiceover` (`+5%`), measure durations with `ffprobe`, and compute scene frame ranges so the total lands between 85 s and 105 s (hard cap `< 120.0 s`).
- Check that every `Subtitles` string equals its `Voiceover` after the token map; any other difference is a bug.
- Check that no phonetic phrase (`gril mí`, `skils`, `tečka es há`, any letter case) appears in the rendered DOM; match whole phrases, because `/grill-me` and `vygrilovat` contain `gril`.
- Mix voiceover at `-14 LUFS` with subtle UI sound effects (soft whooshes, gentle tap clicks) at `-28 LUFS`. Generate the effects with `ffmpeg` or use CC0 files, and list each source and license in `sfx/LICENSES.md`.
- Render `grill-me-short.mp4` via `hyperframes`, check with `ffprobe` that it is 1080×1920, 60 fps, and shorter than 120.0 s.
- Extract 6 keyframes (one per scene) with `ffmpeg`, overlay Google's vertical safe zone PNG on each, and check that captions and readable UI text sit inside the safe box, mobile text is readable, and Czech diacritics render.
