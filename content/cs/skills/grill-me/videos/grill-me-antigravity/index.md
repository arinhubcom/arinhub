---
title: "Video: grill-me v Antigravity"
description: "Popis 85–105sekundového YouTube Shortu v češtině, který na třech ukázkách z běžného života na telefonu představuje příkaz /grill-me v Antigravity."
tags: ["skills", "antigravity", "matt", "interview"]
lastUpdated: 2026-11-29
draft: true
video:
  schema: 1
  id: grill-me-antigravity
  language: cs
  output: grill-me-short.mp4
  audience: "Běžní uživatelé počítače (živnostníci, rodiny, kancelářští pracovníci), kteří spravují složky s doklady, účtenkami, PDF a fotkami. Žádný vývojářský žargon."
  goal: "Představit příkaz /grill-me. Celý příběh se drží /grill-me: řekne, že je vestavěný v Antigravity a že jiné AI nástroje ho dostanou zdarma přes skills.sh. Nikdy nevysvětlovat Remote Control."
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
    name: cs-CZ-AntoninNeural
    rate: "+5%"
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
    - { spoken: "gril mí", written: "/grill-me" }
    - { spoken: "skils tečka es há", written: "skills.sh" }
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
      folder: Doklady_2026
      prompt: "/grill-me udělej mi pořádek ve složce Doklady_2026 pro účetní"
      cards: 2
    - id: 2
      folder: Stazene
      prompt: "/grill-me ukliď složku Stazene a fotky z dovolené"
      cards: 2
    - id: 3
      folder: Rekonstrukce_bytu
      prompt: "/grill-me připrav ze složky Rekonstrukce_bytu přehled rozpočtu a termínů"
      cards: 3
  workspace:
    - path: Doklady_2026/faktura_elektrina.pdf
      lines: ["FAKTURA 2026-0142", "Ukázková Energie s.r.o.", "Elektřina, leden 2026", "K úhradě: 2 140,00 Kč", "Splatnost: 15. 2. 2026"]
    - path: Doklady_2026/uctenka_obchod_1.jpg
      lines: ["VEČERKA U ROHU (VZOR)", "9. 1. 2026 17:42", "Papír do tiskárny   289,00", "Náplň do tiskárny   690,00", "CELKEM Kč           979,00"]
    - path: Doklady_2026/uctenka_obchod_kopie.jpg
      copy_of: Doklady_2026/uctenka_obchod_1.jpg
    - path: Doklady_2026/faktura_hosting.pdf
      lines: ["RECHNUNG / FAKTURA 7731", "Example Hosting GmbH", "Webhosting, 1. čtvrtletí 2026", "Celkem: 59,00 EUR", "Zaplaceno kartou"]
    - path: Doklady_2026/faktura_internet.pdf
      lines: ["FAKTURA 55-0193", "Ukázkový Net a.s.", "Internet domů, leden 2026", "K úhradě: 599,00 Kč"]
    - path: Stazene/dovolena_rozmazana_1.jpg
      photo: sunset
      blur: 12
    - path: Stazene/dovolena_rozmazana_2.jpg
      photo: harbor
      blur: 14
    - path: Stazene/dovolena_plaz.jpg
      photo: beach
    - path: Stazene/smlouva_sken.pdf
      scanned: true
      lines: ["SMLOUVA O ÚKLIDU", "Mezi: Jana Vzorová a Ukázkový Úklid s.r.o.", "Týdenní úklid kanceláře od 1. 3. 2026", "Cena: 2 900 Kč měsíčně"]
    - path: Stazene/najemni_smlouva_sken.pdf
      scanned: true
      lines: ["NÁJEMNÍ SMLOUVA", "Nájemce: Jana Vzorová", "Byt 4B, Vzorová 12", "Měsíční nájem: 18 500 Kč", "Doba: 1. 4. 2026 až 31. 3. 2027"]
    - path: Stazene/instalator_stary.dmg
      bytes: 4096
    - path: Rekonstrukce_bytu/rozpocet_koupelna.xlsx
      rows:
        - ["Položka", "Cena (Kč)"]
        - ["Obklady", 42000]
        - ["Sprcha a baterie", 55000]
        - ["Práce instalatéra", 38000]
        - ["Práce elektrikáře", 21000]
        - ["Celkem", "=SUM(B2:B5)"]
    - path: Rekonstrukce_bytu/terminy_remeslnici.txt
      text: |
        Rekonstrukce bytu: řemeslníci

        Instalatér: Petr Vzorový, začátek 6. 4. 2026
        Elektrikář: Tomáš Ukázka, termín zatím nedomluven
        Obkladač: Martin Příklad, termín zatím nedomluven
        Podlahy: Ukázkové Podlahy s.r.o., začátek 4. 5. 2026 (viz smlouva)
    - path: Rekonstrukce_bytu/smlouva_podlahy.pdf
      lines: ["SMLOUVA O DÍLO: PODLAHY", "Ukázkové Podlahy s.r.o.", "Dubová podlaha, 46 m2, obývací pokoj a chodba", "Začátek prací: 4. 5. 2026", "Pevná cena: 95 000 Kč"]
