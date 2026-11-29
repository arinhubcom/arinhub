---
title: "Video: grill-me in Antigravity"
description: "The description of an 85 to 105 second YouTube Short that shows the /grill-me command in Antigravity through three everyday demos on a phone."
tags: ["skills", "antigravity", "matt", "interview"]
lastUpdated: 2026-11-29
draft: true
video:
  schema: 1
  id: grill-me-antigravity
  language: en
  output: grill-me-short.mp4
  audience: "Everyday computer users (freelancers, families, office workers) who manage folders of documents, receipts, PDFs, and photos. Use zero developer jargon."
  goal: "Introduce the /grill-me command. Keep 100% of the story on /grill-me: say it is built into Antigravity and that other AI tools get it free through skills.sh. Never explain Remote Control."
  format:
    width: 1080
    height: 1920
    fps: 60
  duration:
    min: 85
    max: 105
    cap: 120
  voice:
    engine: edge-tts
    name: en-US-AndrewNeural
    rate: "+0%"
    scene_pause: 0.3
  loudness:
    voice_lufs: -14
    sfx_lufs: -28
  sfx: ["whoosh", "tap"]
  style:
    background: "#090A0F"
    accent: "#F97316"
    secondary: "#38BDF8"
    recommended: "#22C55E"
    text: "#F8FAFC"
    font_body: Inter
    font_mono: JetBrains Mono
  safe_box: { x: 48, y: 289, width: 840, height: 958 }
  readable_box: { x: 48, y: 289, width: 840, height: 732 }
  captions:
    box: { x: 68, y: 1040, width: 800, height: 186 }
    max_lines: 2
    min_font_px: 56
    words_min: 3
    words_max: 6
  token_map:
    - { spoken: "grill me", written: "/grill-me" }
    - { spoken: "skills dot S H", written: "skills.sh" }
  summary_card:
    hold: 2.5
    hold_min: 1.5
    hold_max: 5
  capture:
    tool: agent-browser
    min_version: 0.45.0
    app: Antigravity
    app_min_version: 2.26.0
    app_url: https://antigravity.google.com
    device: iPhone 14
    viewport: { width: 390, height: 844 }
    scale: 3
    fps: 60
    card_hold: { min: 1.2, max: 1.5 }
    max_speedup: 2
    fallback: html-mock
  scenes:
    - { id: 1, kind: motion }
    - { id: 2, kind: motion }
    - { id: 3, kind: demo, demo: 1 }
    - { id: 4, kind: demo, demo: 2 }
    - { id: 5, kind: demo, demo: 3 }
    - { id: 6, kind: outro, summary_card: true }
  demos:
    - id: 1
      folder: Receipts_2026
      prompt: "/grill-me tidy up the Receipts_2026 folder for my accountant"
      cards: 2
    - id: 2
      folder: Downloads
      prompt: "/grill-me clean up my Downloads folder and vacation photos"
      cards: 2
    - id: 3
      folder: Apartment_Renovation
      prompt: "/grill-me turn the Apartment_Renovation folder into a budget and schedule overview"
      cards: 3
  workspace:
    - path: Receipts_2026/electricity_invoice.pdf
      lines: ["INVOICE 2026-0142", "Example Power Co.", "Electricity, January 2026", "Total due: USD 84.20", "Due date: 2026-02-15"]
    - path: Receipts_2026/store_receipt_1.jpg
      lines: ["CORNER MARKET (SAMPLE)", "2026-01-09 17:42", "Printer paper   12.99", "Ink cartridge   31.50", "TOTAL USD       44.49"]
    - path: Receipts_2026/store_receipt_copy.jpg
      copy_of: Receipts_2026/store_receipt_1.jpg
    - path: Receipts_2026/hosting_invoice.pdf
      lines: ["RECHNUNG / INVOICE 7731", "Example Hosting GmbH", "Web hosting, Q1 2026", "Total: EUR 59.00", "Paid by card"]
    - path: Receipts_2026/internet_invoice.pdf
      lines: ["INVOICE 55-0193", "Example Net Inc.", "Home internet, January 2026", "Total due: USD 49.99"]
    - path: Downloads/vacation_blurry_1.jpg
      photo: sunset
      blur: 12
    - path: Downloads/vacation_blurry_2.jpg
      photo: harbor
      blur: 14
    - path: Downloads/vacation_beach.jpg
      photo: beach
    - path: Downloads/contract_scan.pdf
      scanned: true
      lines: ["SERVICE CONTRACT", "Between: Jamie Example and Example Cleaning Ltd.", "Weekly office cleaning from 2026-03-01", "Price: USD 120.00 per month"]
    - path: Downloads/lease_scan.pdf
      scanned: true
      lines: ["LEASE AGREEMENT", "Tenant: Jamie Example", "Unit 4B, 12 Sample Street", "Monthly rent: USD 1,450.00", "Term: 2026-04-01 to 2027-03-31"]
    - path: Downloads/old_installer.dmg
      bytes: 4096
    - path: Apartment_Renovation/bathroom_budget.xlsx
      rows:
        - ["Item", "Cost (USD)"]
        - ["Tiles", 1850]
        - ["Shower and fittings", 2400]
        - ["Plumber labor", 1600]
        - ["Electrician labor", 900]
        - ["Total", "=SUM(B2:B5)"]
    - path: Apartment_Renovation/tradespeople_schedule.txt
      text: |
        Apartment renovation: tradespeople

        Plumber: Riley Example, start 2026-04-06
        Electrician: Morgan Example, start date not agreed yet
        Tiler: Casey Example, start date not agreed yet
        Flooring: Example Floors Ltd., start 2026-05-04 (see contract)
    - path: Apartment_Renovation/flooring_contract.pdf
      lines: ["FLOORING CONTRACT", "Example Floors Ltd.", "Oak flooring, 46 m2, living room and hall", "Start date: 2026-05-04", "Fixed price: USD 3,980.00"]
