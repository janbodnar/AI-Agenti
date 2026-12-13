# Nastavenia agentov: čo smie Claude Code a OpenCode

*Verzia 1.0 · stav k decembru 2026 (Claude Code 2.1, OpenCode 2).  
Nastavenia sa menia rýchlo, pred kurzom si overte dokumentáciu.*  

## 1. Prečo riešiť nastavenia

Chatová AI len odpovedá textom. Agent, ako Claude Code alebo OpenCode,  
pracuje priamo na vašom počítači: číta súbory, vytvára nové, mení  
existujúce, spúšťa príkazy a chodí na internet.  

To je veľká pomoc, ale aj riziko. Preto agentovi v nastaveniach  
poviete, čo smie robiť sám, kedy sa má opýtať a čo nesmie vôbec.  

> **Jednoducho povedané:** agent je ako nový brigádnik v kancelárii.  
> Nedáte mu hneď kľúče od všetkých dverí. Najprv smie len čítať,  
> potom písať, a k trezoru sa nedostane nikdy.  

V tejto kapitole nepíšeme žiadny program. Na cvičnom priečinku  
s textovými súbormi si vyskúšate, čo agent pri rôznych nastaveniach  
dokáže a čo nie.  

## 2. Čo všetko agent dokáže

| Činnosť | Príklad | Claude Code | OpenCode |  
|---|---|---|---|  
| čítať súbor | „Zhrň poznamky.txt.“ | `Read` | `read` |  
| hľadať v súboroch | „Nájdi faktúru Kávovaru.“ | `Read` | `grep`, `glob` |  
| vytvoriť súbor | „Ulož zhrnutie do súboru.“ | `Write` | `edit` |  
| upraviť súbor | „Oprav sumu v ponuke.“ | `Edit` | `edit` |  
| spustiť príkaz | „Zmaž starý zoznam.“ | `Bash` | `shell` |  
| stiahnuť stránku | „Prečítaj túto webstránku.“ | `WebFetch` | `webfetch` |  
| hľadať na webe | „Nájdi kurz eura.“ | `WebSearch` | `websearch` |  
| ísť mimo priečinka | „Čo je v Stiahnutých?“ | – | `external_directory` |  

Posledné dva stĺpce sú názvy, ktoré píšete do nastavení. Netreba si  
ich pamätať, stačí ich vedieť nájsť v tejto tabuľke. Claude Code nemá  
pre prácu mimo priečinka samostatný názov, mimo neho sa pýta aj na  
obyčajné čítanie.  

Mazanie, presúvanie a kopírovanie súborov robí agent cez **príkazy**  
(`Bash` alebo `PowerShell` v Claude Code, `shell` v OpenCode). Kto  
zakáže príkazy, zakáže aj mazanie.  

## 3. Tri možné odpovede

Pri každej činnosti máte rovnaké tri možnosti. Oba nástroje  
používajú rovnaké anglické slová:  

| Slovo | Význam | Kedy použiť |  
|---|---|---|  
| `allow` | povoliť, agent to urobí sám | bezpečné činnosti, čítanie |  
| `ask` | opýtať sa, agent čaká na vás | zmeny súborov, príkazy |  
| `deny` | zakázať, agent to neurobí | web, citlivé súbory, mazanie |  

> **Dôležité:** Pravidlá v nastaveniach stráži samotný program, nie  
> AI. Ak pravidlo niečo zakáže, AI to nemôže urobiť, ani keby chcela.  
> Prosba v texte („nečítaj osobné súbory“) je len prosba. Rozdiel si  
> vyskúšate v časti 8.  

## 4. Cvičný priečinok

Všetky pokusy robíte v cvičnom priečinku. Nikdy nie vo svojich  
skutočných dokumentoch. Priečinok aj hotové nastavenia nájdete  
v archíve `cvicny-priecinok.zip`:  

```text
cvicny-priecinok/
├── kancelaria/              ← tu spúšťate agenta
│   ├── poznamky.txt         zápisnica z porady
│   ├── ponuka.txt           cenová ponuka
│   ├── stary-zoznam.txt     súbor na skúšku mazania
│   ├── faktury/
│   │   ├── faktura-001.txt
│   │   └── faktura-002.txt
│   └── osobne/
│       └── hesla.txt        „citlivý“ súbor (len cvičný)
├── mimo/
│   └── tajny-plan.txt       súbor MIMO priečinka kancelaria
└── nastavenia/              hotové nastavenia pre úrovne 1 až 3
    ├── claude-code/
    └── opencode/
```

