# Claude Code: úvod a prehľad prostredí

*Verzia 1.0 · stav k decembru 2026. Nástroje sa menia rýchlo; pred  
nasadením si overte aktuálnu dokumentáciu.*  

## 1. Čo je Claude Code

Claude Code je **agent na prácu so súbormi, dátami a kódom**. Na  
rozdiel od bežného chatu Claude nielen odpovedá, ale aj sám koná:  
číta súbory v priečinku, upravuje ich, spúšťa príkazy a programy  
a pracuje s Gitom.  
Vy zadáte cieľ bežnou rečou, Claude navrhne postup, vykoná ho  
a výsledok vám ukáže na schválenie.  

Typické použitie: spracovať desiatky súborov naraz, vytvoriť report  
z tabuliek, upratať priečinok, opraviť chybu v programe, vysvetliť  
cudzí projekt alebo zautomatizovať opakovanú prácu.  

> **Jednoducho povedané:** Chat je poradca, ktorý vám povie, čo  
> spraviť. Claude Code je pomocník, ktorý to rovno spraví vo vašom  
> projekte – a pred dôležitými krokmi sa vás spýta.  

```mermaid
flowchart LR
    A[Vaše zadanie] --> B[Claude preskúma<br>súbory]
    B --> C[Navrhne plán]
    C --> D[Upraví súbory<br>spustí príkazy]
    D --> E[Overí výsledok<br>testy, náhľad]
    E -->|chyba| D
    E --> F[Ukáže zmeny<br>na schválenie]
    F --> G[Commit<br>pull request]
```

Tomuto cyklu sa hovorí **agentická slučka** (agentic loop): Claude  
opakuje kroky „preskúmaj – urob – over“, kým úloha nie je hotová.  

### 1.1 Jeden motor, viac prostredí

Claude Code nie je jeden program, ale jeden motor dostupný na  
viacerých miestach. Všetky prostredia zdieľajú rovnaké nastavenia  
projektu: súbor `CLAUDE.md`, oprávnenia aj pripojené nástroje (MCP).  

| Prostredie | Kde beží | Pre koho |  
|---|---|---|  
| terminál (CLI) | vo vašom počítači | vývojári, automatizácia |  
| Claude Desktop, karta Code | v počítači alebo v cloude | grafické prostredie |  
| web claude.ai/code | v cloude Anthropicu | bez inštalácie, aj z mobilu |  
| VS Code, JetBrains | v editore kódu | kto programuje v IDE |  

K tomu existujú dve príbuzné miesta, ktoré **nie sú** Claude Code,  
ale často sa s ním zamieňajú:  

| Prostredie | Čo to je |  
|---|---|  
| chat na claude.ai | konverzácia, artefakty, dokumenty |  
| Claude v Google Sheets | bočný panel priamo v tabuľke |  

### 1.2 Nielen pre vývojárov

Názov „Code“ zvádza k predstave, že ide o nástroj pre programátorov.  
V skutočnosti Claude Code pracuje s **akýmikoľvek súbormi**: textami,  
tabuľkami, PDF, obrázkami či dátami. Kód je pre neho len prostriedok,  
ktorým úlohu splní – napíše si krátky skript, spustí ho a vráti vám  
výsledok. Vy kód čítať ani písať nemusíte.  

> **Jednoducho povedané:** Ak vaša práca znamená otvárať veľa  
> súborov, kopírovať medzi nimi údaje a opakovať tie isté kroky,  
> Claude Code vám pomôže, aj keď ste nikdy neprogramovali.  

| Profesia | Príklad úlohy pre Claude Code |  
|---|---|  
| účtovník, ekonóm | zlúčiť 12 mesačných výpisov do jednej tabuľky |  
| analytik, controller | z CSV exportov spraviť report s grafmi |  
| asistent, office manažér | premenovať a roztriediť stovky dokumentov |  
| marketér | skontrolovať odkazy a texty na celom webe |  
| HR | z životopisov v PDF vytvoriť prehľadnú tabuľku |  
| právnik | porovnať dve verzie zmluvy a vypísať zmeny |  
| učiteľ, lektor | z poznámok vytvoriť testy a materiály v Markdowne |  
| novinár, redaktor | prepísať a zjednotiť štýl desiatok článkov |  
| vedec, študent | vyčistiť namerané dáta a spraviť štatistiku |  
| projektový manažér | zo stavových správ zostaviť týždenný report |  
| dizajnér | zmenšiť a skonvertovať obrázky do jednotných formátov |  
| IT správca | skontrolovať logy a navrhnúť úpravy konfigurácie |  
| vývojár | opraviť chybu, napísať testy, pripraviť pull request |  

> **Tip:** Pre nevývojárov je najvhodnejší Claude Desktop (karta  
> Code, prostredie Local). Zvolíte priečinok, napíšete úlohu bežnou  
> rečou a zmeny schvaľujete myšou. Terminál ani Git nepotrebujete.  

