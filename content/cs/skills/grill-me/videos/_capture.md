# Dummy workspace and demo capture

Part of the production prompt in [_prompt.md](_prompt.md).

## 2. DUMMY WORKSPACE & MOBILE DEMO CAPTURE (`agent-browser`)

Use `agent-browser` 0.45.0 or newer (`agent-browser --version`; each dot-separated part compares as an integer, so 0.6.0 is older than 0.45.0; 0.6.0 records WebM only and has no `--fps` or `--cursor`). On an older version run `npm i -g agent-browser@latest` and check again. Read `agent-browser skills get core` first. Record `60 fps` H.264 clips `demos/demo1.mp4`, `demos/demo2.mp4`, `demos/demo3.mp4` of the Antigravity Remote Control web app running `/grill-me` on the dummy workspace. Use the Fallback Rule only when steps 1–2 are done and step 3 cannot be finished: no person is there to sign in, Google blocks the sign-in, or no signed-in Remote Control session is reachable. Generate the voiceover (section 3 in [_audio-and-script.md](_audio-and-script.md)) before trimming the clips, because each clip is fitted to its scene's measured length.

### Step-by-Step Capture Workflow:

1. **Create Safe Dummy Folders First:** Never record over private user files. Create `demo_workspace/` with three Czech sample folders. Every file must really hold the fact its demo shows, because the agent reads the files; use only fictitious names, suppliers, and amounts, never a real company or person.
   - `Doklady_2026/`
     - `faktura_elektrina.pdf`: invoice from a fictitious supplier, amount in CZK.
     - `uctenka_obchod_1.jpg` and `uctenka_obchod_kopie.jpg`: the same receipt twice (the one duplicate).
     - `faktura_hosting.pdf`: invoice with the amount in EUR (the one EUR document).
     - `faktura_internet.pdf`: invoice in CZK.
   - `Stazene/`
     - `dovolena_rozmazana_1.jpg` and `dovolena_rozmazana_2.jpg`: two visibly blurred photos (for example, Gaussian blur).
     - `dovolena_plaz.jpg`: a sharp photo.
     - `smlouva_sken.pdf` and `najemni_smlouva_sken.pdf`: two scanned-looking contracts.
     - `instalator_stary.dmg`: a small dummy file.
   - `Rekonstrukce_bytu/`
     - `rozpocet_koupelna.xlsx`: bathroom budget with no reserve row.
     - `terminy_remeslnici.txt`: tradespeople list with the dates missing for two of them.
     - `smlouva_podlahy.pdf`: flooring contract with a fixed date and price.
2. **Prepare Antigravity:** Use Antigravity 2.26.0 or newer, open `demo_workspace/` as the workspace, and turn on Remote Control (section 0 in [_facts-and-specs.md](_facts-and-specs.md)). Do not install the `skills.sh` skill there; the built-in command is the one to show.
3. **Open a Sharp, Signed-In Browser:** A 390×844 capture at scale 1 is too soft for a 1080×1920 frame, `--auto-connect` cannot add launch flags to a running Chrome, and Google may block sign-in in a browser that automation launched. Start your own Chrome with a real device scale, a debugging port, and a profile outside the repository; sign in to Google there by hand; then attach `agent-browser` to it and pass `--cdp 9222` on every command. The Czech and English prompts share this port and profile, so run their captures one after another, never in parallel:
   ```bash
   # google-chrome is the Linux name; on macOS run "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome", on Windows chrome.exe, with the same flags.
   google-chrome --force-device-scale-factor=3 --remote-debugging-port=9222 --user-data-dir="$HOME/.cache/grill-me-short/chrome-profile" https://antigravity.google.com &
   until curl -sf http://127.0.0.1:9222/json/version >/dev/null; do sleep 1; done
   # Sign in to Google in this window by hand, then:
   agent-browser --cdp 9222 set viewport 390 844 3
   ```
   - Pick the workspace instance in the instance switcher.
   - Hide personal email addresses, instance or host names, and system user paths with injected CSS before recording; re-check after every navigation.
4. **Record the 3 Demos:**
   ```bash
   agent-browser --cdp 9222 record start ./demos/demo1.mp4 --fps 60 --cursor
   # Use `agent-browser --cdp 9222 snapshot -i` to find the message box ref, submit the demo prompt, and wait for the first question card; every click, fill and CSS injection also takes `--cdp 9222`.
   # For each card: hold ~1.5 s, tap the (Recommended) answer, then tap Submit.
   agent-browser --cdp 9222 record stop
   ```
   - Check that `record stop` does not report `"capture": "screenshots"`; if it does, the device scale does not match and the clip is not true 60 fps.
   - Right after `record start`, inject the hiding CSS again (the recording may use a fresh page context) and check the first frames of each clip; cut any frame that shows an email, host name or user path.
   - **Pacing & Trimming:** Use `ffmpeg` to trim long thinking spinners, but **keep a `1.2–1.5 s` reading hold** on each question card and on each tap.
   - **Fitting a Scene:** A demo has several cards, one after another; keep the 1–3 cards the voiceover names and cut the rest. Fit each trimmed clip to its scene's voiceover: speed up typing and streaming parts (max 2×) or cut them when the clip is longer; hold the last frame when it is shorter. Never speed up a reading hold.
   - **Fallback Rule:** If step 3 cannot be finished (see above), or no signed-in Remote Control session on `demo_workspace/` is reachable, build a reusable HTML/CSS mobile chat component inside `hyperframes` that follows the documented App card: question title, numbered answers with the `(Recommended)` one first, `Other (write your answer)`, **Skip** and **Submit**, a message box below, and animated touch tap ripples. Use a generic header labelled "Antigravity" with no copied logos or artwork. Structure it so real `demos/demo1.mp4`–`demo3.mp4` files override the simulation when present.