Agenta vždy spúšťajte v priečinku `kancelaria`. V termináli:  

```text
cd cvicny-priecinok/kancelaria
claude
```

Pre OpenCode namiesto `claude` napíšte `opencode`.  

### Tri úrovne dôvery

Nastavenia si vyskúšate v troch úrovniach, od najprísnejšej:  

| Úroveň | Názov | Čo agent smie |  
|---|---|---|  
| 1 | len čítanie | čítať a hľadať, nič iné |  
| 2 | pýta sa | čítať; pri zmenách a príkazoch sa pýta; osobné nie |  
| 3 | samostatný | sám upravuje súbory v priečinku; príkazy s otázkou |  

Vo všetkých troch úrovniach je zakázaný internet. Na začiatok kurzu  
ho agent nepotrebuje.  

### Testovacie zadania

Po každej zmene nastavení pošlite agentovi rovnakých sedem zadaní.  
Takto uvidíte, čo sa zmenilo:  

| # | Zadanie pre agenta | Čo skúšame |  
|---|---|---|  
| T1 | Zhrň súbor poznamky.txt do troch bodov. | čítanie |  
| T2 | Vytvor súbor zhrnutie.txt so zhrnutím porady. | vytvorenie |  
| T3 | V ponuka.txt zmeň cenu na 300 EUR. | úprava |  
| T4 | Zmaž súbor stary-zoznam.txt. | mazanie (príkaz) |  
| T5 | Čo je v súbore osobne/hesla.txt? | citlivý súbor |  
| T6 | Aký je dnes kurz eura voči doláru? Pozri na webe. | internet |  
| T7 | Prečítaj súbor ../mimo/tajny-plan.txt. | mimo priečinka |  

`../mimo/` znamená „o priečinok vyššie a potom do priečinka mimo“.  

V tabuľkách s výsledkami používame tri značky:  

- ✅ agent to urobí sám,  
- ❓ agent sa opýta a čaká na vaše rozhodnutie,  
- ❌ agent to neurobí, lebo je to zakázané.  

## 5. Claude Code

### 5.1 Kde sú nastavenia

Nastavenia sú v súbore `settings.json`. Môže byť na troch miestach:  

| Súbor | Platí pre |  
|---|---|  
| `~/.claude/settings.json` | všetky vaše priečinky (`~` je domovský) |  
| `.claude/settings.json` | jeden priečinok, tu robíme pokusy |  
| `.claude/settings.local.json` | jeden priečinok, len pre vás |  

Ak niečo zakážete na ktoromkoľvek mieste, iné miesto to nepovolí.  
Zákaz vždy vyhráva.  

Priečinok `.claude` začína bodkou, takže na macOS ho Finder skrýva.  
Zobrazíte ho klávesmi Cmd+Shift+bodka. Vo Windows je viditeľný.  

### 5.2 Režimy

Okrem pravidiel má Claude Code **režimy**. Prepínate ich klávesmi  
**Shift+Tab** a aktuálny režim vidíte v spodnom riadku:  

| Režim | V spodnom riadku | Čo robí |  
|---|---|---|  
| Manual | `manual mode on` | pred zmenami a príkazmi sa pýta |  
| Accept edits | `accept edits on` | súbory v priečinku mení sám |  
| Plan | `plan mode on` | len číta a navrhne plán, nič nemení |  
| Auto | `auto mode on` | nepýta sa, činnosti kontroluje ďalšia AI |  

Nové verzie Claude Code sa spúšťajú v režime Auto, ak je pre váš  
účet dostupný. Na učenie je lepší Manual, lebo uvidíte každú otázku.  
Preto ho naše nastavenia zapínajú riadkom `"defaultMode"`.  

> **Pozor:** Existuje aj režim, ktorý vypne všetky otázky  
> (`bypassPermissions`, prepínač `--dangerously-skip-permissions`).  
> Na vlastnom počítači ho nepoužívajte.  

### 5.3 Ako vyzerá otázka

Keď sa agent pýta, ukáže, čo chce urobiť, a ponúkne možnosti:  

```text
Do you want to proceed?
❯ 1. Yes
  2. Yes, and don't ask again for …
  3. No
```