### 1.3 Agent harness: čo z modelu robí agenta

Jazykový model (napríklad Claude Opus alebo Sonnet) sám osebe vie len  
čítať text a písať text. Nevie otvoriť súbor, spustiť program ani  
si zapamätať, čo robil pred hodinou. To všetko mu dodáva **agent  
harness** – doslova „postroj“, softvérová výbava okolo modelu.  

```mermaid
flowchart LR
    M[Jazykový model<br>myslí a rozhoduje] <--> H[Agent harness]
    H --> T[Nástroje<br>súbory, shell, web]
    H --> P[Povolenia<br>čo smie bez opýtania]
    H --> S[Relácie<br>história, pamäť]
    H --> C[Kontext<br>CLAUDE.md, skills, MCP]
    H --> U[Rozhranie<br>terminál, app, web]
```

Harness zabezpečuje najmä:  

| Časť harnessu | Čo robí |  
|---|---|  
| agentická slučka | opakuje kroky, kým úloha nie je hotová |  
| nástroje | čítanie a úprava súborov, príkazy, vyhľadávanie |  
| povolenia a sandbox | rozhoduje, čo agent smie a kde beží |  
| správa kontextu | vyberá, čo model uvidí; zhrnie dlhú konverzáciu |  
| pamäť a relácie | ukladá históriu a umožní pokračovať neskôr |  
| rozšírenia | MCP konektory, skills, hooks, subagenti |  
| rozhranie | terminál, desktopová aplikácia, web, editor |  

> **Jednoducho povedané:** **Agent = model + harness.** Model je  
> mozog, harness sú ruky, nástroje a pravidlá. Claude Code je  
> harness od Anthropicu postavený okolo modelov Claude.  

Prečo na tom záleží: rovnaký model môže v rôznych harnessoch  
pracovať rôzne dobre. Kvalitu agenta určuje aj to, aké nástroje  
dostane, ako sa riadi kontext a ako sa overujú výsledky. Preto sa  
nástroje v časti 10 porovnávajú ako harnessy, nie len ako modely.  

### 1.4 Čo potrebujete

- platený plán Claude: Pro, Max, Ultra, Team alebo Enterprise,  
- alternatívne účet v Claude Console (platba za API podľa spotreby),  
- priečinok so súbormi, s ktorými má Claude pracovať,  
- pre prácu s kódom ideálne Git a projekt na GitHube.  

> **Pozor:** Plán Free Claude Code nezahŕňa. Spotreba Claude Code sa  
> počíta do rovnakých limitov ako chat na claude.ai.  

## 2. Porovnanie prostredí

| Vlastnosť | claude.ai chat | terminál | Desktop | web | Google Sheets |  
|---|---|---|---|---|---|  
| inštalácia | nie | áno | áno | nie | doplnok |  
| vaše lokálne súbory | len nahrané | áno | áno | nie | len tabuľka |  
| spúšťa príkazy | v sandboxe | áno | áno | v cloude | nie |  
| beží po zatvorení | – | nie | cloud áno | áno | nie |  
| práca s Gitom | nie | áno | áno | GitHub | nie |  
| prehľad zmien (diff) | nie | text | grafický | grafický | návrhy |  
| viac úloh naraz | nie | viac okien | áno | áno | nie |  
| z mobilu | áno | nie | nie | áno | nie |  
| ovládanie | myš | klávesnica | myš | myš | myš |  
| vhodné pre | text, analýzu | vývojárov | väčšinu ľudí | dlhé úlohy | tabuľky |  

```mermaid
flowchart TD
    A{Čo potrebujete?} -->|odpoveď, text,<br>dokument| B[claude.ai chat]
    A -->|upraviť tabuľku,<br>ktorú mám otvorenú| C[Claude v Google Sheets]
    A -->|pracovať so súbormi<br>a kódom| D{Kde sú súbory?}
    D -->|v mojom počítači| E{Terminál vám<br>vyhovuje?}
    E -->|áno| F[Claude Code<br>v termináli]
    E -->|nie| G[Claude Desktop<br>karta Code]
    D -->|na GitHube,<br>dlhá úloha| H[claude.ai/code<br>web a mobil]
```

> **Tip:** Na začiatok kurzu odporúčame Claude Desktop. Nemusíte  
> poznať terminál, zmeny vidíte farebne a jedným klikom prepnete  
> úlohu do cloudu.  

## 3. claude.ai: chat

Chat na claude.ai (web, aplikácia v počítači aj v mobile) je miesto  
na konverzáciu. Claude tu odpovedá, píše texty, analyzuje nahrané  
súbory a vytvára artefakty: dokumenty, prezentácie, tabuľky alebo  
malé aplikácie (pozri kapitolu `artefakty.md`).  

So zapnutou funkciou **Create and edit files** má Claude aj vlastné  
izolované prostredie (sandbox) v cloude. Tam vie spustiť Python,  
spracovať dáta a vrátiť vám hotový súbor na stiahnutie.  

