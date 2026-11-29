---
title: "Grill me: ať vás AI vyzpovídá dřív, než začne pracovat"
description: "Skill grill-me promění neurčitý nápad v jasná rozhodnutí. Průvodce vysvětluje, co skill dělá, jak ho spustit v Claude Code, Antigravity a dalších AI nástrojích, a ukazuje tři příklady z běžného života."
tags: ["skills", "antigravity", "matt", "interview"]
lastUpdated: 2026-11-29
sidebar:
  label: "🔥 Skill: Grill me"
  order: 1
---

Požádáte AI o pomoc. Odpoví rychle, sebejistě a špatně, protože se nezeptala, co myslíte. Skill `grill-me`, tedy uložené pokyny pro vaši AI, to obrací. Než AI cokoli udělá, vyzpovídá vás, dokud není váš nápad jasný. Tento průvodce je pro vás, pokud o skillu slyšíte poprvé.

> **Dostali jste už někdy perfektní odpověď na špatnou otázku?**
> Grill me tomu zabrání dřív, než k tomu dojde.

## Rychlá ochutnávka

Za příkaz napíšete svůj nápad:

```text
/grill-me Chci o víkendech prodávat domácí dorty a trochu si přivydělat.
```

AI odpoví otázkami, jako je tato, a ke každé přidá svůj návrh:

```text
❓ Q1 – Zákazníci: Budete péct hlavně narozeninové dorty
na objednávku pro rodiny z okolí?
➡️ Ano: jedna objednávka, jeden dort, nic nepřijde nazmar.
```

Odpovíte `1 ano`, nebo nesouhlasíte. Po pár kolech máte plán, který jste si zvolili sami. Celé sezení ukazuje příklad 1 níže.

## V kostce

| | Otázka | Krátká odpověď |
|---|---|---|
| 🤔 | Co to je? | Skill, díky kterému se AI před prací ptá *vás*. |
| 🎯 | Co z toho mám? | Jasná rozhodnutí, méně slepých uliček a plán, který obhájíte. |
| ⌨️ | Jak ho spustím? | Napíšete `/grill-me` a za něj svůj nápad. |
| 🧑‍🍳 | Je jen pro programátory? | Ne. Hodí se i na podnikání, psaní, cesty a životní rozhodnutí. |
| 🔁 | Jak se ptá? | V kolech: všechny otázky, které může položit teď, každou s návrhem. |
| 🛑 | Kdy skončí? | Když nic nezbývá otevřené a vy potvrdíte, že vám AI rozumí. |

## Co znamená „grill“

Anglické „grill“ znamená zasypat někoho těžkými otázkami, jako to dělá novinář. Tady se to obrací ve váš prospěch. Každá otázka najde rozhodnutí, které ještě nemáte, takže ho AI nemusí hádat.

AI obvykle pracuje takhle:

```mermaid
flowchart LR
    A("Vy: neurčitý<br/>požadavek") --> B("AI hádá,<br/>co myslíte")
    B --> C("Rychlá odpověď,<br/>často vedle")
    C --> D("Vysvětlujete<br/>znovu a znovu")
    D --> B
```