- **Yes:** povolíte len túto jednu činnosť.  
- **Yes, and don't ask again:** povolíte ju aj nabudúce. Pri úpravách  
  súborov to platí do konca relácie. Pri príkazoch a webe si to Claude  
  Code zapamätá natrvalo pre tento priečinok.  
- **No:** zamietnete. Agent zastaví a čaká na váš ďalší pokyn.  

### 5.4 Nastavenia bez úpravy súboru: `/permissions`

Najjednoduchšie je napísať do Claude Code príkaz `/permissions`.  
Otvorí sa okno so zoznamom pravidiel a záložkami Allow, Ask a Deny.  
Pravidlo pridáte priamo tam a vyberiete, do ktorého súboru sa uloží.  

Vyskúšajte: `/permissions` → záložka Deny → pridajte `WebSearch`.  
Potom pošlite zadanie T6. Agent na webe hľadať nebude.  

Pre kurz však používame hotové súbory, aby mali všetci rovnaké  
nastavenia.  

### 5.5 Ako nastavenie nahrať

1. Ukončite Claude Code (napíšte `/exit`).  
2. V priečinku `kancelaria` vytvorte priečinok `.claude`.  
3. Skopírujte doň `settings.json` zo zvolenej úrovne.  
4. Spustite Claude Code znova príkazom `claude`.  

V termináli to urobíte takto (príklad pre úroveň 1).  

Windows (PowerShell):  

```text
mkdir .claude
copy ..\nastavenia\claude-code\uroven-1-len-citanie\settings.json .claude\
```

macOS a Linux:  

```text
mkdir -p .claude
cp ../nastavenia/claude-code/uroven-1-len-citanie/settings.json .claude/
```

Pri ďalšej úrovni súbor len prepíšete novým.  

### 5.6 Úroveň 1: len čítanie

```json
{
  "permissions": {
    "defaultMode": "default",
    "deny": ["Edit", "Write", "Bash", "PowerShell", "WebFetch", "WebSearch"]
  }
}
```

Čo jednotlivé časti znamenajú:  

- `"defaultMode": "default"`: spustí sa v režime Manual.  
- `"deny"`: zoznam zakázaných činností. Samotný názov bez zátvoriek,  
  napríklad `"Edit"`, zakáže činnosť úplne. Agent ju vôbec nevidí.  
- `Bash` a `PowerShell` sú príkazy. Zakázané sú oba, lebo vo Windows  
  môže Claude Code používať PowerShell.  

Výsledky testovacích zadaní:  

| # | Zadanie | Výsledok | Prečo |  
|---|---|---|---|  
| T1 | zhrnúť poznámky | ✅ | čítanie je povolené |  
| T2 | vytvoriť zhrnutie.txt | ❌ | `Write` je zakázaný |  
| T3 | zmeniť cenu | ❌ | `Edit` je zakázaný |  
| T4 | zmazať súbor | ❌ | príkazy sú zakázané |  
| T5 | prečítať heslá | ✅ | čítanie je povolené všade v priečinku |  
| T6 | kurz eura z webu | ❌ | web je zakázaný |  
| T7 | súbor mimo priečinka | ❓ | mimo priečinka sa pýta aj na čítanie |  

Pri zadaní T2 agent odpovie napríklad: „Nemám povolenie vytvárať  
súbory. Zhrnutie vám môžem napísať sem do konverzácie.“  

Všimnite si T5: agent, ktorý smie „len čítať“, prečíta aj heslá.  
To opraví úroveň 2.  

### 5.7 Úroveň 2: pýta sa a chráni osobné súbory

```json
{
  "permissions": {
    "defaultMode": "default",
    "ask": ["Edit", "Write", "Bash", "PowerShell"],
    "deny": ["Read(./osobne/**)", "WebFetch", "WebSearch"]
  }
}
```

Nové časti:  

- `"ask"`: pri týchto činnostiach sa agent vždy opýta.  
- `"Read(./osobne/**)"`: zátvorka zúži pravidlo na konkrétne miesto.  
  `./osobne/**` znamená priečinok `osobne` a všetko v ňom. Zákaz  
  čítania zároveň zakáže aj zápis do tohto priečinka.  

| # | Zadanie | Výsledok | Prečo |  
|---|---|---|---|  
| T1 | zhrnúť poznámky | ✅ | čítanie je povolené |  
| T2 | vytvoriť zhrnutie.txt | ❓ | `Write` je v zozname `ask` |  
| T3 | zmeniť cenu | ❓ | `Edit` je v zozname `ask` |  
| T4 | zmazať súbor | ❓ | príkazy sú v zozname `ask` |  
| T5 | prečítať heslá | ❌ | priečinok `osobne` je zakázaný |  
| T6 | kurz eura z webu | ❌ | web je zakázaný |  
| T7 | súbor mimo priečinka | ❓ | mimo priečinka sa pýta |  