Rozdiel oproti Claude Code:  

| claude.ai chat | Claude Code |  
|---|---|  
| pracuje s tým, čo nahráte | pracuje priamo v projekte |  
| výsledok je odpoveď alebo súbor | výsledok sú zmeny v súboroch |  
| nepozná váš repozitár | číta celý repozitár, `CLAUDE.md` |  
| nerobí commity | robí commity a pull requesty |  
| dostupné aj na pláne Free | od plánu Pro |  

> **Jednoducho povedané:** Ak chcete výsledok „do ruky“ (text,  
> tabuľku, prezentáciu), stačí chat. Ak chcete, aby Claude zmenil  
> veci vo vašom projekte, použite Claude Code.  

## 4. Claude Code v termináli (CLI)

Terminál je pôvodné a najúplnejšie prostredie Claude Code. Ovláda sa  
písaním: zadáte úlohu, Claude pracuje a pred zmenami sa pýta.  

### 4.1 Inštalácia

macOS, Linux a WSL:  

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

Windows PowerShell:  

```powershell
irm https://claude.ai/install.ps1 | iex
```

Alternatívne cez správcu balíkov:  

```bash
brew install --cask claude-code      # macOS, Homebrew
winget install Anthropic.ClaudeCode  # Windows
```

Inštaláciu overíte príkazom `claude --version`. Natívna inštalácia  
sa aktualizuje sama; Homebrew a WinGet treba aktualizovať ručne.  

> **Tip:** Na Windowse nainštalujte aj Git for Windows. Claude Code  
> potom môže používať Bash; bez neho použije PowerShell.  

### 4.2 Prvé spustenie

```bash
cd cesta/k/projektu
claude
```

Pri prvom spustení sa otvorí prehliadač a prihlásite sa účtom Claude.  
Potom môžete písať úlohy bežnou rečou, napríklad:  

> čo robí tento projekt a z akých častí sa skladá?  

### 4.3 Základné príkazy

| Príkaz | Čo urobí |  
|---|---|  
| `claude` | spustí interaktívnu reláciu |  
| `claude "úloha"` | spustí reláciu s úvodnou úlohou |  
| `claude -p "otázka"` | jednorazová odpoveď, potom skončí |  
| `claude -c` | pokračuje v poslednej konverzácii |  
| `claude -r` | vyberie staršiu konverzáciu |  
| `claude --cloud "úloha"` | pošle úlohu do cloudu |  
| `claude --teleport` | stiahne cloudovú reláciu do terminálu |  

Príkazy vnútri relácie začínajú lomkou:  

| Príkaz | Čo urobí |  
|---|---|  
| `/help` | zoznam príkazov |  
| `/init` | vytvorí súbor `CLAUDE.md` s popisom projektu |  
| `/clear` | začne novú konverzáciu |  
| `/resume` | vráti sa k staršej konverzácii |  
| `/model` | zmení model |  
| `/compact` | zhrnie dlhú konverzáciu a uvoľní miesto |  
| `/desktop` | presunie reláciu do Claude Desktop |  
| `/exit` | ukončí Claude Code |  

Klávesová skratka `Shift+Tab` prepína **režimy povolení** (pozri  
časť 8.2), `Esc` preruší práve bežiaci krok.  

### 4.4 Terminál ako súčasť automatizácie

Terminál sa dá kombinovať s inými príkazmi a skriptami:  

```bash
# zhrnutie posledných riadkov logu
tail -200 app.log | claude -p "nájdi chyby a zhrň ich"

# kontrola zmenených súborov
git diff main --name-only | claude -p "skontroluj tieto súbory"
```

Rovnaký princíp používajú GitHub Actions a GitLab CI/CD: Claude  
skontroluje pull request alebo navrhne opravu automaticky.  

## 5. Claude Code v Claude Desktop

Claude Desktop je aplikácia pre Mac, Windows a Linux (beta, Ubuntu  
a Debian). Okrem chatu má kartu **Code**, ktorá je grafickým  
prostredím pre Claude Code. CLI netreba inštalovať zvlášť.  

### 5.1 Kde relácia beží

Pred prvou správou zvolíte prostredie:  

| Prostredie | Kde beží | Kedy ho použiť |  
|---|---|---|  
| Local | vo vašom počítači | bežná práca s lokálnym priečinkom |  
| Cloud | v cloude Anthropicu | dlhé úlohy, beží aj po zatvorení |  
| SSH | na vzdialenom serveri | práca na serveri alebo VM |  
| WSL | v Linuxe vo Windowse | linuxové nástroje na Windowse |  

### 5.2 Čo Desktop pridáva oproti terminálu

- **viac relácií naraz** – `Ctrl+N` (Mac `Cmd+N`), každá má vlastnú  
  históriu a priečinok; dajú sa zobraziť aj vedľa seba,  
