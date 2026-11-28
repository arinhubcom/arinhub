# TASK: Create a 90s–120s YouTube Short about the `/grill-me` skill using `hyperframes`, `edge-tts`, and `agent-browser`

You are a Senior Motion Designer and AI Automation Engineer. Your goal is to capture, assemble, and render a dynamic vertical video (YouTube Short, target 85–105 seconds, max 120 seconds) in Czech that introduces the `/grill-me` AI skill to **everyday, non-technical users** working over a local folder of their own files. Show 3 practical demos recorded in a mobile view of the Antigravity web interface (`://google.com`) without spending script time explaining remote control mechanics—keep 100% of the narrative focused on `/grill-me` and mention it is available directly in Antigravity or downloadable via `skills.sh`.

---

## 1. VIDEO SPECS & SAFE ZONES

- **Engine:** `hyperframes` skill (HTML/CSS/GSAP rendered to MP4)
- **Resolution & Frame Rate:** `1080x1920` (9:16 vertical), `60 fps`
- **Duration:** Target `85–105 seconds` (strictly `< 120.0s`; YouTube Shorts natively supports up to 3 minutes, giving viewers comfortable reading time for mobile chat bubbles).
- **Target Audience:** Everyday computer users (freelancers, families, office workers) managing folders of documents, receipts, PDFs, and photos—zero developer jargon.
- **Visual Style:** Sleek, approachable dark-mode aesthetic (`#090A0F` background with warm subtle glow, `#F97316` primary accent for `/grill-me`, `#38BDF8` secondary UI accent).
- **Typography & Czech Diacritics:** Load a font with complete `latin-ext` glyph support (e.g., Inter / Plus Jakarta Sans for body & captions, JetBrains Mono for `/grill-me` and `skills.sh`) so characters like `ěščřžýáíéůúďťň` render flawlessly.
- **YouTube Shorts Safe Zones:**
  - Keep top `150px`, bottom `380px`, left `60px`, and right `160px` clear of critical text/UI.
  - Place dynamic captions around `y: 1250px` (max width `840px`, centered horizontally with slight left offset away from right-side YouTube icons).

---

## 2. DUMMY WORKSPACE & MOBILE DEMO CAPTURE (`agent-browser`)

First, inspect `agent-browser` capabilities (`agent-browser skills get core`). Use it to record smooth `60 fps` H.264 `.mp4` clips (`demo1.mp4`, `demo2.mp4`, `demo3.mp4`) of the Antigravity mobile web interface (`://google.com`) running `/grill-me` on everyday files.

### Step-by-Step Capture Workflow:

1. **Create Safe Dummy Folders First:** Never record over private user files. Create a temporary workspace `./demo_workspace/` containing three realistic Czech sample folders with dummy files:
   - `Doklady_2026/` (`faktura_elektrina.pdf`, `uctenka_alza_1.jpg`, `uctenka_alza_kopie.jpg`, `faktura_internet.pdf`)
   - `Stazene/` (`dovolena_rozmazana.jpg`, `dovolena_plaz.jpg`, `smlouva_sken.pdf`, `instalator_stary.dmg`)
   - `Rekonstrukce_bytu/` (`rozpocet_koupelna.xlsx`, `terminy_remeslnici.txt`, `smlouva_podlahy.pdf`)
2. **Connect to Authenticated Browser:** Connect to an already-signed-in Chrome session via `--auto-connect` (or `--profile` / `--cdp`) so Google OAuth is preserved:
   ```bash
   agent-browser --auto-connect open https://://google.com
   ```
   *(Hide/redact any personal email addresses, pairing codes, or system user paths via CSS injection before recording).*
3. **Emulate Mobile Viewport:** Set mobile dimensions with `scale = 1` so `agent-browser` maintains native 60fps video capture instead of screenshot fallback:
   ```bash
   agent-browser set viewport 390 844 1
   ```
4. **Record the 3 Demos (`demo1.mp4`, `demo2.mp4`, `demo3.mp4`):**
   ```bash
   agent-browser record start ./assets/demo1.mp4 --fps 60 --cursor
   # Use `agent-browser snapshot -i` to find the chat input ref, submit `/grill-me ...`, wait for the grill question + recommended answer, hold for ~1.5s so viewers can read it, then click/reply to approve.
   agent-browser record stop
   ```
   - **Pacing & Trimming:** Use `ffmpeg` to trim long LLM thinking spinners, but **keep a natural `1.2s–1.5s` reading hold** on each question and recommended choice so non-technical viewers can comfortably read the Czech UI on mobile!
   - **Fallback Rule:** If no authenticated Antigravity session connected to `./demo_workspace/` is reachable, build a pixel-accurate, reusable HTML/CSS mobile UI component of Antigravity inside `hyperframes` (clean mobile header, streaming Czech chat bubbles, highlighted recommended answer cards, and animated touch tap ripples), structured so real `./assets/demo1.mp4`–`demo3.mp4` files automatically override the simulation when present.

