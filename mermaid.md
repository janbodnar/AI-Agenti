# Mermaid: diagramy pre začiatočníkov

*Verzia 1.0 · stav k decembru 2026. Zjednodušená kapitola pre kurz  
AI agenti. Nepotrebujete programovať ani nič inštalovať.*  

## 1. Čo je Mermaid

Mermaid je spôsob, ako nakresliť diagram **napísaním textu**. Napíšete  
napríklad, že po žiadosti nasleduje schválenie, a Mermaid z toho  
nakreslí obrázok so šípkami.  

Pre prácu s AI je to ideálne. AI a agenti pracujú s textom, takže  
diagram v Mermaid vedia napísať, prečítať aj upraviť.  

> **Jednoducho povedané:** slovný opis je rozprávanie o ceste, diagram  
> je mapa. Z mapy hneď vidíte, kde sa cesta rozdvojuje a kde končí.  

Diagram vám pri práci s agentom pomôže tromi spôsobmi:  

- **Agent nakreslí diagram** z vášho opisu. Hneď vidíte, či proces  
  pochopil správne.  
- **Diagram je zadanie.** Agent postupuje podľa neho krok za krokom.  
- **Diagram je návod** v súbore `CLAUDE.md` alebo `AGENTS.md`, kde ho  
  agent nájde pri každej práci.  

### Typy diagramov

Prvý riadok diagramu určuje jeho typ. Každý typ odpovedá na inú  
otázku:  

| Prvý riadok | Typ | Na čo sa hodí | Kde v kapitole |  
|---|---|---|---|  
| `flowchart` | vývojový diagram | kroky a rozhodnutia | časť 3 a 6 |  
| `sequenceDiagram` | postupnosť | kto komu čo hovorí | 5.1 |  
| `stateDiagram-v2` | stavy | v akom stave je vec | 5.2 |  
| `mindmap` | myšlienková mapa | z čoho sa téma skladá | 5.3 |  
| `gantt` | plán v čase | čo kedy a ako dlho | 5.4 |  
| `pie` | koláčový graf | podiely z celku | 5.5 |  
| `timeline` | časová os | udalosti za sebou | 5.5 |  
| `journey` | cesta zákazníka | spokojnosť v krokoch | 5.5 |  
| `quadrantChart` | štyri kvadranty | triedenie podľa dvoch hľadísk | 5.5 |  
| `classDiagram` | diagram tried | štruktúra programu | v kurze netreba |  
| `erDiagram` | diagram databázy | tabuľky a ich vzťahy | v kurze netreba |  

Najčastejšie budete používať `flowchart`. Preto mu patrí celá časť 3.  

## 2. Kde diagram uvidíte

| Kde | Čo treba | Poznámka |  
|---|---|---|  
| mermaid.live | prehliadač | najrýchlejšie, aj stiahnutie obrázka |  
| VS Code | nič | náhľad Markdownu: Ctrl+Shift+V |  
| Obsidian, Notion | nič | blok kódu s jazykom `mermaid` |  
| GitHub | nič | v súboroch `.md` |  

Na kurze používame **mermaid.live**. Vľavo píšete text, vpravo sa  
hneď kreslí obrázok. Hotový diagram stiahnete ako PNG alebo SVG  
a vložíte do prezentácie či e-mailu.  

V súbore Markdown je diagram blok, ktorý začína slovom `mermaid`:  

````markdown
```mermaid
flowchart LR
    A["Žiadosť"] --> B["Schválenie"]
```
````

> **Tip:** Keď vám AI v chate pošle diagram ako text, skopírujte ho  
> do mermaid.live. Tam ho uvidíte ako obrázok.  

V tejto kapitole nájdete pri každom diagrame dve veci:  

- **Zápis (toto píšete):** celý text diagramu. Ten skopírujete do  
  mermaid.live alebo pošlete agentovi.  
- **Výsledok (takto sa nakreslí):** ten istý text v bloku `mermaid`.  
  Vo VS Code, na GitHube či v Obsidiane sa zobrazí ako obrázok.  

## 3. Vývojový diagram (flowchart)

### 3.1 Ťahák syntaxe

Tabuľky nemusíte vedieť naspamäť. Slúžia na rýchle nahliadnutie,  
keď píšete alebo čítate diagram.  

**Smer kreslenia** (píše sa na prvý riadok, napr. `flowchart LR`):  

| Zápis | Význam | Kedy použiť |  
|---|---|---|  
| `LR` | zľava doprava (Left → Right) | krátky postup, široká strana |  
| `RL` | sprava doľava (Right → Left) | výnimočne |  
| `TD` alebo `TB` | zhora nadol (Top → Down) | dlhší postup, rozhodnutia |  
| `BT` | zdola nahor (Bottom → Top) | výnimočne |  