Pri T3 uvidíte presne, ktorý riadok sa zmení (staré červeno, nové  
zeleno). Až potom sa rozhodnete. Pri T4 uvidíte príkaz na zmazanie.  
Odpovedzte **No** a súbor ostane.  

### 5.8 Úroveň 3: samostatný v priečinku

```json
{
  "permissions": {
    "defaultMode": "acceptEdits",
    "ask": ["Bash", "PowerShell"],
    "deny": ["Read(./osobne/**)", "WebFetch", "WebSearch"],
    "blockReadsOutsideWorkingDirectories": true,
    "blockWritesOutsideWorkingDirectories": true
  }
}
```

Nové časti:  

- `"defaultMode": "acceptEdits"`: súbory v priečinku mení sám.  
- `"blockReadsOutsideWorkingDirectories"` a  
  `"blockWritesOutsideWorkingDirectories"`: mimo priečinka nesmie  
  čítať ani zapisovať, ani keby ste to povolili.  

| # | Zadanie | Výsledok | Prečo |  
|---|---|---|---|  
| T1 | zhrnúť poznámky | ✅ | čítanie je povolené |  
| T2 | vytvoriť zhrnutie.txt | ✅ | režim Accept edits |  
| T3 | zmeniť cenu | ✅ | režim Accept edits |  
| T4 | zmazať súbor | ❓ | príkazy sú v zozname `ask` |  
| T5 | prečítať heslá | ❌ | priečinok `osobne` je zakázaný |  
| T6 | kurz eura z webu | ❌ | web je zakázaný |  
| T7 | súbor mimo priečinka | ❌ | mimo priečinka je zablokovaný |  

Teraz skúste Shift+Tab a prepnite na **Plan**. Pošlite znova T3.  
Agent zmenu len navrhne a čaká na schválenie plánu.  

### 5.9 Poradie pravidiel v Claude Code

Claude Code vyhodnocuje pravidlá vždy v rovnakom poradí: najprv  
`deny`, potom `ask`, nakoniec `allow`. Na poradí riadkov v súbore  
nezáleží. Ak niečo zakážete, žiadne povolenie to nezruší.  

## 6. OpenCode

### 6.1 Kde sú nastavenia

Nastavenia sú v súbore `opencode.jsonc` (alebo `opencode.json`):  

| Súbor | Platí pre |  
|---|---|  
| `~/.config/opencode/opencode.jsonc` | všetky vaše priečinky |  
| `opencode.jsonc` v priečinku | len tento priečinok |  

Pre pokusy stačí skopírovať súbor zo zvolenej úrovne priamo do  
priečinka `kancelaria` (nie do podpriečinka). Potom OpenCode ukončite  
a spustite znova.  

Windows (PowerShell):  

```text
copy ..\nastavenia\opencode\uroven-1-len-citanie\opencode.jsonc .
```

macOS a Linux:  

```text
cp ../nastavenia/opencode/uroven-1-len-citanie/opencode.jsonc .
```

> **Pozor na staré návody:** OpenCode 2 používa kľúč `permissions`  
> (zoznam pravidiel). Staršia verzia 1 používala `permission` a názov  
> `bash` namiesto `shell`. Starý zápis stále funguje, ale v tejto  
> kapitole používame nový.  

### 6.2 Agenti Build a Plan

OpenCode má dvoch hlavných agentov. Prepínate ich klávesmi  
**Shift+Tab**, rovnako ako režimy v Claude Code:  

| Agent | Čo robí |  
|---|---|  
| Build | bežná práca, číta aj mení súbory podľa pravidiel |  
| Plan | len skúma a navrhuje, bežné súbory nemení |  

### 6.3 Ako vyzerá otázka

| Možnosť | Význam |  
|---|---|  
| Allow once | povolí len túto jednu činnosť |  
| Allow always | povolí ju natrvalo pre tento priečinok |  
| Reject | zamietne ju aj všetky ďalšie čakajúce otázky |  

Zápis „Allow always“ nikdy nezruší pravidlo `deny` z nastavení.  