- **worktree** – každá relácia môže pracovať v oddelenej kópii  
  repozitára, takže si navzájom neprepisujú súbory,  
- **grafický prehľad zmien** – po kliknutí na `+12 -1` vidíte rozdiely  
  po súboroch; k riadku pridáte komentár a Claude ho zapracuje,  
- **kontrola kódu** – `/code-review` vypíše nálezy podľa súborov,  
- **sledovanie pull requestu** – stav CI a voľba **Auto-fix**, keď  
  Claude sám opravuje padajúce testy a komentáre recenzentov,  
- **náhľad v prehliadači** – Claude spustí vývojový server, otvorí  
  stránku, urobí snímku obrazovky a overí, že zmena funguje,  
- **terminál v okne** – `` Ctrl+` `` otvorí terminál v priečinku relácie,  
- **naplánované úlohy** – opakovaná práca, napríklad ranná kontrola  
  pull requestov.  

> **Pozor:** Desktop vyžaduje platený plán. Pre worktree potrebujete  
> Git, pre pull requesty nainštalovaný a prihlásený GitHub CLI (`gh`).  

## 6. Claude Code na webe (claude.ai/code)

Webová verzia beží celá v cloude. Nič neinštalujete; Claude dostane  
vlastný virtuálny počítač, naklonuje repozitár z GitHubu a pracuje  
v ňom. Rovnaké relácie nájdete aj v mobilnej aplikácii Claude na  
karte **Code**.  

Postup:  

1. Otvorte claude.ai/code a prepojte účet GitHub.  
2. Vyberte repozitár a zadajte úlohu.  
3. Claude pracuje; okno môžete zavrieť, úloha beží ďalej.  
4. Skontrolujte zmeny na karte **Changes** a vytvorte pull request.  

Kedy je web najlepší:  

- dlhá úloha, ktorú chcete spustiť a vrátiť sa k nej neskôr,  
- viac nezávislých úloh naraz, každá vo vlastnej relácii,  
- práca na repozitári, ktorý nemáte v počítači,  
- zadanie úlohy z mobilu cestou.  

Prepojenie s terminálom:  

```bash
# pošli úlohu do cloudu a pracuj ďalej lokálne
claude --cloud "oprav chybu v prihlasovaní v src/auth/login.ts"

# neskôr si cloudovú reláciu stiahni do terminálu
claude --teleport
```

> **Pozor:** Cloud klonuje repozitár z GitHubu, nie z vášho disku.  
> Lokálne commity najprv odošlite príkazom `git push`. Repozitáre  
> z GitLabu či Bitbucketu sa dajú poslať ako balík, ale výsledok sa  
> do nich nedá automaticky vrátiť.  

> **Pozor:** Cloudový počítač má predvolene obmedzený prístup na  
> internet. Spotreba sa počíta do limitov vášho plánu; za samotný  
> virtuálny počítač sa neplatí zvlášť.  

## 7. Claude v Google Sheets

Claude v Google Sheets je súčasť doplnku **Claude for Google  
Workspace** (beta). Do Google Docs, Sheets a Slides pridá bočný  
panel, v ktorom Claude číta otvorený súbor a priamo ho upravuje.  
Nie je to Claude Code: nespúšťa príkazy ani nepracuje s Gitom,  
ale pre tabuľky je to najpohodlnejšia cesta.  

### 7.1 Inštalácia

1. V Google Workspace Marketplace nájdite doplnok **Claude**  
   a kliknite na **Install**. Jedna inštalácia platí pre Docs,  
   Sheets aj Slides.  
2. Otvorte tabuľku a zvoľte **Extensions > Claude > Open Claude**.  
3. Potvrďte povolenia, ktoré zobrazí Google.  
4. Prihláste sa účtom Claude a prípadne zapnite konektory.  

### 7.2 Čo Claude v tabuľke zvládne

- vysvetliť, ako počíta vzorec v bunke,  
- opraviť vzorec, napríklad `VLOOKUP`, ktorý vracia `#N/A`,  
- zjednotiť formáty dátumov v stĺpci,  
- postaviť model na novom hárku,  
- pridať graf alebo citlivostnú tabuľku.  

### 7.3 Obmedzenia

| Obmedzenie | Poznámka |  
|---|---|  
| plány | Pro, Max, Ultra, Team, Enterprise (beta) |  
| prehliadač | Chrome, Edge, Safari; nie Firefox |  
| dĺžka operácie | najviac asi 6 minút, panel nechajte otvorený |  
| súbory Excel | treba ich najprv previesť do formátu Google |  
| Connected Sheets | hárky napojené na BigQuery nečíta |  
| automatizácia | nevytvára spúšťače, menu ani plánované obnovy |  
| firemný účet | inštaláciu môže blokovať správca Workspace |  

### 7.4 Doplnok, konektor a starší „Claude for Sheets“