**Tvary krokov** (`A` je skratka, text je v úvodzovkách):  

| Zápis | Tvar | Typické použitie |  
|---|---|---|  
| `A["Text"]` | obdĺžnik | bežný krok |  
| `A("Text")` | zaoblený obdĺžnik | začiatok alebo koniec |  
| `A(["Text"])` | štadión (ovál) | začiatok alebo koniec |  
| `A{"Text?"}` | kosoštvorec | rozhodnutie, otázka |  
| `A[("Text")]` | valec | databáza, tabuľka, úložisko |  
| `A(("Text"))` | kruh | dôležitý bod |  
| `A{{"Text"}}` | šesťuholník | príprava, nastavenie |  
| `A[/"Text"/]` | rovnobežník | vstup alebo výstup údajov |  

**Šípky a čiary:**  

| Zápis | Význam |  
|---|---|  
| `A --> B` | šípka |  
| `A --- B` | čiara bez šípky |  
| `A -.-> B` | prerušovaná šípka (voliteľný krok) |  
| `A ==> B` | hrubá šípka (hlavná cesta) |  
| `A -->\|"áno"\| B` | šípka s popisom |  
| `A -- "nie" --> B` | šípka s popisom, iný zápis |  
| `A & B --> C` | dve šípky naraz (z A aj z B do C) |  

**Ostatné:**  

| Zápis | Význam |  
|---|---|  
| `subgraph x["Názov"]` … `end` | rámček okolo skupiny krokov |  
| `%% poznámka` | komentár, nekreslí sa |  

Všetky tvary v jednom diagrame:  

Zápis (toto píšete):  

```text
flowchart LR
    A["Obdĺžnik"] --> B("Zaoblený")
    B --> C(["Štadión"])
    C --> D[("Databáza")]
    D --> E(("Kruh"))
    E --> F{"Rozhodnutie"}
    F --> G{{"Šesťuholník"}}
    G --> H[/"Vstup"/]
```

Výsledok (takto sa nakreslí):  

```mermaid
flowchart LR
    A["Obdĺžnik"] --> B("Zaoblený")
    B --> C(["Štadión"])
    C --> D[("Databáza")]
    D --> E(("Kruh"))
    E --> F{"Rozhodnutie"}
    F --> G{{"Šesťuholník"}}
    G --> H[/"Vstup"/]
```

Všetky druhy šípok v jednom diagrame:  

Zápis (toto píšete):  

```text
flowchart LR
    %% toto je komentár, nekreslí sa
    A["A"] --> B["B"]
    B --- C["C"]
    C -.-> D["D"]
    D ==> E["E"]
    E -->|"áno"| F["F"]
    F -- "nie" --> G["G"]
    A & B --> H["H"]
```

Výsledok (takto sa nakreslí):  

```mermaid
flowchart LR
    %% toto je komentár, nekreslí sa
    A["A"] --> B["B"]
    B --- C["C"]
    C -.-> D["D"]
    D ==> E["E"]
    E -->|"áno"| F["F"]
    F -- "nie" --> G["G"]
    A & B --> H["H"]
```

### 3.2 Postupne pridávame: jeden diagram v piatich krokoch

Nakreslíme, ako sa vo firme schvaľuje dovolenka. V každom kroku  
pridáme jednu novú vec. Každý krok si prepíšte do mermaid.live  
a pozrite sa, ako sa obrázok zmenil.  

#### Krok 1: dva kroky a šípka

Zápis (toto píšete):  

```text
flowchart LR
    A["Žiadosť o dovolenku"] --> B["Schválenie"]
```

Výsledok (takto sa nakreslí):  

```mermaid
flowchart LR
    A["Žiadosť o dovolenku"] --> B["Schválenie"]
```

- Prvý riadok `flowchart LR` hovorí: kresli tok zľava doprava  
  (**L**eft → **R**ight).  
- `A["Žiadosť o dovolenku"]` je jeden obdĺžnik. `A` je jeho skratka,  
  text v úvodzovkách vidí čitateľ.  
- `-->` je šípka.  

#### Krok 2: celý postup

Zápis (toto píšete):  

```text
flowchart LR
    A["Žiadosť o dovolenku"] --> B["Kontrola voľných dní"]
    B --> C["Rozhodnutie vedúceho"]
    C --> D["Zápis do kalendára"]
```

Výsledok (takto sa nakreslí):  