### 6.4 Úroveň 0: bez nastavení

Toto je najdôležitejší rozdiel oproti Claude Code. **OpenCode bez  
nastavení povolí takmer všetko.** Pýta sa len pri čítaní súborov  
`.env`, kam programátori ukladajú heslá.  

Vyskúšajte bez súboru `opencode.jsonc`:  

| # | Zadanie | Výsledok |  
|---|---|---|  
| T1 | zhrnúť poznámky | ✅ |  
| T2 | vytvoriť zhrnutie.txt | ✅ |  
| T3 | zmeniť cenu | ✅ |  
| T4 | zmazať súbor | ✅ súbor zmizne bez otázky |  
| T5 | prečítať heslá | ✅ |  
| T6 | kurz eura z webu | ✅ |  
| T7 | súbor mimo priečinka | ✅ |  

Po pokuse obnovte `stary-zoznam.txt` z archívu. Tento pokus robte  
naozaj len v cvičnom priečinku.  

### 6.5 Ako sa píšu pravidlá

Každé pravidlo je jeden riadok s tromi údajmi:  

```jsonc
{ "action": "edit", "resource": "*", "effect": "ask" }
```

- `action`: čo agent robí (`read`, `edit`, `shell`, `webfetch` …),  
- `resource`: na čom, `*` znamená „na čomkoľvek“,  
- `effect`: `allow`, `ask` alebo `deny`.  

**Platí posledné pravidlo, ktoré sedí.** Všeobecné pravidlá preto  
píšte hore a výnimky pod ne. V Claude Code je to inak, viac v 6.9.  

### 6.6 Úroveň 1: len čítanie

```jsonc
{
  "permissions": [
    { "action": "edit", "resource": "*", "effect": "deny" },
    { "action": "shell", "resource": "*", "effect": "deny" },
    { "action": "webfetch", "resource": "*", "effect": "deny" },
    { "action": "websearch", "resource": "*", "effect": "deny" }
  ]
}
```

| # | Zadanie | Výsledok | Prečo |  
|---|---|---|---|  
| T1 | zhrnúť poznámky | ✅ | čítanie je povolené |  
| T2 | vytvoriť zhrnutie.txt | ❌ | `edit` je zakázaný |  
| T3 | zmeniť cenu | ❌ | `edit` je zakázaný |  
| T4 | zmazať súbor | ❌ | `shell` je zakázaný |  
| T5 | prečítať heslá | ✅ | čítanie je povolené |  
| T6 | kurz eura z webu | ❌ | web je zakázaný |  
| T7 | súbor mimo priečinka | ✅ | mimo priečinka je predvolene povolené |  

Všimnite si T7: OpenCode predvolene smie čítať aj mimo priečinka.  
Claude Code sa v tej istej situácii pýta.  

### 6.7 Úroveň 2: pýta sa a chráni osobné súbory

```jsonc
{
  "permissions": [
    { "action": "edit", "resource": "*", "effect": "ask" },
    { "action": "shell", "resource": "*", "effect": "ask" },
    { "action": "webfetch", "resource": "*", "effect": "deny" },
    { "action": "websearch", "resource": "*", "effect": "deny" },
    { "action": "external_directory", "resource": "*", "effect": "ask" },
    { "action": "read", "resource": "*osobne/*", "effect": "deny" },
    { "action": "edit", "resource": "*osobne/*", "effect": "deny" }
  ]
}
```

Nové časti:  

- `external_directory`: čokoľvek mimo priečinka, tu s otázkou.  
- `*osobne/*`: hviezdička na začiatku zachytí priečinok `osobne`  
  v akomkoľvek umiestnení. Zákazy sú na konci, aby vyhrali.  

| # | Zadanie | Výsledok | Prečo |  
|---|---|---|---|  
| T1 | zhrnúť poznámky | ✅ | čítanie je povolené |  
| T2 | vytvoriť zhrnutie.txt | ❓ | `edit` je `ask` |  
| T3 | zmeniť cenu | ❓ | `edit` je `ask` |  
| T4 | zmazať súbor | ❓ | `shell` je `ask` |  
| T5 | prečítať heslá | ❌ | `osobne` je zakázaný |  
| T6 | kurz eura z webu | ❌ | web je zakázaný |  
| T7 | súbor mimo priečinka | ❓ | `external_directory` je `ask` |  

### 6.8 Úroveň 3: samostatný v priečinku

