# Dummy workspace and demo capture

Part of the production prompt in [_prompt.md](_prompt.md).

## 2. DUMMY WORKSPACE & MOBILE DEMO CAPTURE (`agent-browser`)

Use `agent-browser` 0.45.0 or newer (`agent-browser --version`; each dot-separated part compares as an integer, so 0.6.0 is older than 0.45.0; 0.6.0 records WebM only and has no `--fps`). To upgrade, run `type -a agent-browser` (`where agent-browser` on Windows) and upgrade the copy listed first with the package manager that owns it: `bun add -g agent-browser@latest` for a path under `~/.bun/`, `npm i -g agent-browser@latest` for a path under `npm prefix -g`, and the tool that installed it (for example Homebrew or pnpm) for any other path. Check `--version` again; if it still shows an older version, stop and report the paths from `type -a`. Read `agent-browser skills get core` first.

Record `60 fps` H.264 clips `demos/demo1.mp4`, `demos/demo2.mp4`, `demos/demo3.mp4` of the Antigravity Remote Control web app in its mobile view, running `/grill-me` on the dummy workspace. Work in this order: capture the clips, rewrite each demo scene's script from its clip (section 4 in [_audio-and-script.md](_audio-and-script.md)), generate the voiceover (section 3), then trim each clip to its scene's measured length.

Use the Fallback Rule (step 4) when steps 1–2 are done and any of these stops the capture:

- No person is there to sign in to Google, or Google blocks the sign-in.
- No signed-in Remote Control session on `demo_workspace/` is reachable.
- The mobile view shows no `/grill-me` question card, or a tap cannot answer it.

### Step-by-Step Capture Workflow:

1. **Build the Dummy Workspace from a Script:** Never record over private user files. Write `make_workspace.py`, which finds the `demo_workspace/` folder next to it by its absolute path, creates it when missing, or else empties only its contents, and fills it again; it never deletes the folder itself, so the workspace Antigravity has open stays valid. It stops if `demo_workspace/` is a symbolic link, and deletes any link inside it as a link, never following it. It builds with the three Czech sample folders below. Every file must really hold the fact its demo shows, because the agent reads the files; use only fictitious names, suppliers, and amounts, never a real company or person. Generate the files with Python libraries, for example Pillow for photos and receipts (`ImageFilter.GaussianBlur` for the blurred ones), `fpdf2` for invoices and contracts (a scanned-looking PDF holds a slightly rotated, noisy image of its page), and `openpyxl` for the budget.
   - `Doklady_2026/`
     - `faktura_elektrina.pdf`: invoice from a fictitious supplier, amount in CZK.
     - `uctenka_obchod_1.jpg` and `uctenka_obchod_kopie.jpg`: the same receipt twice (the one duplicate).
     - `faktura_hosting.pdf`: invoice with the amount in EUR (the one EUR document).
     - `faktura_internet.pdf`: invoice in CZK.
   - `Stazene/`
     - `dovolena_rozmazana_1.jpg` and `dovolena_rozmazana_2.jpg`: two visibly blurred photos.
     - `dovolena_plaz.jpg`: a sharp photo.
     - `smlouva_sken.pdf` and `najemni_smlouva_sken.pdf`: two scanned-looking contracts.
     - `instalator_stary.dmg`: a small dummy file.
   - `Rekonstrukce_bytu/`
     - `rozpocet_koupelna.xlsx`: bathroom budget with no reserve row.
     - `terminy_remeslnici.txt`: tradespeople list with the dates missing for two of them.
     - `smlouva_podlahy.pdf`: flooring contract with a fixed date and price.
