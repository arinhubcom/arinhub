# Video: grill-me v Antigravity

Tato složka obsahuje produkční prompt pro 85–105sekundový YouTube Short v češtině. Short ukazuje příkaz `/grill-me` v Antigravity, AI aplikaci od Googlu, na třech ukázkách z běžného života na telefonu. Prompt přečte AI agent a celé video podle něj vytvoří. Anglická verze je v `content/en/skills/grill-me/videos/grill-me-antigravity/`.

## Soubory

| Soubor | Co obsahuje |
| --- | --- |
| 🧭 [`_prompt.md`](_prompt.md) | Zadání a pořadí, v jakém číst jednotlivé části |
| 📌 [`_facts-and-specs.md`](_facts-and-specs.md) | Ověřená fakta, rozměr videa, barvy, písma, bezpečné zóny |
| 🎬 [`_capture.md`](_capture.md) | Ukázkové soubory a nahrávání ukázek v telefonu |
| 🎙️ [`_audio-and-script.md`](_audio-and-script.md) | Hlas, titulky a scénář šesti scén |
| ✅ [`_qa-checklist.md`](_qa-checklist.md) | Kontroly, po kterých je video hotové |

## Postup

```mermaid
flowchart TD
    A("Zkontrolujte verze:<br/>agent-browser,<br/>Antigravity, edge-tts,<br/>ffmpeg") --> B("Vytvořte<br/>demo_workspace/<br/>skriptem<br/>make_workspace.py")
    B --> C("Otevřete ji<br/>v Antigravity a zapněte<br/>Remote Control")
    C --> D("Spusťte Chrome,<br/>přihlaste se ručně,<br/>set device iPhone 14")
    D --> E{"Jste přihlášeni,<br/>session je dostupná<br/>a první pokus ukazuje<br/>kartu, na kterou<br/>jde ťuknout?"}
    E -- ano --> F("Nahrajte ukázky<br/>1 až 3 přes tap;<br/>před každým pokusem<br/>obnovte workspace")
    E -- ne --> G("Fallback: postavte<br/>HTML/CSS chat<br/>telefonu; scénáře<br/>nechte beze změny")
    F --> H("Přepište Voiceover<br/>a Subtitles scén<br/>3 až 5 podle nahrávek")
    H --> I("Vygenerujte hlas<br/>a časování slov<br/>přes edge-tts")
    G --> I
    I --> J("Zkraťte každou<br/>nahrávku na změřenou<br/>délku scény")
    J --> K("Složte video<br/>v hyperframes: titulky,<br/>ťuknutí, zvuky")
    K --> L("Vyrenderujte<br/>grill-me-short.mp4")
    L --> M("Projděte QA checklist")
```

1. Zkontrolujte, že každý nástroj má verzi, kterou prompt vyžaduje.
2. Ukázkové složky vytvořte skriptem, nikdy z vlastních souborů.
3. Otevřete ukázkové složky v Antigravity a zapněte Remote Control.
4. Otevřete Chrome v emulovaném zobrazení iPhonu 14 a přihlaste se ke Googlu.
5. Zvolte cestu: nahrajte skutečnou aplikaci, nebo postavte napodobený chat telefonu, když přihlášení selže, session Remote Control není dostupná nebo se neukáže karta, na kterou jde ťuknout.
6. Nahrajte každou ukázku ťuknutími, pokaždé s čerstvými ukázkovými soubory.
7. Přepište scény s ukázkami, aby hlas říkal jen to, co nahrávky ukazují.
8. Převeďte scénář na řeč a časování titulků po slovech.
9. Zkraťte každou nahrávku na délku její mluvené scény.
10. Složte dohromady nahrávky, titulky, ťuknutí a zvuky.
11. Vyrenderujte soubor s videem.
12. Než video prohlásíte za hotové, projděte checklist.