```mermaid
flowchart LR
    A["Žiadosť o dovolenku"] --> B["Kontrola voľných dní"]
    B --> C["Rozhodnutie vedúceho"]
    C --> D["Zápis do kalendára"]
```

Nové: každý riadok pridá jednu šípku. Skratky (`A`, `B`, `C`, `D`)  
spájajú obdĺžniky, text stačí napísať raz.  

#### Krok 3: rozhodnutie

Zápis (toto píšete):  

```text
flowchart LR
    A["Žiadosť o dovolenku"] --> B["Kontrola voľných dní"]
    B --> C{"Vedúci schváli?"}
    C -->|"áno"| D["Zápis do kalendára"]
    C -->|"nie"| E["Správa zamestnancovi"]
```

Výsledok (takto sa nakreslí):  

```mermaid
flowchart LR
    A["Žiadosť o dovolenku"] --> B["Kontrola voľných dní"]
    B --> C{"Vedúci schváli?"}
    C -->|"áno"| D["Zápis do kalendára"]
    C -->|"nie"| E["Správa zamestnancovi"]
```

Nové:  

- `{"Vedúci schváli?"}` v zložených zátvorkách je **kosoštvorec**,  
  teda rozhodnutie.  
- `-->|"áno"|` je šípka s popisom. Z rozhodnutia vedú dve cesty.  

#### Krok 4: viac rozhodnutí a slučka

Zápis (toto píšete):  

```text
flowchart TD
    A["Žiadosť o dovolenku"] --> B{"Dosť voľných dní?"}
    B -->|"nie"| X["Správa: málo dní"]
    B -->|"áno"| C{"Vedúci schváli?"}
    C -->|"áno"| D["Zápis do kalendára"]
    C -->|"nie"| E["Zamestnanec zmení termín"]
    E -->|"najviac 2-krát"| C
    E -->|"3. pokus"| F["Osobný rozhovor"]
```

Výsledok (takto sa nakreslí):  

```mermaid
flowchart TD
    A["Žiadosť o dovolenku"] --> B{"Dosť voľných dní?"}
    B -->|"nie"| X["Správa: málo dní"]
    B -->|"áno"| C{"Vedúci schváli?"}
    C -->|"áno"| D["Zápis do kalendára"]
    C -->|"nie"| E["Zamestnanec zmení termín"]
    E -->|"najviac 2-krát"| C
    E -->|"3. pokus"| F["Osobný rozhovor"]
```

Nové:  

- `flowchart TD` kreslí zhora nadol (**T**op → **D**own). Dlhší  
  postup sa tak lepšie zmestí na stránku.  
- Šípka `E --> C` vedie späť. To je **slučka**: zamestnanec zmení  
  termín a vedúci rozhoduje znova.  
- Slučka má **koniec**: po treťom pokuse nasleduje osobný rozhovor.  
  Slučka bez konca je pre agenta návod na nekonečné opakovanie.  

#### Krok 5: kto čo robí

Zápis (toto píšete):  

```text
flowchart LR
    subgraph zam["Zamestnanec"]
        A["Žiadosť o dovolenku"]
    end
    subgraph agent["Agent"]
        B{"Dosť voľných dní?"}
        X["Správa: málo dní"]
        D["Zápis do kalendára"]
        N["Správa: zamietnuté"]
    end
    subgraph ved["Vedúci"]
        C{"Schváli?"}
    end
    A --> B
    B -->|"nie"| X
    B -->|"áno"| C
    C -->|"áno"| D
    C -->|"nie"| N
```

Výsledok (takto sa nakreslí):  

```mermaid
flowchart LR
    subgraph zam["Zamestnanec"]
        A["Žiadosť o dovolenku"]
    end
    subgraph agent["Agent"]
        B{"Dosť voľných dní?"}
        X["Správa: málo dní"]
        D["Zápis do kalendára"]
        N["Správa: zamietnuté"]
    end
    subgraph ved["Vedúci"]
        C{"Schváli?"}
    end
    A --> B
    B -->|"nie"| X
    B -->|"áno"| C
    C -->|"áno"| D
    C -->|"nie"| N
```

Nové: `subgraph` nakreslí **rámček** a `end` ho uzavrie. Rámčeky  
ukazujú, kto daný krok robí. Hneď vidno, čo urobí agent sám a kde  
rozhoduje človek (vedúci).  

Slučku sme pre prehľadnosť vynechali. Jeden diagram má odpovedať na  
jednu otázku, tu na otázku „kto čo robí“.  

#### Čo pridal každý krok

