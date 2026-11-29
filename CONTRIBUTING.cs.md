# Jak přispět do arinhub

Děkujeme, že si najdete čas přispět. Každé jasné hlášení chyby, oprava dokumentace i nová stránka projekt zlepšují.

Repozitář: [arinhubcom/arinhub](https://github.com/arinhubcom/arinhub).

Cílová větev: `main`.

Anglická verze: [`CONTRIBUTING.md`](CONTRIBUTING.md).

## Potřebujete AI agenta

Bez AI agenta pro programování, například Claude Code, změnu do `main` nedostanete.

Agent spouští kontroly, otevírá pull request a zpracovává review od Copilota. Řídí se pravidly v [`AGENTS.md`](AGENTS.md). Vy rozhodujete a slučujete.

## Jak se změna dostane do `main`

Každá změna jde stejnou cestou. Ruleset `main` jinou cestu zablokuje; popisuje ho [`GITHUB.md`](GITHUB.md).

```mermaid
flowchart TD
    A("Popíšete změnu<br/>agentovi") --> B("Agent vytvoří větev<br/>z origin/main")
    B --> C("Agent provede změnu<br/>a spustí kontroly")
    C --> D{"Projdou kontroly?"}
    D -- ne --> C
    D -- ano --> E{"Jsou všechny otevřené<br/>otázky vyřešené?"}
    E -- ne --> F("Advisor agent je vyřeší,<br/>zbytek rozhodnete vy")
    F --> C
    E -- ano --> P("Agent spustí simplify<br/>a kontrolu pravidel")
    P --> Q("Agent spustí code review,<br/>podle potřeby i security<br/>review, a opraví nálezy")
    Q --> R("Agent jednou zkontroluje<br/>své opravy")
    R --> S{"Najde druhá kontrola<br/>něco?"}
    S -- ano --> T("Advisor agent rozhodne,<br/>agent to provede")
    T --> G("Agent otevře pull request<br/>připravený k review")
    S -- ne --> G
    G --> H("Ruleset požádá Copilota<br/>o jedno review")
    H --> I{"Nechá Copilot<br/>komentáře?"}
    I -- ano --> J("Agent komentář opraví<br/>nebo zdůvodní odmítnutí,<br/>odpoví a opravená<br/>vlákna uzavře")
    J --> K{"Změnil push víc,<br/>než Copilot navrhl?"}
    K -- ano --> L("Agent požádá Copilota<br/>o nové review")
    L --> I
    K -- ne --> M("Uzavřete vlákna,<br/>která agent odmítl")
    I -- ne --> M
    M --> N("Sloučíte<br/>do main")
```

1. Popíšete změnu agentovi.
2. Agent vytvoří větev z aktuálního `origin/main`.
3. Agent provede změnu a spouští kontroly, dokud neprojdou.
4. Otevřené otázky nejdřív vyřeší advisor agent; vy rozhodnete jen to, co nechá otevřené, než se pull request otevře.
5. Agent spustí `simplify` a zkontroluje diff proti pravidlům.
6. Agent spustí code review, podle potřeby i security review, a opraví každý nález.
7. Agent jednou zkontroluje své opravy. Každý nález z této kontroly rozhodne advisor agent.
8. Agent otevře pull request připravený k review.
9. Ruleset `main` požádá Copilota o jedno review.
10. Agent odpoví na každý komentář od Copilota: opraví ho, nebo zdůvodní, proč ho odmítá. Opravená vlákna uzavře.
11. Agent požádá o nové review po každém pushi, který jde nad rámec návrhů od Copilota.
12. Uzavřete vlákna, která agent odmítl.
13. Sloučíte pull request do `main`.

## Nastavení prostředí

1. Naklonujte repozitář.
2. Nainstalujte [mise](https://mise.jdx.dev/), které spouští připnutou verzi Vale.
3. Jednou stáhněte styly Vale: `mise x vale@3.29.0 -- vale sync`.
4. Spusťte AI agenta ve složce repozitáře, aby si přečetl `AGENTS.md`.

## Kontrola změn

Agent spustí tyto kontroly, než otevře pull request:

- Stránky v `content/` splňují [`content/AGENTS.md`](content/AGENTS.md).
- Vale projde na Markdown souborech v kořeni, v `.github/` a v `content/`.
- Každý nový fakt odkazuje na svůj oficiální zdroj.
- `simplify`, code review a jedna kontrola oprav proběhnou podle [`AGENTS.md`](AGENTS.md).

## Hlášení problémů

Nejdřív prohledejte existující issues. U chybné nebo nejasné stránky uveďte, o kterou jde, a ocitujte chybnou část. Větší změnu proberte v issue dřív, než začnete.

## Pull requesty

Každý pull request ať obsahuje jen jednu změnu. Vyplňte [šablonu pull requestu](.github/pull_request_template.md): co se změnilo, proč a jak se to ověřilo. Všechny otevřené otázky vyřešte před otevřením pull requestu, protože automatické review od Copilota proběhne jen jednou.

## Nejen kód

Kód je jen jeden ze způsobů, jak pomoci. Můžete opravit překlep, navrhnout jasnější formulaci, ověřit fakt v jeho zdroji nebo přeložit stránku.