---

## 3. DUAL-TEXT AUDIO & SUBTITLE SYNC (`edge-tts`)

1. Ensure `edge-tts` and `ffmpeg` are installed (`pip install edge-tts`).
2. For each scene (`scene1`–`scene6`), feed **ONLY the `Voiceover` string** into `edge-tts` using voice `cs-CZ-AntoninNeural` at a calm, natural `--rate=+5%` and export subtitle metadata (`--write-subtitles sceneX.vtt`).
3. **Strict Dual-Text Mapping Rule:**
   - **`Voiceover`** contains phonetic Czech spellings (`gril mí`, `pé dé efka`, `pí sí`, `skils tečka es há`) strictly for natural speech synthesis—**NEVER render `Voiceover` strings on screen!**
   - **`Subtitles`** contains clean written Czech (`/grill-me`, `PDF`, `PC`, `skills.sh`)—render **ONLY `Subtitles`** on screen.
   - **Timestamp Alignment:** Because word counts differ between phonetic `Voiceover` (e.g., `"gril mí"` = 2 words, `"skils tečka es há"` = 4 words) and `Subtitles` (`"/grill-me"` = 1 word, `"skills.sh"` = 1 word), NEVER map words by blind 1:1 array index! Group multi-word phonetic tokens into single display tokens or segment `Subtitles` into readable 3–6 word phrase chunks timed against `sceneX.vtt` phrase boundaries.
4. Measure exact scene audio durations via `ffprobe` and drive the `hyperframes` timeline dynamically from those exact durations (plus a `0.3s` breathing pause between scenes so the pacing feels relaxed and clear).

---

## 4. MANDATORY SCRIPT & SCENE BREAKDOWN (~90s TARGET, <120s CAP)

*(Rule: In every scene below, send `Voiceover` to `edge-tts` and render `Subtitles` on screen).*

### Scene 1: The Hook (~0s – 9s)

- **Voiceover:** *"Většina lidí neumí umělé inteligenci přesně popsat, co vlastně chce. A pak se diví, že udělala něco úplně jiného. Příkaz gril mí to celé otáčí – nejdřív si totiž vyzpovídá on tebe."*
- **Subtitles:** *"Většina lidí neumí AI přesně popsat, co vlastně chce. A pak se diví, že udělala něco úplně jiného. Příkaz `/grill-me` to celé otáčí – nejdřív si totiž vyzpovídá on tebe."*
- **Visuals:** Chaotic floating icons of PDFs, photos, and receipts get messed up by a "bad prompt", then rewind and snap into order as `/grill-me` illuminates the center screen with a warm orange glow.

### Scene 2: How `/grill-me` Works & Where to Get It (~9s – 23s)

- **Voiceover:** *"Místo abys vymýšlel složité zadání, napíšeš jen krátkou větu. Gril mí si sám prohlédne složku tvých souborů, najde nejasnosti a pokládá ti jednoduché otázky jednu po druhé – vždycky i s doporučenou odpovědí. Najdeš ho přímo v Antigravity, nebo si ho zdarma stáhneš přes web skils tečka es há."*
- **Subtitles:** *"Místo složitého zadání napíšeš jen krátkou větu. `/grill-me` si prohlédne složku tvých souborů, najde nejasnosti a pokládá ti jednoduché otázky – vždy i s doporučenou odpovědí. Najdeš ho v Antigravity nebo ke stažení přes `skills.sh`."*
- **Visuals:** Clean animated diagram showing a messy user folder (`Moje_Soubory`) → `/grill-me` magnifying glass spotting missing details → simple Q&A card with a green "Doporučeno" badge. Below it, two sleek badges pop in: **Antigravity** and **`skills.sh`**.

### Scene 3: Demo 1 – Organizing Receipts & Invoices (~23s – 44s)

- **Voiceover:** *"Podívej se na první ukázku přímo z mobilu. Mám složku plnou účtenek a faktur pro účetní. Napíšu jen gril mí a že v nich chci udělat pořádek. Agent okamžitě zjistí, že některé pé dé ef doklady jsou tam dvakrát a některé jsou v eurech. Zeptá se mě, jak je má pojmenovat a jestli chce vytvořit souhrnnou tabulku. Já jen na mobilu odkliknu doporučenou volbu."*
- **Subtitles:** *"1. Doklady pro účetní: Mám složku plnou účtenek a faktur. Napíšu jen `/grill-me` a že v nich chci udělat pořádek. Agent zjistí, že některé PDF doklady jsou tam dvakrát a jiné v eurech. Zeptá se na pojmenování i souhrnnou tabulku – a já na mobilu jen odkliknu doporučenou volbu."*
- **Visuals (`demo1.mp4` in phone frame):** Show mobile chat input `/grill-me udělej mi pořádek ve složce Doklady_2026 pro účetní`. Zoom smoothly onto the agent's question: *Našel jsem 3 duplicitní účtenky a faktury v EUR. Jak je chceš zpracovat? Doporučeno: Sjednotit názvy RRRR-MM-DD_Dodavatel, duplicity dát bokem a vytvořit přehled v tabulce.* Hold 1.5s for reading, then show tap approval.