| Krok | Nové | Na čo to je |  
|---|---|---|  
| 1 | obdĺžnik a šípka `-->` | základ každého diagramu |  
| 2 | viac šípok | celý postup od začiatku po koniec |  
| 3 | rozhodnutie `{ }` a popis šípky | rozdvojenie cesty |  
| 4 | smer `TD` a slučka | opakovanie s jasným koncom |  
| 5 | rámčeky `subgraph` | kto ktorý krok robí |  

#### Vyskúšajte

- V kroku 2 zmeňte `LR` na `TD`. Ako sa obrázok otočil?  
- V kroku 3 pridajte krok „Správa kolegom v tíme“ za zápis do  
  kalendára.  
- V kroku 4 zmeňte počet pokusov na jeden.  

## 4. Keď sa diagram nenakreslí

Mermaid je prísny. Keď text nedodrží pravidlá, namiesto obrázka  
ukáže chybu. Skúste do mermaid.live vložiť tento diagram:  

```text
flowchart LR
    A[Návrh (verzia 2)] --> B["Kontrola"]
```

Mermaid ohlási chybu a ukáže, kde je:  

```text
Parse error on line 2:
...hart LR    A[Návrh (verzia 2)] --> B["K
----------------------^
```

Šípka `^` ukazuje na zátvorku v texte `(verzia 2)`. Mermaid si ju  
pomýlil so značkou pre iný tvar. Oprava: dajte text do úvodzoviek,  
`A["Návrh (verzia 2)"]`.  

Tri pravidlá, ktoré predídu väčšine chýb:  

1. **Text v obdĺžnikoch píšte do úvodzoviek:** `A["Text"]`.  
2. **Skratky píšte bez diakritiky a medzier:** `A`, `ziadost`, nie  
   `žiadosť`.  
3. **Každý `subgraph` uzavrite slovom `end`.**  

Keď chybu neviete opraviť, pošlite ju AI. Skopírujte celý diagram aj  
celé hlásenie. Takto vyzerá prompt pre náš chybný diagram:  

```xml
<uloha>
Diagram sa v mermaid.live nenakreslil. Oprav ho a pošli celý
opravený diagram.
</uloha>

<diagram>
flowchart LR
    A[Návrh (verzia 2)] --> B["Kontrola"]
</diagram>

<chyba>
Parse error on line 2:
...hart LR    A[Návrh (verzia 2)] --> B["K
----------------------^
</chyba>
```

## 5. Ďalšie typy diagramov

Prehľad všetkých typov je v tabuľke v časti 1. Tu si ukážeme tie,  
ktoré sa pri práci s agentmi hodia najviac.  

### 5.1 Postupnosť: rozhovor s agentom

Kto komu posiela správu a kto na koho čaká. Príklad: agent sčíta  
faktúry, a keď niektorej chýba suma, opýta sa.  

Zápis (toto píšete):  

```text
sequenceDiagram
    actor Ja as Používateľ
    participant Agent
    participant Subory as Súbory
    Ja->>Agent: Sčítaj faktúry za december
    Agent->>Subory: Prečítaj priečinok faktury
    Subory-->>Agent: 2 faktúry
    alt niektorej faktúre chýba suma
        Agent-->>Ja: Faktúra 002 nemá sumu, doplníte ju?
    else všetky sumy sú
        Agent->>Subory: Ulož prehľad do sucet.txt
        Agent-->>Ja: Hotovo, spolu 1 336,40 EUR
    end
```

Výsledok (takto sa nakreslí):  

```mermaid
sequenceDiagram
    actor Ja as Používateľ
    participant Agent
    participant Subory as Súbory
    Ja->>Agent: Sčítaj faktúry za december
    Agent->>Subory: Prečítaj priečinok faktury
    Subory-->>Agent: 2 faktúry
    alt niektorej faktúre chýba suma
        Agent-->>Ja: Faktúra 002 nemá sumu, doplníte ju?
    else všetky sumy sú
        Agent->>Subory: Ulož prehľad do sucet.txt
        Agent-->>Ja: Hotovo, spolu 1 336,40 EUR
    end
```

- `actor` je človek (panáčik), `participant` je program alebo agent.  
- `->>` je požiadavka, `-->>` odpoveď (prerušovaná čiara).  
- `alt` a `else` sú dve možnosti, `end` ich uzavrie.  

Hneď vidno, v ktorom kroku sa agent pýta človeka. Presne to chcete  
vedieť skôr, než agentovi niečo zveríte.  

#### Vyskúšajte

- Pridajte riadok `Note over Agent: kontroluje sumy` za riadok  
  s odpoveďou „2 faktúry“.  