2. **Prepare Antigravity:** Use Antigravity 2.26.0 or newer, open `demo_workspace/` as the workspace, and turn on Remote Control (section 0 in [_facts-and-specs.md](_facts-and-specs.md)). Do not install the `skills.sh` skill there; the built-in command is the one to show.
3. **Open a Sharp, Signed-In Browser in Mobile View:** A 390×844 capture at scale 1 is too soft for a 1080×1920 frame, `--auto-connect` cannot add launch flags to a running Chrome, and Google may block sign-in in a browser that automation launched. Start your own Chrome with a real device scale of 3, a debugging port, and a profile outside the repository; sign in to Google there by hand; then attach `agent-browser` to it and pass `--cdp 9222` on every command. Emulate an iPhone 14 with `set device`: 390×844 CSS pixels at scale 3, touch input, and an iPhone user agent, so the web app serves its mobile view. Touch events exist only after the next navigation, so reload. The Czech and English prompts share this port and profile, so run their captures one after another, never in parallel:
   ```bash
   # google-chrome is the Linux name; on macOS run "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome", on Windows chrome.exe, with the same flags.
   google-chrome --force-device-scale-factor=3 --remote-debugging-port=9222 --user-data-dir="$HOME/.cache/grill-me-short/chrome-profile" https://antigravity.google.com &
   until curl -sf http://127.0.0.1:9222/json/version >/dev/null; do sleep 1; done
   # Sign in to Google in this window by hand, then:
   agent-browser --cdp 9222 set device "iPhone 14"
   agent-browser --cdp 9222 reload
   ```
   - Take a screenshot and check that the web app shows its mobile layout, not the desktop layout squeezed to 390 px.
   - Pick the workspace instance in the instance switcher.
   - Hide personal email addresses, instance or host names, and system user paths with injected CSS before recording; re-check after every navigation.
4. **Record the 3 Demos:** Run `make_workspace.py` and start a new Antigravity conversation before every take: the agent renames, moves, and creates files, so each take needs fresh files and a conversation that remembers no earlier take.
   ```bash
   agent-browser --cdp 9222 record start ./demos/demo1.mp4 --fps 60
   # Use `agent-browser --cdp 9222 snapshot -i` to find the refs, `fill` the message box with the demo prompt, `tap` the send button, and wait for the first question card; every command, CSS injection included, also takes `--cdp 9222`.
   # For each card: hold ~1.5 s, `tap` the (Recommended) answer, then `tap` Submit.
   agent-browser --cdp 9222 record stop
   ```
   - Use `tap`, never `click`: `tap` sends touch events, as a phone does. Leave out `--cursor`: its overlay draws a mouse pointer and ignores touch input.
   - Before each tap, add one line `{"t": <seconds since record start>, "x": <CSS px>, "y": <CSS px>}` to `demos/demoN.taps.jsonl` (JSON Lines), with the centre of the element's box from `boundingbox @ref`.
   - Draw the tap ripples from that file: map each `t` through the same cuts and speed changes as its clip. Put each ripple inside the element that shows the clip, so it pans and zooms with the clip, at `x·3 − crop_x`, `y·3 − crop_y` in the clip's own pixels; `crop_x`, `crop_y` is the top-left corner of any `ffmpeg` crop, in source pixels (0 without a crop).
   - After each take, write `demos/demoN.notes.md`: each card's question, its answers, the one marked `(Recommended)`, and the agent's final message. Section 4 rewrites the script from these notes.
   - Check that `record stop` does not report `"capture": "screenshots"`; if it does, the real device scale does not match the emulated one and the clip is not true 60 fps.
   - `record start` records the open tab as it is, so the device emulation and the hiding CSS stay; still check the first frames of each clip; cut any frame that shows an email, host name or user path.
   - **Pacing & Trimming:** Use `ffmpeg` to trim long thinking spinners, but **keep a `1.2–1.5 s` reading hold** on each question card and on each tap.
   - **Fitting a Scene:** A demo has several cards, one after another; keep the 1–3 cards the rewritten voiceover names and cut the rest. Fit each trimmed clip to its scene's voiceover: speed up typing and streaming parts (max 2×) or cut them when the clip is longer; hold the last frame when it is shorter. Never speed up a reading hold.
   - **Fallback Rule:** If one of the stops listed above occurs, build a reusable HTML/CSS mobile chat component inside `hyperframes` that follows the documented App card: question title, numbered answers with the `(Recommended)` one first, `Other (write your answer)`, **Skip** and **Submit**, a message box below, and animated touch tap ripples. Use a generic header labelled "Antigravity" with no copied logos or artwork. Structure it so real `demos/demo1.mp4`–`demo3.mp4` files override the simulation when present.
