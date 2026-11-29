# Audio, subtitles and script

Part of the production prompt in [_prompt.md](_prompt.md).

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

## 4. MANDATORY SCRIPT & SCENE BREAKDOWN (~94 s MEASURED, <120 s CAP)

*(Rule: In every scene below, send `Voiceover` to `edge-tts` and render `Subtitles` on screen.)*

Scene times below come from a test run of these draft scripts with `edge-tts` 7.3.1, `cs-CZ-AntoninNeural`, `+5%` (voiceover 90.0 s, plus 5 × 0.3 s pauses and the 2.5 s summary card = 94.0 s). Re-measure; never hard-code them.

**Rewrite the demo scenes from the capture before TTS.** Scenes 3–5 are drafts: the real agent picks its own questions, wording, and recommendations.

- Rewrite `Voiceover` and `Subtitles` of scenes 3–5 so each claim matches the clip and its `demos/demoN.notes.md`: what the agent found, what it asked, what it recommended, and what it created.
- Never claim a question, recommendation, or result that no kept frame shows. When a draft claim is wrong (for example, the agent recommends deleting the installer), change the sentence, never the clip.
- Keep scenes 3–5 close to their draft length. After TTS, measure the total again; when it falls outside 85–105 s, rewrite scenes 3–5 longer or shorter, with facts from the clips only.
- Keep the token map of section 3 as the only difference between `Voiceover` and `Subtitles`.
- Write the rewritten Czech text with full diacritics, and keep the draft's voice: the narrator speaks in the first person and addresses the viewer informally (tykání).
- Update the typed prompt and the card examples in the scene's **Visuals** to what the clip shows.
- Keep the draft scripts unchanged when the Fallback Rule applies; if the total then falls outside 85–105 s, set the summary card hold anywhere from 1.5 s to 5 s to fit, and stop and report the measured scene durations if that is not enough.

### Scene 1: The Hook (~0.0 s – 11.7 s)

- **Voiceover:** *"Většina lidí neumí umělé inteligenci přesně popsat, co chce. A pak se diví, že udělala něco úplně jiného. Příkaz gril mí to otáčí: nejdřív totiž on vyzpovídá tebe."*
- **Subtitles:** *"Většina lidí neumí umělé inteligenci přesně popsat, co chce. A pak se diví, že udělala něco úplně jiného. Příkaz /grill-me to otáčí: nejdřív totiž on vyzpovídá tebe."*
- **Visuals:** Chaotic floating icons of PDFs, photos, and receipts get messed up by a "bad prompt", then rewind and snap into order as `/grill-me` lights up the center of the screen with a warm orange glow.

### Scene 2: How `/grill-me` Works & Where to Get It (~12.0 s – 27.4 s)

- **Voiceover:** *"Místo složitého zadání napíšeš jen krátkou větu. Gril mí si prohlédne tvoje soubory, najde nejasnosti a klade ti otázky, vždy s doporučenou odpovědí. Najdeš ho přímo v Antigravity, pro jiné nástroje si ho zdarma stáhneš přes skils tečka es há."*
- **Subtitles:** *"Místo složitého zadání napíšeš jen krátkou větu. /grill-me si prohlédne tvoje soubory, najde nejasnosti a klade ti otázky, vždy s doporučenou odpovědí. Najdeš ho přímo v Antigravity, pro jiné nástroje si ho zdarma stáhneš přes skills.sh."*
- **Visuals:** Clean animated diagram: a messy folder (`Moje_Soubory`) → `/grill-me` magnifying glass spotting missing details → one question card with the recommended answer first and a green highlight and the same `(Recommended)` marker the demo cards show → a tap on it. Then two badges pop in: **Antigravity** ("vestavěný") and **`skills.sh`** ("pro jiné AI nástroje").

### Scene 3: Demo 1 – Organizing Receipts & Invoices (~27.7 s – 46.8 s)

- **Voiceover:** *"První ukázka: složka účtenek a faktur pro účetní. Napíšu gril mí a že v ní chci udělat pořádek. Agent zjistí, že jedna účtenka je tam dvakrát a jedna faktura je v eurech. Zeptá se, jak soubory pojmenovat a jestli má vytvořit souhrnnou tabulku. Já jen ťuknu na doporučenou odpověď."*
- **Subtitles:** *"První ukázka: složka účtenek a faktur pro účetní. Napíšu /grill-me a že v ní chci udělat pořádek. Agent zjistí, že jedna účtenka je tam dvakrát a jedna faktura je v eurech. Zeptá se, jak soubory pojmenovat a jestli má vytvořit souhrnnou tabulku. Já jen ťuknu na doporučenou odpověď."*
- **Visuals (`demos/demo1.mp4` in phone frame):** Typed prompt: `/grill-me udělej mi pořádek ve složce Doklady_2026 pro účetní`. Zoom onto the question cards, one at a time, for example:
  - Card 1: *Jak mám doklady pojmenovat?* — *1 (Recommended) RRRR-MM-DD_Dodavatel*, *2 Ponechat původní názvy*, *3 Other*.
  - Card 2: *Mám vytvořit souhrnnou tabulku a fakturu v EUR v ní označit?* — *1 (Recommended) Ano, tabulka s přepočtem na CZK*, *2 Ne*, *3 Other*.

  Hold 1.5 s on each card, then show the tap on the recommended answer and on **Submit**.