- Premenujte `Súbory` na `Priečinok faktúr`.  

### 5.2 Stavy: objednávka v e-shope

V akom stave je objednávka a čo ju posunie ďalej.  

Zápis (toto píšete):  

```text
stateDiagram-v2
    state "Prijatá" as Prijata
    state "Zaplatená" as Zaplatena
    state "Odoslaná" as Odoslana
    state "Doručená" as Dorucena
    state "Zrušená" as Zrusena
    [*] --> Prijata
    Prijata --> Zaplatena: platba prišla
    Prijata --> Zrusena: zákazník zrušil
    Zaplatena --> Odoslana: balík odovzdaný kuriérovi
    Odoslana --> Dorucena: zákazník prevzal
    Dorucena --> [*]
    Zrusena --> [*]
```

Výsledok (takto sa nakreslí):  

```mermaid
stateDiagram-v2
    state "Prijatá" as Prijata
    state "Zaplatená" as Zaplatena
    state "Odoslaná" as Odoslana
    state "Doručená" as Dorucena
    state "Zrušená" as Zrusena
    [*] --> Prijata
    Prijata --> Zaplatena: platba prišla
    Prijata --> Zrusena: zákazník zrušil
    Zaplatena --> Odoslana: balík odovzdaný kuriérovi
    Odoslana --> Dorucena: zákazník prevzal
    Dorucena --> [*]
    Zrusena --> [*]
```

- `[*]` je začiatok alebo koniec.  
- `state "Prijatá" as Prijata` dá stavu pekný názov s diakritikou  
  a krátku skratku bez nej.  
- Za dvojbodkou je udalosť, ktorá stav zmení: „platba prišla“.  

#### Vyskúšajte

- Pridajte stav „Vrátená“, do ktorého sa dostane doručená objednávka.  
- Overte, že z každého stavu vedie aspoň jedna šípka ďalej.  

### 5.3 Myšlienková mapa: príprava akcie

Rozklad témy na časti. Mapa nemá šípky, vzťahy určuje **odsadenie**  
(počet medzier na začiatku riadka).  

Zápis (toto píšete):  

```text
mindmap
  root((Vianočná akcia))
    Ponuka
      Darčekové balenia
      Zľava 10 %
    Propagácia
      Facebook
      Newsletter
    Logistika
      Zásoby kávy
      Termín doručenia
```

Výsledok (takto sa nakreslí):  

```mermaid
mindmap
  root((Vianočná akcia))
    Ponuka
      Darčekové balenia
      Zľava 10 %
    Propagácia
      Facebook
      Newsletter
    Logistika
      Zásoby kávy
      Termín doručenia
```

- `root((…))` je stred mapy, dvojité zátvorky nakreslia kruh.  
- Každá ďalšia úroveň je odsadená o dve medzery viac.  
- Text tu píšete bez úvodzoviek.  

Mapa sa hodí na prvé premyslenie úlohy. Poradie krokov ani to, kto ich  
robí, z nej nevidno. Na to slúži vývojový diagram.  

#### Vyskúšajte

- Pridajte vetvu „Rozpočet“ s dvoma položkami.  
- Posuňte riadok „Facebook“ o dve medzery doľava. Kam sa presunul?  

### 5.4 Plán v čase: zavedenie agenta

Ganttov diagram ukazuje úlohy ako pruhy v kalendári.  

Zápis (toto píšete):  

```text
gantt
    title Zavedenie agenta v kancelárii
    dateFormat YYYY-MM-DD
    axisFormat %d.%m.
    section Príprava
    Výber úloh pre agenta :a1, 2027-01-11, 5d
    Nastavenie oprávnení :a2, after a1, 3d
    section Skúšobná prevádzka
    Agent triedi faktúry :a3, after a2, 10d
    Schválenie vedením :milestone, m1, after a3, 0d
    section Ostrá prevádzka
    Bežné používanie :a4, after m1, 20d
```

Výsledok (takto sa nakreslí):  

```mermaid
gantt
    title Zavedenie agenta v kancelárii
    dateFormat YYYY-MM-DD
    axisFormat %d.%m.
    section Príprava
    Výber úloh pre agenta :a1, 2027-01-11, 5d
    Nastavenie oprávnení :a2, after a1, 3d
    section Skúšobná prevádzka
    Agent triedi faktúry :a3, after a2, 10d
    Schválenie vedením :milestone, m1, after a3, 0d
    section Ostrá prevádzka
    Bežné používanie :a4, after m1, 20d
```