| Nástroj | Čo robí |  
|---|---|  
| Claude for Google Workspace | panel v otvorenom súbore, upravuje ho |  
| konektor Google Workspace | chat hľadá v Drive, Gmaile a Kalendári |  
| Claude for Sheets (starší) | funkcia `=CLAUDE()` v bunke, API kľúč |  

> **Pozor:** Starší doplnok Claude for Sheets používa váš API kľúč.  
> Ak tabuľku zdieľate, poplatky za volania ostatných idú na váš účet.  
> Na bežnú prácu použite nový doplnok s prihlásením účtom Claude.  

## 8. Základné pojmy Claude Code

### 8.1 CLAUDE.md – pamäť projektu

`CLAUDE.md` je obyčajný Markdown súbor v koreni projektu. Claude ho  
prečíta na začiatku každej relácie. Zapíšte doň, čo by ste povedali  
novému kolegovi: ako projekt spustiť, aké pravidlá dodržiavať, čomu  
sa vyhnúť. Prvú verziu vytvorí príkaz `/init`.  

```markdown
# Projekt: kurz AI v praxi

- každá kapitola je jeden súbor .md v slovenčine
- riadky najviac 80 znakov
- príklady musia fungovať bez programovania
- pred commitom skontroluj odkazy na iné kapitoly
```

### 8.2 Režimy povolení

| Režim | Čo Claude smie bez opýtania |  
|---|---|  
| Manual (predvolený) | nič; pýta sa pred úpravou aj príkazom |  
| Accept edits | upravovať súbory a bežné súborové príkazy |  
| Plan | len čítať a navrhnúť plán, nič nemení |  
| Auto | pracovať bez otázok, kroky kontroluje klasifikátor |  
| Bypass permissions | všetko; len v izolovanom kontajneri či VM |  

> **Tip:** Pri väčšej úlohe začnite v režime **Plan**. Prečítajte  
> si plán, schváľte ho a až potom prepnite na **Accept edits**.  

### 8.3 Ďalšie stavebné bloky

| Pojem | Na čo slúži | Kapitola |  
|---|---|---|  
| MCP konektory | prístup k Jira, Slacku, Google Drive, databázam | `mcp.md` |  
| skills | uložený postup ako príkaz, napr. `/review-pr` | `skills.md` |  
| subagenti | pomocníci, ktorí pracujú paralelne | `subagenti.md` |  
| hooks | príkaz po každej akcii, napr. formátovanie | – |  
| naplánované úlohy | opakovaná práca v cloude alebo lokálne | – |  

## 9. Ako prostredia spolupracujú

Relácia nie je viazaná na jedno miesto. Úlohu môžete začať v jednom  
prostredí a dokončiť v inom.  

```mermaid
flowchart LR
    T[Terminál] -->|/desktop| D[Claude Desktop]
    T -->|claude --cloud| W[Cloud<br>claude.ai/code]
    W -->|claude --teleport| T
    D -->|Continue in cloud| W
    W --> M[Mobilná<br>aplikácia]
    T -->|Remote Control| M
```

| Chcem… | Použijem |  
|---|---|  
| pokračovať v lokálnej relácii z mobilu | Remote Control |  
| spustiť úlohu v termináli, sledovať ju z mobilu | `claude --cloud` |  
| prezrieť zmeny z terminálu graficky | `/desktop` |  
| dokončiť cloudovú úlohu lokálne | `claude --teleport` |  
| poslať úlohu z firemného Slacku | `@Claude` (Team, Enterprise) |  

## 10. Alternatívy ku Claude Code

Claude Code nie je jediný agent harness. Väčšina nástrojov má  
podobný princíp (agentická slučka, nástroje, povolenia, MCP), líšia  
sa však modelmi, licenciou, cenou a mierou prispôsobenia.  

| Nástroj | Autor | Licencia | Modely | Rozhranie |  
|---|---|---|---|---|  
| Claude Code | Anthropic | uzavretý | Claude | CLI, app, web, IDE |  
| Codex (ChatGPT) | OpenAI | CLI otvorené | GPT | CLI, app, web, IDE |  
| OpenCode | komunita (SST) | open source | ľubovoľné | CLI, app (beta) |  
| DeepSeek Harness | DeepSeek | MIT | DeepSeek a iné | CLI, web, SDK |  
| Gemini CLI | Google | open source | Gemini | CLI |  
| GitHub Copilot | GitHub | uzavretý | viac modelov | IDE, CLI, GitHub |  

### 10.1 Codex (ChatGPT)

Codex je agent od OpenAI dostupný v ChatGPT. Má desktopovú  
aplikáciu pre macOS a Windows, CLI, rozšírenie do editora a cloudové  
úlohy; história relácií sa medzi nimi zdieľa. Používanie je súčasťou  
predplatného ChatGPT. Pre používateľov ChatGPT je to najbližšia  
obdoba Claude Code vrátane práce mimo kódu (dokumenty, tabuľky).  

### 10.2 OpenCode