---

The `ahc-video-producer-skill` skill reads this page and builds the whole YouTube Short: it records three demos, writes the voice, and renders the file. Scripts read the front matter, the settings block between the `---` lines at the top; the body holds the facts, scenes, and capture notes. The Czech version is described in `content/cs/skills/grill-me/videos/grill-me-antigravity/index.md`.

## Facts

Checked on 2026-11-29. Never let the video claim more than these facts say.

- Antigravity has a built-in `/grill-me` command ([Antigravity /grill-me docs](https://antigravity.google/docs/commands/grill-me/)) in the Antigravity App, CLI, IDE, and IDE extensions.
  - It explores the files first and asks only what the files cannot answer.
  - It asks one question at a time; each answer shapes the next question.
  - In the App, each question is a card above the message box: numbered answers, the recommended one first and marked `(Recommended)`, then `Other (write your answer)`, **Skip**, and **Submit**. The close button (**X**) cancels the interview.
  - When no open question remains, the agent continues with the task using the answers.
- For other AI tools, the same idea ships as the free (MIT) `grill-me` skill in [`mattpocock/skills`](https://github.com/mattpocock/skills), installed through `skills.sh`: `npx skills add mattpocock/skills --skill grill-me grilling`. `--skill` takes a list, so this one command installs `grill-me` and the `grilling` skill it calls. It behaves differently (a numbered round of questions, answered by typing), so never show it in the Antigravity demos.
- Antigravity Remote Control: turn it on in the desktop app (Settings > Application > Enable Remote Control) or run `agy --remote-control` in the workspace. Then open `https://antigravity.google.com` signed in with the same Google Account ([Antigravity Remote Control docs](https://antigravity.google/docs/remote-control)).
- Not verified: whether the Remote Control web app on a phone shows the `/grill-me` question card exactly as the desktop App does. Check it in the first take; if it differs, show what the phone really shows.
- Safe zone: Google's [vertical safe zone overlay](https://services.google.com/fh/files/misc/youtubesafezoneoverlay_vertical_final.png), linked from [Google Ads Help](https://support.google.com/google-ads/answer/13547298). Measured on the 1080×1920 file, it gives `safe_box` above. YouTube publishes no separate pixel table for organic Shorts, so this stricter box is the rule.

## Scenes

The look is a sleek, approachable dark mode with a warm, subtle glow around `/grill-me`.

Scene times come from a test run of these draft scripts with `edge-tts` 7.3.1, the text-to-speech tool, `en-US-AndrewNeural`, `+0%`: voiceover 84.0 s, plus 5 × 0.3 s pauses and the 2.5 s summary card, 88.0 s in all. At `+5%` the total drops below 85 s, so keep `+0%`. Scenes 3 to 5 are drafts: rewrite them from the recorded clips before you generate the voice.

### Scene 1: The hook

- **Voiceover:** Most people can't tell an AI exactly what they want. Then they're surprised when it does something completely different. The grill me command flips that around: first, it interviews you.
- **Subtitles:** Most people can't tell an AI exactly what they want. Then they're surprised when it does something completely different. The /grill-me command flips that around: first, it interviews you.
- **Visuals:** Chaotic floating icons of PDFs, photos, and receipts get messed up by a "bad prompt", then rewind and snap into order as `/grill-me` lights up the center of the screen with a warm orange glow.

### Scene 2: How /grill-me works and where to get it

- **Voiceover:** Instead of writing a long, perfect request, you type one short sentence. Grill me looks through your files, finds what's unclear, and asks you questions, always with a recommended answer. It's built right into Antigravity, and other AI tools can get it free from skills dot S H.
- **Subtitles:** Instead of writing a long, perfect request, you type one short sentence. /grill-me looks through your files, finds what's unclear, and asks you questions, always with a recommended answer. It's built right into Antigravity, and other AI tools can get it free from skills.sh.
- **Visuals:** A clean animated diagram: a messy folder (`My_Files`), then a `/grill-me` magnifying glass that spots missing details, then one question card with the recommended answer first, a green highlight, and the same `(Recommended)` marker the demo cards show, then a tap on it. Two badges pop in: **Antigravity** ("built in") and **`skills.sh`** ("for other AI tools").

### Scene 3: Demo 1, receipts and invoices

- **Voiceover:** Demo one: a folder of receipts and invoices for my accountant. I type grill me and say I want it tidied up. The agent finds one receipt saved twice and one invoice in euros. It asks how to name the files and whether to build a summary table. I just tap the recommended answer.
- **Subtitles:** Demo one: a folder of receipts and invoices for my accountant. I type /grill-me and say I want it tidied up. The agent finds one receipt saved twice and one invoice in euros. It asks how to name the files and whether to build a summary table. I just tap the recommended answer.
- **Visuals:** Demo 1 in a phone frame. Zoom onto the question cards, one at a time, for example:
  - Card 1: *How should I name the files?*: *1 (Recommended) YYYY-MM-DD_Supplier*, *2 Keep the original names*, *3 Other*.
  - Card 2: *Should I build a summary table and flag the euro invoice in it?*: *1 (Recommended) Yes, with amounts converted to USD*, *2 No*, *3 Other*.

  Hold 1.5 s on each card, then show the tap on the recommended answer and on **Submit**.

### Scene 4: Demo 2, safe cleanup of downloads and photos

- **Voiceover:** Demo two: an overflowing Downloads folder and vacation photos. Everyone worries that AI will delete something important. But grill me never acts blindly. First it asks what to do with the blurry photos and where to put the scanned contracts. And it recommends deleting nothing, only moving files.
- **Subtitles:** Demo two: an overflowing Downloads folder and vacation photos. Everyone worries that AI will delete something important. But /grill-me never acts blindly. First it asks what to do with the blurry photos and where to put the scanned contracts. And it recommends deleting nothing, only moving files.
- **Visuals:** A horizontal swipe to demo 2 in the phone frame. Zoom onto the cards, one at a time, for example:
  - Card 1: *What should I do with the blurry photos and the old installer?*: *1 (Recommended) Move them to a To_Review folder, delete nothing*, *2 Delete them*, *3 Other*.
  - Card 2: *Where should I put the scanned contracts?*: *1 (Recommended) Into a new Contracts folder*, *2 Leave them in Downloads*, *3 Other*.

  Hold 1.5 s on each card, then show the tap on the recommended answer and on **Submit**.

### Scene 5: Demo 3, an overview from renovation notes

- **Voiceover:** Demo three: notes, budgets, and contracts for an apartment renovation. I want a clear plan. The agent asks about missing dates for the tradespeople and about a budget buffer. After my answers, it creates a clear overview document in the folder.
- **Subtitles:** Demo three: notes, budgets, and contracts for an apartment renovation. I want a clear plan. The agent asks about missing dates for the tradespeople and about a budget buffer. After my answers, it creates a clear overview document in the folder.
- **Visuals:** Demo 3 in the phone frame. Show the cards about the two missing dates and the budget buffer in quick succession. Then show the agent's message that names the overview file it created, with a completion badge "All clear — document created". Show the real name and format from the clip, for example `Renovation_Overview.md`; never promise `.docx`.

### Scene 6: Outro and call to action

- **Voiceover:** Stop trying to write the perfect request, and let it grill you first. Find grill me right inside Antigravity, or get it free from skills dot S H.
- **Subtitles:** Stop trying to write the perfect request, and let it grill you first. Find /grill-me right inside Antigravity, or get it free from skills.sh.
- **Visuals:** The three phone screens pull back as a bold, high-contrast summary card animates into the center and holds after the voice ends. Split the command into two lines before `--skill`, so its longest line (32 characters) fits the safe box at a JetBrains Mono size of at most `38px`:
  - `/grill-me`
  - Built into Antigravity
  - For other AI tools, via `skills.sh`:
  - `npx skills add mattpocock/skills`
    `--skill grill-me grilling`

## Capture notes

- Open the sample workspace in Antigravity and turn on Remote Control, as the facts above say.
- Never install the `skills.sh` skill in that workspace; the built-in command is the one to show.
- Sign in to Google by hand in the browser the skill starts; Google may block a sign-in in a browser that automation launched.
- Pick the workspace instance in the web app's instance switcher before the first take.
- Use the fallback when no person can sign in, Google blocks the sign-in, no Remote Control session on the workspace is reachable, or the phone view shows no `/grill-me` card that a tap can answer.
- Fallback look: a generic header labelled "Antigravity", with no copied logos or artwork; the card follows the App card in the facts above.
- Record the Czech and English videos one after another, never at the same time; they share the browser's debugging port.

## Sources

- [Antigravity: the /grill-me command](https://antigravity.google/docs/commands/grill-me/)
- [Antigravity: Remote Control](https://antigravity.google/docs/remote-control)
- [mattpocock/skills on GitHub](https://github.com/mattpocock/skills)
- [Google Ads Help: YouTube vertical video safe zone](https://support.google.com/google-ads/answer/13547298)