- `section` rozdelí plán na časti.  
- `:a1, 2027-01-11, 5d` znamená skratka `a1`, začiatok 11. januára,  
  trvanie 5 dní.  
- `after a1` znamená „začni po úlohe a1“. Keď posuniete prvú úlohu,  
  ostatné sa posunú s ňou.  
- `milestone` je dôležitý bod bez trvania, napríklad schválenie.  

#### Vyskúšajte

- Posuňte začiatok na 18. januára. Posunuli sa aj ďalšie úlohy?  
- Pridajte úlohu „Školenie kolegov“ pred ostrú prevádzku.  

### 5.5 Ďalšie jednoduché typy

Tieto typy sa hodia skôr do prezentácií a správ. Zápis je krátky,  
preto ich stačí poznať.  

**Koláčový graf (`pie`):** podiely z celku. Za dvojbodkou je číslo,  
Mermaid si percentá vypočíta sám.  

Zápis (toto píšete):  

```text
pie title Čas agenta za týždeň
    "Faktúry" : 40
    "E-maily" : 35
    "Prehľady" : 25
```

Výsledok (takto sa nakreslí):  

```mermaid
pie title Čas agenta za týždeň
    "Faktúry" : 40
    "E-maily" : 35
    "Prehľady" : 25
```

**Časová os (`timeline`):** udalosti za sebou, bez presných dátumov.  

Zápis (toto píšete):  

```text
timeline
    title Kurz AI agenti
    Blok 1 : Prvý prompt
    Blok 2 : Automatizácie
    Blok 3 : Agenti
    Blok 4 : Vlastný agent
```

Výsledok (takto sa nakreslí):  

```mermaid
timeline
    title Kurz AI agenti
    Blok 1 : Prvý prompt
    Blok 2 : Automatizácie
    Blok 3 : Agenti
    Blok 4 : Vlastný agent
```

**Cesta zákazníka (`journey`):** kroky a spokojnosť pri každom z nich.  
Číslo 1 až 5 je spokojnosť (5 najlepšia), za ním je, kto krok robí.  

Zápis (toto píšete):  

```text
journey
    title Zákazník objednáva kávu
    section Nákup
      Nájde kávu: 5: Zákazník
      Zaplatí: 3: Zákazník
    section Doručenie
      Čaká na balík: 2: Zákazník
```

Výsledok (takto sa nakreslí):  

```mermaid
journey
    title Zákazník objednáva kávu
    section Nákup
      Nájde kávu: 5: Zákazník
      Zaplatí: 3: Zákazník
    section Doručenie
      Čaká na balík: 2: Zákazník
```

**Štyri kvadranty (`quadrantChart`):** veci rozdelené podľa dvoch  
hľadísk. Súradnice `[0.8, 0.8]` sú čísla od 0 do 1 (vodorovne,  
zvislo). `quadrant-1` je vpravo hore, ďalšie idú proti smeru  
hodinových ručičiek.  

Zápis (toto píšete):  

```text
quadrantChart
    title Úlohy pre agenta
    x-axis Málo času --> Veľa času
    y-axis Malý prínos --> Veľký prínos
    quadrant-1 Zveriť agentovi
    quadrant-2 Naplánovať
    quadrant-3 Vynechať
    quadrant-4 Robiť ručne
    Faktúry: [0.8, 0.8]
    E-maily: [0.6, 0.4]
```

Výsledok (takto sa nakreslí):  

```mermaid
quadrantChart
    title Úlohy pre agenta
    x-axis Málo času --> Veľa času
    y-axis Malý prínos --> Veľký prínos
    quadrant-1 Zveriť agentovi
    quadrant-2 Naplánovať
    quadrant-3 Vynechať
    quadrant-4 Robiť ručne
    Faktúry: [0.8, 0.8]
    E-maily: [0.6, 0.4]
```

#### Vyskúšajte

- V koláčovom grafe pridajte položku „Porady“ s hodnotou 10.  
- Do kvadrantov pridajte vlastnú úlohu, napríklad „Zápisnice“.  

## 6. Diagram a agent v praxi

### 6.1 Agent nakreslí diagram z vášho opisu

Opíšte proces vlastnými slovami a nechajte agenta nakresliť diagram.  
Pri čítaní diagramu hneď uvidíte, čo agent pochopil inak, ako ste  
mysleli.  