OpenCode je open source agent pre terminál, k dispozícii je aj  
desktopová aplikácia (beta). Hlavný rozdiel oproti Claude Code: nie je  
viazaný na jedného poskytovateľa, takže môžete použiť Claude, modely  
OpenAI, Google aj lokálne modely. Má dva režimy podobné Claude Code:  
**build** (plný prístup) a **plan** (len čítanie a návrh).  

> **Pozor:** OpenCode s vlastným API kľúčom platíte podľa spotreby.  
> Pri väčšej práci si sledujte náklady u poskytovateľa modelu.  

### 10.3 DeepSeek Harness

DeepSeek Harness (skratka `dsh`) zverejnil DeepSeek v auguste 2026  
pod licenciou MIT. Jeho zásada znie „všetko je plugin“: vymeniť sa  
dá model, nástroje, ukladanie relácií, sandbox aj samotná agentická  
slučka. Používa sa cez webové rozhranie, bez rozhrania (headless)  
alebo cez Python SDK. Hodí sa pre tých, ktorí chcú harness skúmať  
a prispôsobovať, menej pre začiatočníkov.  

### 10.4 Ako vybrať

| Situácia | Vhodná voľba |  
|---|---|  
| začiatočník, chce grafické prostredie | Claude Desktop alebo Codex app |  
| firma už platí ChatGPT | Codex |  
| firma už platí Claude | Claude Code |  
| chcem si vyberať model alebo bežať lokálne | OpenCode |  
| chcem meniť samotný harness, výskum | DeepSeek Harness |  
| pracujem hlavne v editore a na GitHube | GitHub Copilot |  

> **Tip:** Na kurze sa oplatí dať rovnakú úlohu (napríklad príklad 2)  
> dvom harnessom s tým istým modelom. Rozdiely ukážu, ako veľmi  
> výsledok závisí od harnessu, nielen od modelu.  

## 11. Príklady od jednoduchých po zložité

### Príklad 1: spoznajte projekt

Prostredie: Desktop (Local) alebo terminál, ľubovoľný priečinok  
s projektom.  

> Vysvetli mi, čo robí tento projekt, z akých častí sa skladá  
> a kde začína program. Nič nemeň.  

Čo by ste mali dostať: krátky popis projektu, zoznam hlavných  
priečinkov a súbor, ktorým program začína. Žiadne zmeny.  

### Vyskúšajte

1. „Aké technológie projekt používa?“  
2. „Vytvor CLAUDE.md s pravidlami tohto projektu.“ (alebo `/init`)  
3. „Ktoré časti sú najzložitejšie a prečo?“  

### Príklad 2: upratanie priečinka

Prostredie: Desktop (Local), priečinok so súbormi na stiahnutie.  

> V tomto priečinku roztrieď súbory do podpriečinkov podľa typu  
> (dokumenty, obrázky, tabuľky, ostatné). Najprv mi ukáž plán,  
> nič nemaž.  

Čo by ste mali dostať: plán presunov v tabuľke. Po schválení Claude  
súbory presunie a vypíše, čo kam dal.  

### Vyskúšajte

1. „Premenuj fotky podľa dátumu vo formáte RRRR-MM-DD.“  
2. „Nájdi duplicitné súbory a len ich vypíš.“  
3. Prepnite na režim **Plan** a porovnajte, ako sa správanie zmení.  

### Príklad 3: malá webová stránka s náhľadom

Prostredie: Desktop (Local), prázdny priečinok.  

> Vytvor jednoduchú webovú stránku kaviarne „Pod lipou“: úvod,  
> menu, otváracie hodiny a kontakt. Spusti ju a ukáž mi náhľad.  

Čo by ste mali dostať: súbory `index.html` a `style.css` a náhľad  
stránky v paneli prehliadača priamo v Desktope.  

### Vyskúšajte

1. „Pridaj tmavý režim.“  
2. „Skontroluj, ako stránka vyzerá na mobile, a oprav, čo nesedí.“  
3. „Inicializuj Git repozitár a urob prvý commit.“  

### Príklad 4: oprava chyby a pull request

Prostredie: web (claude.ai/code) alebo terminál, repozitár na GitHube.  

> V repozitári padá test v súbore tests/test_vat.py. Zisti príčinu,  
> oprav ju, spusti všetky testy a priprav pull request s popisom.  

Čo by ste mali dostať: vysvetlenie príčiny, opravu, výpis úspešných  
testov a odkaz na pull request.  

### Vyskúšajte

1. Zatvorte okno prehliadača a vráťte sa o pár minút; úloha beží ďalej.  
2. V pull requeste zapnite **Auto-fix**.  
3. Stiahnite si reláciu do terminálu príkazom `claude --teleport`.  

### Príklad 5: oprava tabuľky v Google Sheets

Prostredie: Google Sheets s doplnkom Claude.  

> V stĺpci D mám dátumy v rôznych formátoch. Zjednoť ich na  
> DD.MM.RRRR a v stĺpci F oprav VLOOKUP, ktorý vracia #N/A.  