### Scene 4: Demo 2 – Safe Cleanup of Downloads & Family Photos (~44s – 65s)

- **Voiceover:** *"Druhá ukázka: věčně přeplněná složka Stažené soubory a fotky z dovolené. Tady se každý bojí, že mu umělá inteligence omylem smaže něco důležitého. Gril mí ale neudělá jediný krok naslepo. Nejdřív se doptá, co s rozmazanými fotkami a kam uložit naskenované smlouvy. Máš tak stoprocentní jistotu, že o nic nepřijdeš."*
- **Subtitles:** *"2. Úklid Stažených souborů a fotek: Každý se bojí, že mu AI omylem smaže něco důležitého. `/grill-me` ale neudělá nic naslepo. Nejdřív se doptá, co s rozmazanými fotkami a kam uložit naskenované smlouvy. Máš 100% jistotu, že o nic nepřijdeš."*
- **Visuals (`demo2.mp4` in phone frame):** Horizontal swipe to second mobile demo. Prompt: `/grill-me ukliď složku Stažené a fotky z dovolené`. Zoom onto the safety prompt: *Chceš rozmazané fotky a staré instalátory rovnou smazat, nebo přesunout do složky K_kontrole? Doporučeno: Přesunout do K_kontrole (nic se nemaže).* Hold 1.5s, then tap confirm.

### Scene 5: Demo 3 – Actionable Overview from Renovation Contracts & Notes (~65s – 85s)

- **Voiceover:** *"A třetí ukázka: složka plná poznámek, rozpočtů a smluv k rekonstrukci bytu. Chci z ní vytáhnout jasný plán. Agent mě v pár krátkých otázkách vygriluje ohledně chybějících termínů řemeslníků a rezervy v rozpočtu. Jakmile odklikám odpovědi, vytvoří ve složce hotový a přehledný dokument bez jediné chyby."*
- **Subtitles:** *"3. Smlouvy a poznámky k rekonstrukci: Ze složky plné souborů chci jasný plán. Agent mě v pár otázkách vygriluje ohledně chybějících termínů řemeslníků a rezervy v rozpočtu. Po odkliknutí vytvoří ve složce hotový přehledný dokument."*
- **Visuals (`demo3.mp4` in phone frame):** Third mobile demo. Prompt: `/grill-me připrav ze složky Rekonstrukce_bytu přehled rozpočtu a termínů`. Show Q&A completion badge: "Vše ujasněno (4/4) — Soubor Prehled_rekonstrukce.docx vytvořen."

### Scene 6: Outro & Call to Action (~85s – 96s)

- **Voiceover:** *"Přestaň složitě vymýšlet dokonalé zadání a nech se nejdřív vygrilovat. Skill gril mí najdeš rovnou v Antigravity, nebo si ho přidej přes skils tečka es há!"*
- **Subtitles:** *"Přestaň vymýšlet složité zadání a nech se nejdřív vygrilovat. Skill `/grill-me` najdeš v Antigravity, nebo si ho stáhni přes `skills.sh`!"*
- **Visuals:** The 3 mobile screens pull back cleanly as a bold, high-contrast summary card animates into center screen and holds for 2.5 seconds:
  - Skill: `/grill-me`
  - Připravený v Antigravity
  - Ke stažení na `skills.sh` (`npx skills add mattpocock/skills --skill grill-me`)

---

## 5. EXECUTION & QA CHECKLIST

- Create `./demo_workspace/`, capture `demo1.mp4`–`demo3.mp4` via `agent-browser` in mobile viewport `390x844` (or use the pixel-accurate HTML/CSS mobile fallback if unauthenticated).
- Generate `edge-tts` MP3 + VTT files from `Voiceover` (`--rate=+5%`), measure exact `ffprobe` durations, and compute scene frame ranges dynamically so total video length lands comfortably between 85s and 115s (strictly `< 120.0s`).
- Map `Subtitles` cleanly using phrase/token grouping—double-check that zero phonetic strings (`gril mí`, `pé dé ef`, `skils tečka es há`) appear anywhere in the rendered DOM.
- Mix voiceover at `-14 LUFS` with subtle UI sound effects (soft whooshes, gentle mobile tap clicks) at `-28 LUFS`.
- Render `grill-me-short.mp4` via `hyperframes`, extract 6 keyframes (one per scene) with `ffmpeg`, and visually verify safe zones, readable mobile font sizes, and Czech diacritics before finishing.