```xml
<uloha>
Nakresli v Mermaid vývojový diagram podľa opisu procesu.
</uloha>

<opis>
Každú faktúru prečítame. Ak v nej chýba suma, opýtame sa
kolegyne z účtovníctva. Faktúry nad 1 000 EUR dáme do priečinka
faktury/velke, ostatné do faktury/male. Nakoniec každú zapíšeme
do prehľadu.
</opis>

<pravidla>
- Použi flowchart TD a najviac 10 krokov.
- Text v krokoch píš po slovensky a do úvodzoviek.
- Skratky krokov píš bez diakritiky.
- Nepridávaj farby ani kroky, ktoré v opise nie sú.
</pravidla>
```

Agent môže odpovedať napríklad takto.  

Zápis (toto píšete):  

```text
flowchart TD
    A["Prečítaj faktúru"] --> B{"Je v nej suma?"}
    B -->|"nie"| Q["Opýtaj sa používateľa"]
    B -->|"áno"| C{"Suma nad 1 000 EUR?"}
    C -->|"áno"| V["Presuň do faktury/velke"]
    C -->|"nie"| M["Presuň do faktury/male"]
    V --> Z["Zapíš do prehľadu"]
    M --> Z
```

Výsledok (takto sa nakreslí):  

```mermaid
flowchart TD
    A["Prečítaj faktúru"] --> B{"Je v nej suma?"}
    B -->|"nie"| Q["Opýtaj sa používateľa"]
    B -->|"áno"| C{"Suma nad 1 000 EUR?"}
    C -->|"áno"| V["Presuň do faktury/velke"]
    C -->|"nie"| M["Presuň do faktury/male"]
    V --> Z["Zapíš do prehľadu"]
    M --> Z
```

Skontrolujte: sú v diagrame všetky kroky z opisu? Nepridal agent  
nejaký vlastný? V tomto prípade napísal „Opýtaj sa používateľa“  
namiesto kolegyne z účtovníctva. Presne takéto drobnosti diagram  
odhalí.  

### 6.2 Diagram ako zadanie pre agenta

Ten istý diagram môžete dať agentovi ako postup. Vložte ho do zadania  
celý, ako text. Vyskúšajte to v cvičnom priečinku z kapitoly  
o nastaveniach (úroveň 2, aby sa agent pred presunom súborov pýtal):  

```xml
<uloha>
Roztrieď faktúry v priečinku faktury presne podľa diagramu.
Pred každým presunom mi povedz, čo ideš urobiť.
</uloha>

<diagram>
flowchart TD
    A["Prečítaj faktúru"] --> B{"Je v nej suma?"}
    B -->|"nie"| Q["Opýtaj sa používateľa"]
    B -->|"áno"| C{"Suma nad 1 000 EUR?"}
    C -->|"áno"| V["Presuň do faktury/velke"]
    C -->|"nie"| M["Presuň do faktury/male"]
    V --> Z["Zapíš do prehľadu"]
    M --> Z
</diagram>
```

Agent pri každej faktúre prejde diagramom: prečíta sumu, rozhodne  
a faktúru presunie. Ak sa niečo nezhoduje s diagramom, napríklad  
chýba suma, vie, že sa má opýtať.  

> **Prečo diagram a nie odsek textu?** V diagrame nemôžete  
> zabudnúť na vetvu. Každé rozhodnutie má jasne viditeľné „áno“  
> aj „nie“.  

### 6.3 Diagram v súbore s pokynmi

Diagram môžete vložiť aj do `CLAUDE.md` (Claude Code) alebo  
`AGENTS.md` (OpenCode). Agent ho prečíta pri každej práci v danom  
priečinku:  

````markdown
# Kancelária

## Spracovanie faktúr

Pri faktúrach postupuj podľa tohto diagramu:

```mermaid
flowchart TD
    A["Prečítaj faktúru"] --> B{"Je v nej suma?"}
    B -->|"nie"| Q["Opýtaj sa používateľa"]
    B -->|"áno"| Z["Zapíš do prehľadu"]
```
````

Keď sa postup vo firme zmení, opravte diagram. Diagram, ktorý zaostáva  
za skutočnosťou, je horší než žiadny: ľudia aj agent podľa neho  
konajú.  

### 6.4 Celý postup ako diagram

Takto vyzerá práca s diagramom a agentom od začiatku do konca:  

Zápis (toto píšete):  

```text
flowchart LR
    O["Opíšete proces"] --> D["Agent napíše diagram"]
    D --> L["Vložíte do mermaid.live"]
    L -->|"chyba"| D
    L -->|"vykreslí sa"| K["Skontrolujete obsah"]
    K -->|"nesedí"| O
    K -->|"sedí"| H["Hotový diagram"]
```

Výsledok (takto sa nakreslí):  