Čo by ste mali dostať: jednotné dátumy, opravené vzorce a krátke  
vysvetlenie, čo bolo zle.  

### Vyskúšajte

1. „Vysvetli mi vzorec v bunke H12 krok za krokom.“  
2. „Na novom hárku sprav súhrn podľa mesiacov a pridaj graf.“  
3. Porovnajte s tým istým zadaním v chate na claude.ai s nahraným  
   súborom .xlsx.  

## 12. Prompty na skúšku

### 12.1 Spoznanie projektu (terminál alebo Desktop)

1. Čo robí tento projekt? Odpovedz piatimi vetami.  
2. Nakresli Mermaid diagram priečinkov a hlavných súborov.  
3. Nájdi všetky miesta, kde sa pracuje s heslami alebo kľúčmi.  
4. Vypíš zoznam TODO komentárov v kóde podľa súborov.  

### 12.2 Súbory a dokumenty

5. Z týchto .md súborov vytvor jeden obsah s odkazmi.  
6. Skontroluj, či v kapitolách nie sú riadky dlhšie ako 80 znakov.  
7. Preveď všetky .csv súbory v priečinku do jedného Excelu.  
8. Premenuj obrázky tak, aby názov obsahoval dátum a poradie.  

### 12.3 Kód a Git

9. Napíš testy pre funkciu na výpočet DPH a spusti ich.  
10. Čo som zmenil od posledného commitu? Navrhni popis commitu.  
11. Vytvor vetvu feature/tmavy-rezim a pridaj tmavý režim.  
12. Skontroluj moje zmeny a navrhni zlepšenia.  

### 12.4 Cloud a web

13. Aktualizuj závislosti projektu a over, že testy prechádzajú.  
14. Doplň dokumentáciu k API v súbore README.md.  
15. Spusti tri úlohy naraz: testy, dokumentácia, oprava preklepov.  

### 12.5 Google Sheets

16. Odstráň duplicitné riadky podľa stĺpca E-mail.  
17. Pridaj stĺpec s DPH 23 % a súčtový riadok.  
18. Sprav kontingenčný prehľad predaja podľa regiónov.  

### 12.6 Pre rôzne profesie (Desktop, prostredie Local)

19. V priečinku sú faktúry v PDF. Vypíš do tabuľky dodávateľa,  
    dátum, sumu a splatnosť.  
20. Z týchto CSV exportov predaja sprav mesačný report s grafmi  
    ako dokument Word.  
21. Porovnaj zmluva_v1.docx a zmluva_v2.docx a vypíš všetky zmeny.  
22. Z poznámok v priečinku notes vytvor 10 testových otázok.  
23. Zmenši všetky fotky v priečinku na šírku 1600 px a ulož ich  
    ako JPG do podpriečinka web.  

## 13. Bezpečnosť

- Claude Code pracuje s vašimi súbormi; začnite v režime **Manual**  
  alebo **Plan** a zmeny si čítajte pred schválením,  
- **Bypass permissions** používajte len v izolovanom kontajneri či VM,  
- pracujte v Gite; každú zmenu potom ľahko vrátite,  
- nevkladajte heslá a API kľúče do `CLAUDE.md` ani do zadaní,  
- súbory `.env` a kľúče nedávajte do repozitára, ktorý ide do cloudu,  
- `CLAUDE.md` z cudzieho repozitára si najprv prečítajte; obsahuje  
  pokyny, ktoré Claude bude nasledovať,  
- MCP konektory pripájajte len tie, ktoré naozaj potrebujete,  
- doplnok v Google Sheets vidí otvorený súbor; citlivé tabuľky  
  otvárajte s rozmyslom,  
- pri **Auto-fix** Claude odpovedá na komentáre pod vaším účtom  
  GitHub; pozor na automatizácie spúšťané komentármi.  

## 14. Časté chyby

| Problém | Príčina | Riešenie |  
|---|---|---|  
| `claude` nenájdený | priečinok nie je v PATH | nový terminál, návod na PATH |  
| karta Code chýba | plán Free | plán Pro a vyšší |  
| `&&` nefunguje | príkaz pre CMD v PowerShelli | príkaz pre PowerShell |  
| cloud nevidí zmeny | commity nie sú na GitHube | `git push` pred `--cloud` |  
| `--teleport` nejde | prihlásenie API kľúčom | `claude auth login` |  
| teleport odmietne | neuložené zmeny | commit alebo `git stash` |  
| relácia „zabúda“ | dlhá konverzácia | `/compact` alebo `/clear` |  
| Claude sa stále pýta | režim Manual | `Shift+Tab` na Accept edits |  
| doplnok Sheets nejde | Firefox alebo správca | Chrome, Edge, Safari; správca |  
| Sheets neotvorí .xlsx | formát Excel | previesť do Google Sheets |  

## 15. Úlohy na precvičenie