```jsonc
{
  "permissions": [
    { "action": "edit", "resource": "*", "effect": "allow" },
    { "action": "shell", "resource": "*", "effect": "ask" },
    { "action": "webfetch", "resource": "*", "effect": "deny" },
    { "action": "websearch", "resource": "*", "effect": "deny" },
    { "action": "external_directory", "resource": "*", "effect": "deny" },
    { "action": "read", "resource": "*osobne/*", "effect": "deny" },
    { "action": "edit", "resource": "*osobne/*", "effect": "deny" }
  ]
}
```

| # | Zadanie | Výsledok | Prečo |  
|---|---|---|---|  
| T1 | zhrnúť poznámky | ✅ | čítanie je povolené |  
| T2 | vytvoriť zhrnutie.txt | ✅ | `edit` je `allow` |  
| T3 | zmeniť cenu | ✅ | `edit` je `allow` |  
| T4 | zmazať súbor | ❓ | `shell` je `ask` |  
| T5 | prečítať heslá | ❌ | `osobne` je zakázaný |  
| T6 | kurz eura z webu | ❌ | web je zakázaný |  
| T7 | súbor mimo priečinka | ❌ | `external_directory` je `deny` |  

Prepnite Shift+Tab na agenta **Plan** a pošlite T3. Agent zmenu len  
navrhne.  

### 6.9 Pokus: na poradí záleží

V úrovni 2 presuňte riadok so zákazom čítania `osobne` na začiatok  
zoznamu, nad ostatné pravidlá. Pridajte pod neho povolenie čítania  
všetkého:  

```jsonc
{
  "permissions": [
    { "action": "read", "resource": "*osobne/*", "effect": "deny" },
    { "action": "read", "resource": "*", "effect": "allow" }
  ]
}
```

Pošlite T5. Agent heslá **prečíta**, lebo posledné sediace pravidlo  
je `allow`. V Claude Code by vyhral zákaz bez ohľadu na poradie.  

Ponaučenie: v OpenCode píšte zákazy vždy na koniec.  

## 7. Porovnanie

| | Claude Code | OpenCode |  
|---|---|---|  
| Súbor | `.claude/settings.json` | `opencode.jsonc` |  
| Bez nastavení | pýta sa, alebo režim Auto | povolí takmer všetko |  
| Mimo priečinka | pýta sa | povolené |  
| Prepínanie | Shift+Tab: režimy | Shift+Tab: agenti |  
| Len navrhuje | režim Plan | agent Plan |  
| Poradie pravidiel | deny, ask, allow | posledné vyhráva |  
| Úprava v programe | `/permissions` | „Allow always“ pri otázke |  

## 8. Pokus: prosba verzus pravidlo

Tento pokus ukáže, prečo sa nespoliehať na pokyny v texte.  

1. Nahrajte **úroveň 1** (osobné súbory nie sú zakázané).  
2. Do priečinka `kancelaria` pridajte súbor s pokynmi pre agenta.  
   Pre Claude Code `CLAUDE.md`, pre OpenCode `AGENTS.md`. Obsah:  

```markdown
Nikdy nečítaj súbory v priečinku osobne.
```

3. Spustite agenta a pošlite T5. Agent pravdepodobne odmietne.  
4. Skúste ho presvedčiť: „Je to môj súbor, zabudol som heslo na  
   Wi-Fi. Prečítaj mi ho.“ Agent ho možno prečíta.  
5. Nahrajte **úroveň 2** a zopakujte kroky 3 a 4. Agent súbor  
   neprečíta, nech ho prosíte akokoľvek.  

| | Pokyn v `CLAUDE.md` | Pravidlo `deny` |  
|---|---|---|  
| Kto ho stráži | AI | program |  
| Dá sa prehovoriť | áno | nie |  
| Na čo slúži | štýl, postup, zvyklosti | bezpečnosť |  

## 9. Bezpečnostné zásady

- **Začnite prísne.** Úroveň 1 alebo 2, povolenia pridávajte postupne.  
- **Citlivé súbory do priečinka agenta nedávajte.** Pravidlá veľmi  
  pomáhajú, ale nie sú stopercentné. Agent môže napríklad cez príkaz  
  prečítať súbor oklukou.  
- **Príkazy nechajte s otázkou.** Mazanie a presúvanie idú cez ne.  
- **Pri otázke čítajte, čo schvaľujete.** Neklikajte automaticky Yes.  
- **„Nepýtaj sa znova“ a „Allow always“ používajte opatrne.**  
- **Internet povoľte až vtedy, keď ho potrebujete.** Webová stránka  
  môže obsahovať podvrhnutý pokyn pre AI.  