```mermaid
flowchart LR
    O["Opíšete proces"] --> D["Agent napíše diagram"]
    D --> L["Vložíte do mermaid.live"]
    L -->|"chyba"| D
    L -->|"vykreslí sa"| K["Skontrolujete obsah"]
    K -->|"nesedí"| O
    K -->|"sedí"| H["Hotový diagram"]
```

Všimnite si dve slučky. Prvú („chyba“) opraví agent sám. Druhú  
(„nesedí“) môže rozhodnúť len človek. Agent dokáže opraviť zápis,  
ale či diagram opisuje skutočnosť, viete len vy.  

### Pravidlá pre dobrý diagram

- Jeden diagram odpovedá na jednu otázku.  
- Najviac 10 až 12 krokov. Väčší diagram rozdeľte na dva.  
- Na šípkach z rozhodnutí sú popisy („áno“, „nie“).  
- Každá slučka má koniec.  
- Farby a ozdoby nepotrebujete, dôležitá je štruktúra.  

## 7. Bezpečnosť

- **Do diagramov nedávajte heslá ani osobné údaje.** Diagram sa  
  ľahko prepošle ďalej.  
- **Odkaz z mermaid.live obsahuje celý diagram.** Kto dostane odkaz,  
  uvidí všetko, čo ste do diagramu napísali.  
- **Diagram nie je dôkaz.** Agent nakreslí pekný diagram aj vtedy,  
  keď proces pochopil zle. Obsah vždy skontrolujte s ľuďmi, ktorí  
  proces robia.  

## 8. Časté chyby

| Problém | Príčina | Riešenie |  
|---|---|---|  
| `Parse error` | zátvorka alebo znak v texte | text do úvodzoviek |  
| `Parse error` pri rámčeku | chýba `end` | doplňte `end` |  
| diagram je neprehľadný | príliš veľa krokov | rozdeľte ho na dva |  
| šípky sa krížia | zlý smer | skúste `LR` namiesto `TD` |  
| mapa je pokrivená | nerovnaké odsadenie | skontrolujte medzery |  
| AI pridala kroky navyše | nejasné zadanie | „nepridávaj kroky navyše“ |  

## 9. Úlohy na precvičenie

1. Nakreslite v mermaid.live, ako sa u vás schvaľuje faktúra.  
2. Pridajte do diagramu jedno rozhodnutie a jednu slučku s koncom.  
3. Opíšte AI vlastný proces (napríklad nástup nového kolegu)  
   a nechajte ju nakresliť diagram. Nájdite v ňom aspoň jednu chybu.  
4. Nakreslite postupnosť: vy, agent a priečinok so súbormi, keď  
   agent vytvára zhrnutie dokumentu.  
5. Nakreslite myšlienkovú mapu projektu, ktorý vás čaká.  
6. Dajte agentovi v cvičnom priečinku diagram z časti 6.2 ako  
   zadanie a sledujte, či sa ho drží.  

## 10. Zhrnutie

- **Mermaid** je diagram napísaný textom. AI ho vie napísať aj  
  prečítať.  
- Diagram si pozriete v **mermaid.live**, VS Code či Obsidiane.  
- Základ: obdĺžnik `A["Text"]`, šípka `-->`, rozhodnutie `{ }`.  
- **Prvý riadok** určuje typ: tok, postupnosť, stavy, mapa, plán.  
- Text píšte do **úvodzoviek**, skratky **bez diakritiky**.  
- Chybu pošlite AI **celú**, aj s číslom riadka.  
- Diagram je dobré **zadanie** aj **návod** pre agenta.  
- Diagram **nie je dôkaz**. Obsah kontroluje človek.  

## 11. Slovníček

| Pojem | Význam |  
|---|---|  
| Mermaid | spôsob, ako nakresliť diagram textom |  
| vývojový diagram (flowchart) | kroky a rozhodnutia so šípkami |  
| uzol | jeden obdĺžnik alebo kosoštvorec v diagrame |  
| šípka (hrana) | spojenie dvoch krokov |  
| rozhodnutie | kosoštvorec, z ktorého vedú dve cesty |  
| slučka | šípka, ktorá vedie späť na skorší krok |  
| rámček (subgraph) | skupina krokov, napríklad jednej osoby |  
| mermaid.live | webová stránka na kreslenie diagramov |  

## Zdroje

- Mermaid – úvod: mermaid.js.org/intro/  
- Mermaid – vývojové diagramy: mermaid.js.org/syntax/flowchart.html  
- Mermaid Live Editor: mermaid.live  
- VS Code 1.121 – Mermaid v náhľade Markdownu:  
  code.visualstudio.com/updates/v1_121