### Scene 4: Demo 2 – Safe Cleanup of Downloads & Family Photos (~47.1 s – 66.3 s)

- **Voiceover:** *"Druhá ukázka: přeplněná složka Stažené a fotky z dovolené. Každý se bojí, že mu umělá inteligence smaže něco důležitého. Gril mí ale nic nedělá naslepo. Nejdřív se zeptá, co s rozmazanými fotkami a kam dát naskenované smlouvy. A doporučí nic nemazat, jen věci přesunout."*
- **Subtitles:** *"Druhá ukázka: přeplněná složka Stažené a fotky z dovolené. Každý se bojí, že mu umělá inteligence smaže něco důležitého. /grill-me ale nic nedělá naslepo. Nejdřív se zeptá, co s rozmazanými fotkami a kam dát naskenované smlouvy. A doporučí nic nemazat, jen věci přesunout."*
- **Visuals (`demos/demo2.mp4` in phone frame):** Horizontal swipe to the second demo. Typed prompt: `/grill-me ukliď složku Stazene a fotky z dovolené`. Zoom onto the cards, one at a time, for example:
  - Card 1: *Co s rozmazanými fotkami a starým instalátorem?* — *1 (Recommended) Přesunout do složky K_kontrole, nic nemazat*, *2 Smazat*, *3 Other*.
  - Card 2: *Kam dát naskenované smlouvy?* — *1 (Recommended) Do nové složky Smlouvy*, *2 Nechat ve složce Stazene*, *3 Other*.

  Hold 1.5 s on each card, then show the tap on the recommended answer and on **Submit**.

### Scene 5: Demo 3 – Actionable Overview from Renovation Contracts & Notes (~66.6 s – 81.5 s)

- **Voiceover:** *"Třetí ukázka: poznámky, rozpočty a smlouvy k rekonstrukci bytu. Chci z nich jasný plán. Agent se doptá na chybějící termíny řemeslníků a na rezervu v rozpočtu. Po mých odpovědích vytvoří ve složce přehledný dokument."*
- **Subtitles:** *"Třetí ukázka: poznámky, rozpočty a smlouvy k rekonstrukci bytu. Chci z nich jasný plán. Agent se doptá na chybějící termíny řemeslníků a na rezervu v rozpočtu. Po mých odpovědích vytvoří ve složce přehledný dokument."*
- **Visuals (`demos/demo3.mp4` in phone frame):** Typed prompt: `/grill-me připrav ze složky Rekonstrukce_bytu přehled rozpočtu a termínů`. Show the cards about the two missing dates and the budget reserve in quick succession, then the agent's message naming the overview file it created (show the real name and format from the capture, for example `Prehled_rekonstrukce.md`; never promise `.docx`), highlighted with a completion badge "Vše ujasněno — dokument vytvořen".

### Scene 6: Outro & Call to Action (~81.8 s – 94.0 s)

- **Voiceover:** *"Přestaň vymýšlet dokonalé zadání a nech se nejdřív vygrilovat. Příkaz gril mí najdeš přímo v Antigravity, nebo si ho zdarma stáhneš přes skils tečka es há."*
- **Subtitles:** *"Přestaň vymýšlet dokonalé zadání a nech se nejdřív vygrilovat. Příkaz /grill-me najdeš přímo v Antigravity, nebo si ho zdarma stáhneš přes skills.sh."*
- **Visuals:** The 3 mobile screens pull back as a bold, high-contrast summary card animates into the center and holds for 2.5 s after the voiceover ends. Split the command into two lines before `--skill`, so its longest line (32 characters) fits the 840 px safe box with card padding at a JetBrains Mono size of at most `38px` (0.6 em per character: 32 × 0.6 × 38 ≈ 730 px, leaving ~55 px per side for padding):
  - `/grill-me`
  - Přímo v Antigravity
  - Pro jiné AI nástroje přes `skills.sh`:
  - `npx skills add mattpocock/skills`
    `--skill grill-me grilling`