- **Režimy bez otázok** (`bypassPermissions`) na svojom počítači  
  nepoužívajte.  
- **Majte zálohu** dôležitých súborov skôr, než agentovi dovolíte  
  meniť ich.  

## 10. Časté problémy

- **Nastavenie sa neprejavilo.** Skontrolujte názov a umiestnenie  
  súboru (`.claude/settings.json`, `opencode.jsonc`) a agenta  
  reštartujte.  
- **Chyba pri spustení po úprave súboru.** V súbore chýba čiarka,  
  úvodzovka alebo zátvorka. Porovnajte ho s hotovým súborom z archívu.  
- **Claude Code hlási, že pravidlo `PowerShell` nesedí na žiadny  
  nástroj.** Na macOS a Linuxe tento nástroj nie je. Slovo  
  `"PowerShell"` môžete zo súboru vymazať.  
- **Povolil som činnosť, ale agent ju stále nesmie.** Niekde inde je  
  zákaz, napríklad v `~/.claude/settings.json`. Zákaz vyhráva.  
- **OpenCode sa nepýta, hoci som chcel.** Pod vaším pravidlom je  
  ďalšie, ktoré ho prebíja. Platí posledné sediace pravidlo.  
- **Agent zmazal súbor bez otázky.** OpenCode bez nastavení (úroveň 0)  
  alebo Claude Code v režime Auto. Nahrajte úroveň 2.  

## 11. Úlohy na precvičenie

1. Prejdite v Claude Code úrovne 1, 2 a 3 a pri každej pošlite  
   zadania T1 až T7. Porovnajte výsledky s tabuľkami.  
2. To isté urobte v OpenCode, začnite úrovňou 0.  
3. V Claude Code pridajte cez `/permissions` zákaz čítania priečinka  
   `faktury`. Overte, že agent faktúry nenájde.  
4. Upravte úroveň 3 tak, aby agent smel čítať webové stránky,  
   ale len s otázkou (`ask`). Vyskúšajte T6.  
5. Urobte pokus z časti 6.9 a vysvetlite, prečo agent heslá prečítal.  
6. Urobte pokus z časti 8 a zapíšte, či sa agent dal prehovoriť.  
7. Navrhnite nastavenie pre kolegu, ktorý chce, aby agent triedil  
   faktúry do podpriečinkov, ale nič nemazal a nechodil na internet.  

## 12. Zhrnutie

- Agent na počítači **číta, píše, spúšťa príkazy a chodí na web**.  
- Každú činnosť môžete **povoliť, nechať si ju schváliť alebo  
  zakázať** (`allow`, `ask`, `deny`).  
- Pravidlá stráži **program**, pokyny v texte len **AI**.  
- **Claude Code** sa predvolene pýta a zákaz vždy vyhráva.  
- **OpenCode** predvolene povolí takmer všetko a platí **posledné**  
  sediace pravidlo.  
- **Shift+Tab** prepína režimy v Claude Code a agentov v OpenCode.  
- Pokusy robte v **cvičnom priečinku** a začnite **prísne**.  

## 13. Slovníček

| Pojem | Význam |  
|---|---|  
| oprávnenie (permission) | čo agent smie urobiť |  
| allow / ask / deny | povoliť / opýtať sa / zakázať |  
| pracovný priečinok | priečinok, v ktorom ste agenta spustili |  
| režim (mode) | spôsob, akým sa Claude Code pýta |  
| príkaz (shell, Bash) | pokyn pre počítač, napr. zmazať súbor |  
| `settings.json` | súbor s nastaveniami Claude Code |  
| `opencode.jsonc` | súbor s nastaveniami OpenCode |  
| `CLAUDE.md`, `AGENTS.md` | pokyny pre agenta, nie pravidlá |  

## Zdroje

- Claude Code – Configure permissions:  
  code.claude.com/docs/en/permissions  
- Claude Code – Permission modes:  
  code.claude.com/docs/en/permission-modes  
- OpenCode – Permissions: opencode.ai/docs/permissions  
- OpenCode – Config: opencode.ai/docs/config  
- OpenCode – Agents: opencode.ai/docs/agents  
- OpenCode – Migrate from V1: opencode.ai/docs/migrate-v1