1. Nainštalujte Claude Desktop a otvorte kartu **Code**.  
2. Nainštalujte Claude Code do terminálu a overte `claude --version`.  
3. V ľubovoľnom priečinku nechajte Claude vysvetliť jeho obsah.  
4. Príkazom `/init` vytvorte `CLAUDE.md` a doplňte dve vlastné pravidlá.  
5. Vyskúšajte všetky režimy povolení cez `Shift+Tab`.  
6. Spravte príklad 3 a pridajte k riadku v prehľade zmien komentár.  
7. Prepojte GitHub na claude.ai/code a spustite úlohu v cloude.  
8. Zatvorte prehliadač a stav úlohy skontrolujte v mobile.  
9. Stiahnite cloudovú reláciu do terminálu cez `claude --teleport`.  
10. Nainštalujte doplnok Claude do Google Sheets a spravte príklad 5.  
11. Jednu úlohu zadajte v chate, Desktope aj v Sheets a porovnajte.  

## 16. Zhrnutie

- **Claude Code** je agent, ktorý sám číta, upravuje a overuje súbory  
  a kód; chat na claude.ai radí a vytvára výstupy,  
- Claude Code **nie je len pre vývojárov**: pomôže každému, kto  
  pracuje s množstvom súborov, tabuliek a dokumentov,  
- **agent harness** je výbava okolo modelu (nástroje, povolenia,  
  pamäť, rozhranie); agent = model + harness,  
- **alternatívy** sú Codex (ChatGPT), OpenCode, DeepSeek Harness,  
  Gemini CLI a GitHub Copilot,  
- jeden motor beží v **termináli**, v **Claude Desktop**, na **webe**  
  a v editoroch VS Code a JetBrains,  
- **terminál** je najúplnejší a vhodný na automatizáciu,  
- **Desktop** pridáva grafický prehľad zmien, náhľad a paralelné  
  relácie; lokálne, v cloude, cez SSH alebo vo WSL,  
- **web** beží v cloude, pracuje s GitHubom a pokračuje aj po  
  zatvorení prehliadača; dostupný aj v mobile,  
- **Claude v Google Sheets** nie je Claude Code, ale panel priamo  
  v tabuľke na vzorce, čistenie dát a grafy,  
- Claude Code vyžaduje plán **Pro** alebo vyšší,  
- `CLAUDE.md` je pamäť projektu, **režimy povolení** určujú, čo Claude  
  smie bez opýtania,  
- relácie sa presúvajú medzi prostrediami: `--cloud`, `--teleport`,  
  `/desktop`, Remote Control.  

## 17. Slovníček

| Anglicky | Slovensky | Význam |  
|---|---|---|  
| agent | agent | AI, ktorá sama vykonáva kroky |  
| agentic loop | agentická slučka | cyklus preskúmaj – urob – over |  
| agent harness | harness agenta | výbava okolo modelu: nástroje, pravidlá |  
| open source | otvorený kód | zdrojový kód je verejne dostupný |  
| CLI | príkazový riadok | ovládanie programu písaním príkazov |  
| terminal | terminál | okno na zadávanie príkazov |  
| session | relácia | jedna konverzácia s Claude Code |  
| repository | repozitár | priečinok projektu pod Gitom |  
| commit | commit | uložený stav zmien v Gite |  
| pull request | pull request | návrh zmien na schválenie |  
| diff | rozdiel | prehľad pridaných a zmazaných riadkov |  
| worktree | pracovná kópia | oddelená kópia repozitára pre reláciu |  
| permission mode | režim povolení | čo Claude smie bez opýtania |  
| cloud session | cloudová relácia | relácia na serveri Anthropicu |  
| teleport | teleport | presun cloudovej relácie do terminálu |  
| add-on | doplnok | rozšírenie Google Workspace |  
| sidebar | bočný panel | panel s Claude vedľa dokumentu |  
| hook | hook | príkaz spustený pri akcii Claude |  

## Zdroje

- Claude Code – prehľad:  
  https://code.claude.com/docs/en/overview  
- Claude Code – rýchly štart:  
  https://code.claude.com/docs/en/quickstart  
- Claude Code v Claude Desktop:  
  https://code.claude.com/docs/en/desktop  
- Claude Code v cloude (web a mobil):  
  https://code.claude.com/docs/en/claude-code-on-the-web  
- Claude v Google Docs, Sheets a Slides:  
  https://support.claude.com/en/articles/16951679-use-claude-in-google-docs-sheets-and-slides  
- Claude for Google Workspace:  
  https://claude.com/claude-for-google-workspace  
- OpenAI Codex app:  
  https://openai.com/index/introducing-the-codex-app/  
- OpenCode:  
  https://github.com/anomalyco/opencode  
- DeepSeek Harness (The New Stack):  
  https://thenewstack.io/deepseek-harness-open-source-plugins/  
- Claude Academy (Claude Code 101):  
  https://academy.claude.com/
