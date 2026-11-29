# Facts and video specs

Part of the production prompt in [_prompt.md](_prompt.md).

## 0. FACTS THIS PROMPT RELIES ON (verified 2026-11-29)

- Antigravity has a built-in `/grill-me` command ([docs](https://antigravity.google/docs/commands/grill-me/)) in the Antigravity App, CLI, IDE, and IDE extensions:
  - It explores the files first and asks only what the files cannot answer.
  - It asks **one question at a time**; each answer shapes the next question.
  - In the App, each question is a card above the message box: numbered answers, the recommended one first and marked `(Recommended)`, then `Other (write your answer)`, **Skip**, and **Submit**. The close button (**X**) cancels the interview.
  - When no open question remains, the agent continues with the task using the answers.
- For other AI tools, the same idea ships as the free (MIT) `grill-me` skill in [`mattpocock/skills`](https://github.com/mattpocock/skills), installed through `skills.sh`: `npx skills add mattpocock/skills --skill grill-me grilling` (its `grill-me` only calls `grilling`, and `--skill` takes a list of names, so this one command installs both). It behaves differently (a numbered round of questions, answered by typing), so never show it in the Antigravity demos.
- Antigravity Remote Control: enable it in the desktop app (Settings > Application > Enable Remote Control) or run `agy --remote-control` in the workspace, then open `https://antigravity.google.com` signed in with the same Google Account ([docs](https://antigravity.google/docs/remote-control)).
- Not verified: whether the Remote Control web app on a phone shows the `/grill-me` question card exactly as the desktop App does. Check it in the first capture, in the mobile view that `set device "iPhone 14"` gives ([_capture.md](_capture.md)); if it differs, show what the phone really shows. If it shows no card that a tap can answer, the Fallback Rule there applies.

---

## 1. VIDEO SPECS & SAFE ZONES

- **Engine:** `hyperframes` skill (HTML/CSS/GSAP rendered to MP4). Set `data-width="1080" data-height="1920" data-fps="60"` (9:16 vertical) on the root composition; the default is 1920×1080 at 30 fps.
- **Duration:** Target `85–105 s`, hard cap `< 120.0 s`.
- **Target Audience:** Everyday computer users (freelancers, families, office workers) managing folders of documents, receipts, PDFs, and photos—zero developer jargon.
- **Visual Style:** Sleek, approachable dark-mode aesthetic (`#090A0F` background with warm subtle glow, `#F97316` primary accent for `/grill-me`, `#38BDF8` secondary UI accent, `#22C55E` for the recommended answer).
- **Typography & Czech Diacritics:** Use Inter (body and captions) and JetBrains Mono (`/grill-me`, `skills.sh`, commands). The fonts bundled with `hyperframes` hold only basic Latin, so ship both the `latin` and `latin-ext` `.woff2` subsets in `assets/fonts/`, one `@font-face` per subset, each with the `unicode-range` copied from that subset's block in the Google Fonts CSS (without it, the last rule wins and the other subset is never used); `latin` holds `áéíúý` and punctuation such as `—`, `latin-ext` holds `ěščřžůďťň`, so `ěščřžýáíéůúďťň` render even offline or in a cloud render.
- **Safe Zones:** Use Google's official vertical overlay ([YouTube vertical video ads safe zone](https://services.google.com/fh/files/misc/youtubesafezoneoverlay_vertical_final.png), linked from [Google Ads Help](https://support.google.com/google-ads/answer/13547298)). Measured on the 1080×1920 file, the safe box is `x 48–887`, `y 289–1246` (840×958 px): margins top `289`, bottom `673`, left `48`, right `192`. YouTube publishes no separate pixel table for organic Shorts, so treat this stricter box as the rule.
  - Keep every caption, readable UI text, badge, and card inside the safe box.
  - Captions: a band anchored to the bottom of the safe box, `y 1040–1226`, max 2 lines, max width `800px` (`x 68–868`), font size ≥ `56px`, high-contrast backing plate.
  - Phone frame: its body may extend outside the safe box, but the text a viewer must read (typed prompt, question card, recommended answer, completion message) stays inside `x 48–887`, `y 289–1020`; zoom the recording to get it there.