S `grill-me` se pořadí obrátí: AI se nejdřív ptá a vy rozhodujete. Jednotlivé kroky ukazuje oddíl [Jak sezení probíhá](#jak-sezení-probíhá).

## Odkud skill pochází

Skill vytvořil **Matt Pocock**. Spolu s dalšími skilly ho zveřejňuje ve svém otevřeném repozitáři [`mattpocock/skills`](https://github.com/mattpocock/skills), tedy sdílené složce souborů na GitHubu. Vysvětluje ho na webu [AI Hero](https://www.aihero.dev/skills-grill-me).

Google zabudoval vlastní verzi do Antigravity, své AI aplikace pro vývoj softwaru. Tento průvodce sleduje originál; čím se liší Antigravity, popisuje oddíl [Pokud používáte Antigravity](#pokud-používáte-antigravity).

## Jak sezení probíhá

```mermaid
flowchart TD
    S("Napíšete /grill-me<br/>a svůj nápad") --> E("AI dohledá fakta,<br/>která najde sama")
    E --> Q("AI položí<br/>kolo otázek")
    Q --> A("Odpovíte, nesouhlasíte,<br/>nebo řeknete: nevím")
    A --> O{"Zbývají<br/>otevřené otázky?"}
    O -- "ano" --> Q
    O -- "ne" --> C("Potvrdíte, že vám<br/>AI rozumí")
    C --> R("Odcházíte<br/>s jasným nápadem")
```

1. **Spustíte ho vy.** AI sama `grill-me` nikdy nespustí.
2. **AI dohledá fakta.** Fakta jsou práce AI; rozhodnutí jsou vaše.
3. **AI položí kolo otázek.** Všechny, které může položit teď, očíslované a každou s návrhem.
4. **Odpovíte.** Souhlasíte, nesouhlasíte, nebo řeknete „nevím“.
5. **AI si to s vámi ověří.** Když nic nezbývá, potvrdíte, že vám rozumí. Nic se neukládá.

Proč tohle pořadí funguje: AI se ptá jen na to, na co se může zeptat *teď*. Nezeptá se na ceduli nad obchodem dřív, než se rozhodnete obchod otevřít.

## Jak ho spustit

| Kde | Co udělat |
|---|---|
| 🤖 Claude Code | Jednou nainstalujte: `claude plugin install mattpocock-skills@claude-plugins-official`. Pak napište `/mattpocock-skills:grill-me`. |
| 🧰 Další AI nástroje | Spusťte `npx skills@latest add mattpocock/skills`, vyberte `grill-me` a `grilling`, pak napište `/grill-me`. |
| 🚀 Antigravity | Nic neinstalujete; viz [Pokud používáte Antigravity](#pokud-používáte-antigravity). |

Claude Code je AI asistent od společnosti Anthropic. Před skilly pluginu dává název pluginu, proto je tam příkaz delší. Plugin je doplněk, který instaluje skilly. `npx` je příkaz, který stáhne a spustí malý pomocný program.

Chcete v Claude Code jen jednu otázku naráz? Dokumentace originálu radí přidat tento řádek do globálního souboru `CLAUDE.md`. Je to soubor trvalých pokynů, které Claude Code čte v každém projektu:

```text
When grilling, ask one question at a time.
```

`grill-me` předává práci druhému skillu, `grilling`, proto nainstalujte oba. Po instalaci se `grilling` umí spustit i sám. Stane se to, když AI požádáte o prověření svých úvah nebo použijete slovo `grill`.

## Kdy ho použít a kdy ne

| Situace | Použít grill-me? |
|---|---|
| 💡 Máte nápad, ale ještě jste ho nepromysleli | ✅ Ano, právě k tomu slouží |
| ⚖️ Musíte vybrat z několika možností | ✅ Ano |
| 🧱 Velká nebo riskantní změna, kterou nejde snadno vrátit | ✅ Ano |
| 🕳️ Chcete, aby někdo našel díry ve vašem plánu | ✅ Ano |
| 📋 Přesně a do detailu víte, co chcete | ❌ Ne, prostě o to požádejte |
| 🎨 „Jak to má vypadat?“ nebo „Jak to má působit?“ | ❌ Ne, nejdřív udělejte rychlý náčrt a pak se vraťte |
| 🏔️ Obří projekt se stovkami rozhodnutí | ⚠️ Rozdělte ho na menší části a každou proberte zvlášť |

## Tipy pro dobré sezení

| Tip | Proč |
|---|---|
| 🗣️ Nesouhlaste | Když na všechno řeknete „souhlasím“, rozhodla AI, ne vy. |
| 🤷 Řekněte „nevím“ | Je to skutečná odpověď a lepší než odhad vydávaný za fakt. |
| 🆕 Začněte v nové konverzaci | Staré zprávy mohou otázky stočit špatným směrem. |
| 🗺️ Vypněte plánovací režim | V plánovacím režimu AI pospíchá s psaním plánu, místo aby se ptala. |
| 🧠 Použijte nejlepší model, jaký máte | Model, „mozek“ AI, rozhoduje o tom, jak dobré budou otázky. |
| 🔢 Počítejte kola, ne otázky | Čtyřicet otázek ve čtyřech kolech je běžné sezení. |

Že to funguje, poznáte tak, že aspoň jednou nesouhlasíte a skončíte jinde, než jste čekali. Na konci dokážete každé rozhodnutí vysvětlit někomu, kdo u toho nebyl.

## Tři příklady z běžného života

Konverzace jsou zkrácené. Každá otázka je položená tak, aby „ano“ znamenalo souhlas s návrhem za šipkou ➡️. Můžete tedy odpovídat čísly, třeba `1 ano, 2 ne, protože…`.

### Příklad 1: víkendové pečení dortů 🎂

**Vstup:**

```text
/grill-me Chci o víkendech prodávat domácí dorty a trochu si přivydělat.
```

**První kolo od AI:**

```text
❓ Q1 – Zákazníci: Budete péct hlavně narozeninové dorty
na objednávku pro rodiny z okolí?
➡️ Ano: jedna objednávka, jeden dort, nic nepřijde nazmar.

❓ Q2 – Kapacita: Budete péct nejvýš 4 dorty za víkend?
➡️ Ano, ať vás pečení baví a víkend zůstane váš.

❓ Q3 – Pravidla: Řeknete mi svou zemi a město? Pak dohledám
pravidla pro prodej potravin vyrobených doma.
➡️ Ano; pravidla se liší místo od místa a ověřit je
je moje práce, ne vaše.
```

**Vaše odpověď:** „1 ano. 2 ano. 3 ano, tady je moje město.“

**Další kolo od AI:** sdělí pravidla pro vaše město a zeptá se, jestli je splníte před první placenou objednávkou. Protože je Q1 vyřešená, ptá se teď i na vyzvednutí nebo doručení, na to, jak brzy je třeba objednat, na alergeny a na první zákazníky.

**Vaše odpověď:** objednávky 7 dní předem, vyzvednutí nebo doručení jen ve vaší ulici a alergeny uvedené na objednávce, bez ořechů jen na přání. První zákazníci: příspěvek ve skupině sousedů a 3 zkušební dorty pro přátele.

**Výstup:**

```text
Váš plán v kostce:
- Narozeninové dorty na zakázku pro rodiny z okolí.
- Nejvýš 4 dorty za víkend, objednané aspoň 7 dní předem.
- Vyzvednutí, nebo doručení jen ve vaší ulici.
- Každá objednávka uvádí alergeny; bez ořechů jen na přání.
- Před první placenou objednávkou: splnit dohledaná místní
  pravidla pro prodej potravin vyrobených doma.
- První zákazníci: příspěvek ve skupině sousedů a 3 zkušební
  dorty pro přátele.

Sedí to? Potvrďte, nebo napište, co změnit.
```

**Jak to pomohlo:** místní pravidla znáte ještě před prvním prodaným dortem a týdenní limit vám chrání víkendy.

### Příklad 2: plánování rodinné dovolené 🧳

**Vstup:**

```text
/grill-me Naplánuj týdenní letní dovolenou pro naši čtyřčlennou rodinu.
```

**První kolo od AI:**

```text
❓ Q1 – Doba cesty: Má cesta trvat nejvýš asi 4 hodiny
ode dveří ke dveřím?
➡️ Ano; s dětmi jsou kratší cesty snazší.

❓ Q2 – Rozpočet: Dohodnete se na celkovém rozpočtu ještě
před rezervací?
➡️ Ano, a 10 % si nechte stranou na překvapení.

❓ Q3 – Odpoledne: Vybere si každý člen rodiny před odjezdem
jednu „povinnou“ aktivitu?
➡️ Ano; skončí tím každodenní dohadování o programu.
```

**Vaše odpověď:** „1 ano, mladšímu dítěti (6) je v autě špatně, staršímu je 10. 2 ano. 3 ano, loni jsme se každé odpoledne hádali.“

**Další kolo od AI:** kvůli nevolnosti v autě se ptá, jestli pojedete vlakem. Protože je dětem 6 a 10 let, ptá se na pláž s mělkou vodou a na apartmán s kuchyní.

**Vaše odpověď:** na všechny tři ano.

**Výstup:**

```text
Plán dovolené:
- Pláž do 4 hodin cesty vlakem (žádné dlouhé jízdy autem).
- Apartmán s kuchyní blízko pláže s mělkou vodou.
- Celkový rozpočet dohodnutý před rezervací, 10 % stranou
  na překvapení.
- Každý člen rodiny si před odjezdem vybere jednu „povinnou“
  aktivitu, takže každé odpoledne má program.
- Další krok: porovnat tři místa, která těmto bodům odpovídají.

Sedí to? Potvrďte, nebo napište, co změnit.
```

**Jak to pomohlo:** jedna otázka udělala z loňských odpoledních hádek jednoduché pravidlo, ještě než se začalo balit.

### Příklad 3: změna kariéry 💼

**Vstup:**

```text
/grill-me Pracuji jako vedoucí obchodu a přemýšlím o práci zdravotní sestry.
```

**První kolo od AI:**

```text
❓ Q1 – Zkušenost zblízka: Strávíte pár dní v nemocnici nebo
v domově pro seniory, než se rozhodnete?
➡️ Ano; vidět práci na vlastní oči je lepší než si ji představovat.

❓ Q2 – Peníze: Počítáte během studia nejvýš s jedním rokem
nižšího příjmu?
➡️ Ano; hranice stanovená teď drží plán v bezpečí.

❓ Q3 – Směny: Práce sestry často zahrnuje noční a víkendové
směny. Dá se to skloubit s vaším soukromým životem?
➡️ Ano, pokud se doma někdo postará o večery; jinak se podíváme
na denní pozice.
```

**Vaše odpověď:** „1 ano, zblízka tu práci neznám. 2 ano, rok je moje hranice. 3 ano, o večery se postará partner.“

**Další kolo od AI:** s hranicí jednoho roku se ptá, jestli půjde studium při zaměstnání. Ptá se také, jestli by vaše zkušenost s vedením lidí mohla později vést k vedoucí pozici na oddělení nebo na klinice.

**Výstup:**

```text
Dosavadní rozhodnutí:
- S výpovědí ještě počkejte: sesterské povolání zatím neznáte zblízka.
- Krok 1: dva dny dobrovolnické práce nebo praxe po boku sestry
  v domově pro seniory.
- Krok 2: vypsat si kurzy ošetřovatelství při zaměstnání ve vašem
  okolí, s délkou a cenou.
- Krok 3: promluvit si se dvěma sestrami o směnách a stresu.
- Za 3 měsíce se rozhodnout znovu, podle skutečných faktů
  místo odhadů.

Sedí to? Potvrďte, nebo napište, co změnit.
```

**Jak to pomohlo:** místo velkého skoku naslepo máte tři malé, bezpečné kroky, které ukážou, jestli vám ošetřovatelství opravdu sedí.

## Pokud používáte Antigravity

Antigravity je AI aplikace od Googlu pro vývoj softwaru. Je dostupná také jako nástroj příkazové řádky, který ovládáte psaním v okně terminálu, a jako rozšíření pro editory kódu. Příkaz `/grill-me` je zabudovaný přímo v Antigravity, takže nic neinstalujete.

| Co | V Antigravity |
|---|---|
| ❓ Otázky | Po jedné, na kartě s několika možnostmi odpovědi. |
| ⭐ Návrh | Nejlepší možnost je první a má označení **(Recommended)**. |
| 🔍 Dohledávání | Nejdřív přečte váš projekt a ptá se jen na to, co v souborech není. |
| 🛑 Konec | Žádné potvrzení; rovnou pokračuje vaším úkolem. |
| 🗺️ Plánování | Napište `/plan /grill-me` a úkol: nejdřív rozhovor, pak plán ke schválení. |
| 🔐 Oprávnění | Platí vaše obvyklá oprávnění, takže se může zeptat, než něco spustí. |

V aplikaci vyberte odpověď nebo napište vlastní a pak zvolte **Submit** (odeslat) nebo **Skip** (přeskočit). Kartu zavřete křížkem (X), když chcete skončit. V nástroji příkazové řádky vybírejte šipkami a klávesou Enter, nebo napište číslo. Vlastní odpověď napíšete přes **Write-in…**, klávesou Esc otázku přeskočíte. Bez zadaného úkolu se `/grill-me` rozhlédne po projektu a zeptá se, na čem chcete pracovat.

## Slova, která potkáte

| Slovo | Význam |
|---|---|
| 🚀 Antigravity | AI aplikace od Googlu pro vývoj softwaru, i jako nástroj příkazové řádky a rozšíření editorů. |
| 🤖 Claude Code | AI asistent od Anthropicu pro terminál nebo editor; umí pracovat s vašimi soubory. |
| 📄 `CLAUDE.md` | Pokyny, které Claude Code čte při startu; globální `~/.claude/CLAUDE.md` platí všude. |
| ⌨️ Lomítkový příkaz | Slovo začínající `/`, třeba `/grill-me`, které spustí skill nebo příkaz. |
| 🧠 Model | „Mozek“ AI nástroje; některé modely jsou silnější než jiné. |
| 💻 Nástroj příkazové řádky | Program, který ovládáte psaním příkazů v terminálu místo klikání. |
| 📦 `npx` | Příkaz, který stáhne a spustí malý pomocný program. |
| 🗺️ Plánovací režim | Nastavení, ve kterém AI nejdřív napíše plán, místo aby rovnou jednala. |
| 🔌 Plugin | Doplněk, který do AI nástroje nainstaluje jeden nebo více skillů. |
| 📁 Repozitář | Složka souborů se sledovanou historií, obvykle sdílená na GitHubu. |
| 🧩 Skill | Uložené pokyny, které AI asistenta naučí jednu práci, třeba vás vyzpovídat. |

## Zdroje

- Dokumentace Google Antigravity: [příkaz `/grill-me`](https://antigravity.google/docs/commands/grill-me/), ověřeno 2026-11-28
- AI Hero: [skill `grill-me`](https://www.aihero.dev/skills-grill-me), ověřeno 2026-11-28
- Matt Pocock: [`mattpocock/skills` na GitHubu](https://github.com/mattpocock/skills), včetně [`grill-me/SKILL.md`](https://github.com/mattpocock/skills/blob/fcf0071560d32913c9d4f820e0d7ca467c881619/skills/productivity/grill-me/SKILL.md) v commitu `fcf0071` a [`grilling/SKILL.md`](https://github.com/mattpocock/skills/blob/7739eaed7f8f3915437a8def198a6d0d7206dbc7/skills/productivity/grilling/SKILL.md) v commitu `7739eae`, kterému předává práci; ověřeno 2026-11-28
- Dokumentace Claude Code: [přehled](https://code.claude.com/docs/en/overview), [paměť `CLAUDE.md`](https://code.claude.com/docs/en/memory), [skilly](https://code.claude.com/docs/en/skills) a [pluginy](https://code.claude.com/docs/en/plugins), ověřeno 2026-11-28
- Dokumentace npm: [`npx`](https://docs.npmjs.com/cli/commands/npx), ověřeno 2026-11-28