---

Skill `ahc-video-producer-skill` čte tuto stránku a vytvoří podle ní celý YouTube Short v češtině: nahraje tři ukázky, namluví text a video vyrenderuje. Skripty čtou front matter, tedy blok nastavení mezi řádky `---` nahoře; tělo obsahuje fakta, scény a poznámky k nahrávání. Nadpisy a popisky, které skill čte (`## Facts`, `### Scene N:`, `**Voiceover:**` a další), zůstávají anglicky. Anglická verze je v `content/en/skills/grill-me/videos/grill-me-antigravity/index.md`.

## Facts

Ověřeno 29. 11. 2026. Video nikdy netvrdí víc, než tato fakta říkají.

- Antigravity má vestavěný příkaz `/grill-me` ([dokumentace Antigravity k /grill-me](https://antigravity.google/docs/commands/grill-me/)) v aplikaci Antigravity, v CLI, v IDE a v rozšířeních IDE.
  - Nejdřív projde soubory a ptá se jen na to, co soubory nezodpoví.
  - Ptá se vždy na jednu otázku; každá odpověď ovlivní další otázku.
  - V aplikaci je každá otázka kartou nad polem pro zprávu: číslované odpovědi, doporučená je první a označená `(Recommended)`, dál `Other (write your answer)`, **Skip** a **Submit**. Zavírací tlačítko (**X**) rozhovor zruší.
  - Když nezbývá žádná otevřená otázka, agent pokračuje v úkolu podle odpovědí.
- Pro jiné AI nástroje existuje stejný nápad jako volně dostupný (MIT) skill `grill-me` v [`mattpocock/skills`](https://github.com/mattpocock/skills), který se instaluje přes `skills.sh`: `npx skills add mattpocock/skills --skill grill-me grilling`. `--skill` bere seznam, takže tento jeden příkaz nainstaluje `grill-me` i skill `grilling`, který volá. Chová se jinak (číslované kolo otázek, na které se odpovídá psaním), takže ho v ukázkách z Antigravity nikdy neukazujte.
- Antigravity Remote Control: zapněte ho v desktopové aplikaci (Settings > Application > Enable Remote Control) nebo spusťte `agy --remote-control` ve workspace. Pak otevřete `https://antigravity.google.com` přihlášeni stejným účtem Google ([dokumentace Antigravity k Remote Control](https://antigravity.google/docs/remote-control)).
- Neověřeno: jestli webová aplikace Remote Control v telefonu ukazuje kartu otázky `/grill-me` stejně jako desktopová aplikace. Zkontrolujte to v prvním záběru; pokud se liší, ukažte, co telefon opravdu ukazuje.
- Bezpečná zóna: [vertikální překryv bezpečné zóny](https://services.google.com/fh/files/misc/youtubesafezoneoverlay_vertical_final.png) od Googlu, odkazovaný z [nápovědy Google Ads](https://support.google.com/google-ads/answer/13547298). Změřený na souboru 1080×1920 dává `safe_box` výše. YouTube pro běžné Shorts nezveřejňuje vlastní tabulku v pixelech, proto platí tento přísnější rámeček.

## Scenes

Vzhled: elegantní, přívětivý tmavý režim s teplou, jemnou září kolem `/grill-me`. Vypravěč mluví v první osobě a diváku tyká.

Časy scén pocházejí ze zkušebního běhu těchto konceptů s `edge-tts` 7.3.1, nástrojem pro převod textu na řeč, hlasem `cs-CZ-AntoninNeural` a rychlostí `+5%`: namluvený text 90,0 s, plus 5 × 0,3 s pauzy a 2,5 s závěrečné karty, celkem 94,0 s. Scény 3 až 5 jsou koncepty: přepište je podle nahraných klipů dřív, než vytvoříte hlas, s plnou diakritikou a stejným tykáním.

### Scene 1: Háček

- **Voiceover:** Většina lidí neumí umělé inteligenci přesně popsat, co chce. A pak se diví, že udělala něco úplně jiného. Příkaz gril mí to otáčí: nejdřív totiž on vyzpovídá tebe.
- **Subtitles:** Většina lidí neumí umělé inteligenci přesně popsat, co chce. A pak se diví, že udělala něco úplně jiného. Příkaz /grill-me to otáčí: nejdřív totiž on vyzpovídá tebe.
- **Visuals:** Chaoticky poletující ikony PDF, fotek a účtenek se po „špatném promptu“ rozházejí, pak se přetočí zpět a srovnají se, když `/grill-me` rozsvítí střed obrazovky teplou oranžovou září.

### Scene 2: Jak /grill-me funguje a kde ho najdeš

- **Voiceover:** Místo složitého zadání napíšeš jen krátkou větu. Gril mí si prohlédne tvoje soubory, najde nejasnosti a klade ti otázky, vždy s doporučenou odpovědí. Najdeš ho přímo v Antigravity, pro jiné nástroje si ho zdarma stáhneš přes skils tečka es há.
- **Subtitles:** Místo složitého zadání napíšeš jen krátkou větu. /grill-me si prohlédne tvoje soubory, najde nejasnosti a klade ti otázky, vždy s doporučenou odpovědí. Najdeš ho přímo v Antigravity, pro jiné nástroje si ho zdarma stáhneš přes skills.sh.
- **Visuals:** Čistý animovaný diagram: neuspořádaná složka (`Moje_Soubory`), pak lupa `/grill-me`, která najde chybějící údaje, pak jedna karta otázky s doporučenou odpovědí na prvním místě, zeleným zvýrazněním a stejnou značkou `(Recommended)` jako v ukázkách, pak ťuknutí na ni. Pak vyskočí dva odznaky: **Antigravity** („vestavěný“) a **`skills.sh`** („pro jiné AI nástroje“).

### Scene 3: Ukázka 1, účtenky a faktury

- **Voiceover:** První ukázka: složka účtenek a faktur pro účetní. Napíšu gril mí a že v ní chci udělat pořádek. Agent zjistí, že jedna účtenka je tam dvakrát a jedna faktura je v eurech. Zeptá se, jak soubory pojmenovat a jestli má vytvořit souhrnnou tabulku. Já jen ťuknu na doporučenou odpověď.
- **Subtitles:** První ukázka: složka účtenek a faktur pro účetní. Napíšu /grill-me a že v ní chci udělat pořádek. Agent zjistí, že jedna účtenka je tam dvakrát a jedna faktura je v eurech. Zeptá se, jak soubory pojmenovat a jestli má vytvořit souhrnnou tabulku. Já jen ťuknu na doporučenou odpověď.
- **Visuals:** Ukázka 1 v rámečku telefonu. Přibližte karty otázek jednu po druhé, například:
  - Karta 1: *Jak mám doklady pojmenovat?*: *1 (Recommended) RRRR-MM-DD_Dodavatel*, *2 Ponechat původní názvy*, *3 Other*.
  - Karta 2: *Mám vytvořit souhrnnou tabulku a fakturu v EUR v ní označit?*: *1 (Recommended) Ano, tabulka s přepočtem na CZK*, *2 Ne*, *3 Other*.

  Na každé kartě zůstaňte 1,5 s, pak ukažte ťuknutí na doporučenou odpověď a na **Submit**.

### Scene 4: Ukázka 2, bezpečný úklid stažených souborů a fotek

- **Voiceover:** Druhá ukázka: přeplněná složka Stažené a fotky z dovolené. Každý se bojí, že mu umělá inteligence smaže něco důležitého. Gril mí ale nic nedělá naslepo. Nejdřív se zeptá, co s rozmazanými fotkami a kam dát naskenované smlouvy. A doporučí nic nemazat, jen věci přesunout.
- **Subtitles:** Druhá ukázka: přeplněná složka Stažené a fotky z dovolené. Každý se bojí, že mu umělá inteligence smaže něco důležitého. /grill-me ale nic nedělá naslepo. Nejdřív se zeptá, co s rozmazanými fotkami a kam dát naskenované smlouvy. A doporučí nic nemazat, jen věci přesunout.
- **Visuals:** Vodorovné přejetí na ukázku 2 v rámečku telefonu. Přibližte karty jednu po druhé, například:
  - Karta 1: *Co s rozmazanými fotkami a starým instalátorem?*: *1 (Recommended) Přesunout do složky K_kontrole, nic nemazat*, *2 Smazat*, *3 Other*.
  - Karta 2: *Kam dát naskenované smlouvy?*: *1 (Recommended) Do nové složky Smlouvy*, *2 Nechat ve složce Stazene*, *3 Other*.

  Na každé kartě zůstaňte 1,5 s, pak ukažte ťuknutí na doporučenou odpověď a na **Submit**.

### Scene 5: Ukázka 3, přehled z podkladů k rekonstrukci

- **Voiceover:** Třetí ukázka: poznámky, rozpočty a smlouvy k rekonstrukci bytu. Chci z nich jasný plán. Agent se doptá na chybějící termíny řemeslníků a na rezervu v rozpočtu. Po mých odpovědích vytvoří ve složce přehledný dokument.
- **Subtitles:** Třetí ukázka: poznámky, rozpočty a smlouvy k rekonstrukci bytu. Chci z nich jasný plán. Agent se doptá na chybějící termíny řemeslníků a na rezervu v rozpočtu. Po mých odpovědích vytvoří ve složce přehledný dokument.
- **Visuals:** Ukázka 3 v rámečku telefonu. Rychle za sebou ukažte karty o dvou chybějících termínech a o rezervě v rozpočtu. Pak ukažte zprávu agenta s názvem vytvořeného přehledu a odznakem „Vše ujasněno — dokument vytvořen“. Ukažte skutečný název a formát z klipu, například `Prehled_rekonstrukce.md`; nikdy neslibujte `.docx`.

### Scene 6: Závěr a výzva k akci

- **Voiceover:** Přestaň vymýšlet dokonalé zadání a nech se nejdřív vygrilovat. Příkaz gril mí najdeš přímo v Antigravity, nebo si ho zdarma stáhneš přes skils tečka es há.
- **Subtitles:** Přestaň vymýšlet dokonalé zadání a nech se nejdřív vygrilovat. Příkaz /grill-me najdeš přímo v Antigravity, nebo si ho zdarma stáhneš přes skills.sh.
- **Visuals:** Tři obrazovky telefonů odjedou dozadu a do středu přiletí výrazná, kontrastní závěrečná karta, která zůstane i po skončení hlasu. Příkaz rozdělte na dva řádky před `--skill`, aby se jeho nejdelší řádek (32 znaků) vešel do bezpečné zóny při velikosti JetBrains Mono nejvýš `38px`:
  - `/grill-me`
  - Přímo v Antigravity
  - Pro jiné AI nástroje přes `skills.sh`:
  - `npx skills add mattpocock/skills`
    `--skill grill-me grilling`

## Capture notes

- Otevřete ukázkový workspace v Antigravity a zapněte Remote Control, jak říkají fakta výše.
- Do toho workspace nikdy neinstalujte skill ze `skills.sh`; ukazuje se vestavěný příkaz.
- Přihlaste se ke Googlu ručně v prohlížeči, který skill spustí; Google může zablokovat přihlášení v prohlížeči spuštěném automatizací.
- Před prvním záběrem vyberte instanci workspace v přepínači instancí webové aplikace.
- Použijte záložní řešení, když se nemá kdo přihlásit, Google přihlášení zablokuje, není dostupná žádná relace Remote Control na workspace, nebo zobrazení telefonu neukazuje kartu `/grill-me`, na kterou jde ťuknout.
- Vzhled záložního řešení: obecná hlavička s nápisem „Antigravity“, bez převzatých log a grafiky; karta odpovídá kartě aplikace z faktů výše.
- České a anglické video sdílí ladicí port prohlížeče, proto je nahrávejte jedno po druhém, nikdy souběžně.

## Sources

- [Antigravity: příkaz /grill-me](https://antigravity.google/docs/commands/grill-me/)
- [Antigravity: Remote Control](https://antigravity.google/docs/remote-control)
- [mattpocock/skills na GitHubu](https://github.com/mattpocock/skills)
- [Nápověda Google Ads: bezpečná zóna vertikálního videa na YouTube](https://support.google.com/google-ads/answer/13547298)
