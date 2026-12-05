# Pamäť agenta: čo si má pamätať medzi reláciami

*Verzia 1.1 · stav k decembru 2026. Nástroje sa menia rýchlo; pred  
nasadením si overte aktuálnu dokumentáciu.*  

## 1. Prečo pamäť

Každá relácia — jedno spustenie agenta a jeho konverzácia — začína  
s prázdnym kontextom. Agent nevie, že ste minulý týždeň triedili tie isté  
faktúry, že hotové prehľady ukladáte do priečinka `vystupy/` ani že sumy  
majú byť v eurách. Ak mu to nepoviete, znova háda alebo sa znova opýta.  

Predstavte si kolegu, ktorý si každý deň založí nový notes. Prvý deň mu  
vysvetlíte, kde sú podklady a aký formát chcete. Druhý deň to isté. Po  
týždni máte dosť. Rovnako sa správa agent bez pamäte: je šikovný, ale  
začína od nuly.  

Pamäť je preto tretia vrstva práce s agentom:  

- **zadanie** hovorí, čo chcete teraz,  
- **nástroje** dávajú agentovi schopnosť konať (čítať, hľadať, ukladať),  
- **pamäť** uchová to, čo platí aj nabudúce.  

> **Jednoducho povedané:** zadanie je poznámka na lístočku, pamäť je  
> zošit, ktorý zostane na stole.  

V tomto texte pracujeme hlavne s **Claude** — s aplikáciou Claude  
a s Claude Code. Ako druhú možnosť uvádzame **OpenCode**, otvorený  
nástroj, ktorý funguje s rôznymi modelmi. Princípy sú v oboch rovnaké.  

## 2. Ako pamäť funguje

Model má dve miesta, kde môže niečo „vedieť“. Prvé je **kontextové  
okno**: všetko, čo vidí v tejto chvíli — zadanie, história konverzácie,  
obsah otvorených súborov a načítané pokyny. Je veľké, ale konečné a každý  
token (najmenšia jednotka textu) v ňom stojí peniaze aj pozornosť.  

Druhé je **trvalá pamäť**: súbory a databázy mimo modelu. Do kontextu sa  
dostanú len vtedy, keď ich aplikácia načíta alebo keď si ich agent  
vyžiada. To je celý princíp: držať pri sebe málo a zvyšok mať po ruke.  

```mermaid
flowchart LR
    subgraph praca["Pracovná pamäť"]
        K["Kontextové okno<br/>zadanie, história, súbory"]
    end
    subgraph trvala["Trvalá pamäť"]
        P["Pokyny<br/>CLAUDE.md, AGENTS.md"]
        Z["Poznámky agenta<br/>automatická pamäť"]
        B["Znalosti<br/>dokumenty, Projekty, MCP"]
    end
    P --> K
    Z --> K
    B -. na požiadanie .-> K
    K -. po skončení .-> Z
```

Keď kontext presýtia dlhé dokumenty, výsledky vyhľadávania a história,  
kvalita odpovedí klesá. Tomu sa hovorí **degradácia kontextu** (context  
rot): model má pred sebou priveľa textu a prestáva rozlišovať podstatné.  
Prvým liekom je pamäť mimo kontextu, druhým kompakcia — o oboch píše  
[context.md](context.md).  

## 3. Druhy pamäte

Pamäť nie je jedna vec. Líši sa podľa toho, kto ju píše, ako dlho platí  
a či sa načíta vždy alebo len na požiadanie.  

| Druh | Kto píše | Príklad |  
| --- | --- | --- |  
| Pokyny | vy a tím | `CLAUDE.md`, `AGENTS.md` |  
| Poznámky | agent | `MEMORY.md`, pamäť aplikácie Claude |  
| Znalosti | vy alebo systém | zmluvy, cenníky, smernice v PDF |  
| História | aplikácia | konverzácia |  

**Pokyny** sú fakty a pravidlá, ktoré majú platiť pri každej úlohe:  
štruktúra priečinkov, názvy súborov, štýl textov, hranice. Píšete ich  
vy do obyčajného textového súboru (Markdown), ktorý agent načíta na  
začiatku relácie. Podrobne ich opisuje [subor-agents.md](subor-agents.md).  

**Poznámky** sú to, čo si agent zapíše sám: vaše opravy, preferencie,  
rozhodnutia, na ktoré prišiel. Nemusíte ich písať, ale mali by ste ich  
čítať — nesprávna poznámka sa inak šíri ďalej.  

**Znalosti** sú dokumenty, tabuľky a databázy, v ktorých agent hľadá  
odpoveď. Nezmestia sa do pokynov, preto sa načítavajú až vtedy, keď ich  
úloha potrebuje — zo súborov v priečinku, zo súborov v Projekte aplikácie  
Claude alebo cez MCP (protokol na pripojenie externých nástrojov a dát,  
napríklad Google Drive). Tomuto postupu sa hovorí **RAG** (retrieval-  
augmented generation, doplnenie odpovede vyhľadaním).  

Je tu ešte **história** relácie: celá konverzácia, ktorú aplikácia drží  
a posiela modelu. Po zatvorení okna zmizne alebo sa uloží len na  
pokračovanie, preto sa na ňu nepozerajte ako na pamäť.  

## 4. Čo kam patrí

Najčastejšia chyba nie je chýbajúca pamäť, ale pamäť na nesprávnom  
mieste. Rozhodujte sa podľa dvoch otázok: platí to pri každej úlohe,  
alebo len pri niektorej? A potrebuje to vidieť tím, alebo len vy?  

| Čo | Kde | Prečo |  
| --- | --- | --- |  
| priečinky, názvy súborov | projektový súbor | platí pre celý tím |  
| jazyk a štýl odpovedí | používateľský súbor | len pre mňa, všade |  
| osobné cesty a výnimky | lokálny súbor | nezdieľa sa |  
| postup na jednu úlohu | skill | načíta sa až pri použití |  
| archív zmlúv, manuál | znalosti | nezmestí sa do pokynov |  
| jednorazová požiadavka | zadanie v chate | netreba si ju pamätať |  

> **Tip:** ak tú istú vetu píšete do chatu tretí raz, patrí do pamäte.  
> Ak ju použijete raz za mesiac, patrí do skillu.  

Rozdiel je v tom, kedy sa text načíta: pokyn pri každej relácii, postup  
až pri použití. Skill je uložený postup so svojimi pomocnými súbormi,  
napríklad „mesačná uzávierka faktúr“ alebo „zápisnica z porady podľa  
šablóny“. Ukladanie postupov opisuje [prikazy.md](prikazy.md).  

## 5. Nastavenie a prvé overenie

Každý nástroj má vlastné názvy súborov, ale princíp je rovnaký: projektový  
súbor pre tím, používateľský pre vás, lokálny pre výnimky.  

| Nástroj | Súbor alebo miesto | Platnosť |  
| --- | --- | --- |  
| Claude Code | `CLAUDE.md` alebo `.claude/CLAUDE.md` | priečinok |  
| Claude Code | `~/.claude/CLAUDE.md` | všetky priečinky |  
| Claude Code | `CLAUDE.local.md` | priečinok, len vy |  
| Claude Code | `.claude/rules/*.md` | vybrané súbory |  
| OpenCode | `AGENTS.md` | priečinok |  
| OpenCode | `~/.config/opencode/AGENTS.md` | všetky priečinky |  
| aplikácia Claude | pokyny a súbory Projektu | jeden Projekt |  
| aplikácia Claude | pamäť z konverzácií | všetky chaty |  

Claude Code a OpenCode si rozumejú. Claude Code načíta `AGENTS.md`, ak  
v priečinku nie je `CLAUDE.md` (verzia 2.1.277 a novšia). OpenCode naopak  
číta `CLAUDE.md` tam, kde chýba `AGENTS.md`, a bez globálneho súboru  
použije `~/.claude/CLAUDE.md`. Ak pracujete s oboma, stačí jeden súbor  
`AGENTS.md`. Keď potrebujete aj `CLAUDE.md`, napíšte doň riadok  
`@AGENTS.md` — Claude Code tak načíta obsah oboch.  

**Aplikácia Claude** (web, desktop, mobil) pracuje s pamäťou inak.  
Pamäť z konverzácií zapnete v Nastaveniach; Claude si potom sám zapisuje,  
čo je dôležité, a vy si to môžete pozrieť alebo upraviť. **Projekt**  
zoskupí chaty k jednej téme: má vlastné pokyny, nahraté súbory so  
znalosťami a môže mať pamäť oddelenú od ostatných chatov.  

Ako overiť, čo agent naozaj vidí:  

- **Claude Code:** príkaz `/context all` vypíše načítané súbory  
  v časti *Memory files*. Príkaz `/memory` ich otvorí na úpravu  
  a zapne alebo vypne automatickú pamäť. Príkaz `/init` pripraví prvú  
  verziu `CLAUDE.md`.  
- **OpenCode:** stačí, keď súbor leží v priečinku projektu alebo  
  v globálnom priečinku. Prvú verziu `AGENTS.md` pripraví `/init`.  
- **Všade:** položte otázku „Aké pokyny máš pre tento priečinok?  
  Vypíš ich v bodoch.“ Ak odpoveď nesedí, súbor sa nenačítal.  

> **Pozor:** samotné načítanie súboru ešte nič nevykoná. Pokyny sú  
> kontext, nie pravidlo vynútené systémom. Ak niečo nesmie nastať  
> (napríklad mazanie súborov), nastavte to v oprávneniach nástroja,  
> nie len v texte.  

## 6. Príklady

### 6.1 Projektová pamäť

Súbor `CLAUDE.md` (alebo `AGENTS.md`) v priečinku, kde agent pracuje  
s dokumentmi. Je krátky, konkrétny a obsahuje len to, čo agent zo  
súborov sám neodvodí.  

```markdown
# Priečinok: faktúry a zmluvy

## Štruktúra
- `podklady/` – prijaté faktúry a zmluvy v PDF, needituj ich
- `vystupy/` – hotové prehľady, tabuľky a listy
- `archiv/` – uzavreté mesiace, len na čítanie

## Pravidlá
- Píš po slovensky, vecne a stručne.
- Pôvodné súbory neprepisuj; zmenu ulož ako novú verziu.
- Názvy súborov: `RRRR-MM-DD_typ_firma`, bez diakritiky.
- Sumy uvádzaj v eurách, zaokrúhlené na centy.
- Pri hľadaní vždy uveď súbor a stranu, odkiaľ údaj pochádza.
- Pred hromadným premenovaním alebo presunom sa najprv opýtaj.
```

### Vyskúšajte

1. Vytvorte priečinok s týmto súborom a vložte doň niekoľko PDF,  
2. spustite agenta a spýtajte sa, kam má uložiť nový prehľad,  
3. požiadajte ho o sumu z jednej zmluvy a overte, že uvedie súbor  
   a stranu,  
4. zmeňte pravidlo o názvoch súborov a overte, že ho agent použije.  

### 6.2 Osobná pamäť a výnimky

Používateľský súbor `~/.claude/CLAUDE.md` platí vo všetkých priečinkoch.  
Patria doň preferencie, ktoré nechcete opakovať:  

```markdown
- Odpovedaj po slovensky a stručne.
- Dátumy píš v tvare 5. 12. 2026.
- Tabuľky ukladaj ako .xlsx, dlhšie texty ako .docx.
- Pred zmazaním alebo presunom súborov mi ukáž ich zoznam.
```

V OpenCode má rovnakú úlohu `~/.config/opencode/AGENTS.md`. V aplikácii  
Claude stačí napísať „zapamätaj si, že…“ alebo preferenciu zapísať do  
nastavení.  

Súbor `CLAUDE.local.md` je naopak osobný len pre jeden priečinok  
v Claude Code. Patria doň veci ako vlastný priečinok so skenmi alebo  
ukážkové dáta na skúšanie:  

```markdown
- Moje naskenované doklady sú v `~/Dokumenty/skeny/`.
- Na skúšanie používaj súbory v `podklady/ukazky/`.
```

Ak priečinok zdieľate cez git, pridajte `CLAUDE.local.md` do súboru  
`.gitignore`, aby sa nedostal ku kolegom. Pozor na zdieľané disky  
(OneDrive, Google Drive): tie súbor synchronizujú všetkým, takže osobné  
veci tam radšej dajte do používateľského súboru.  

### Vyskúšajte

1. Pridajte do používateľského súboru jednu vetu o formáte dátumu,  
2. overte ju v dvoch rôznych priečinkoch,  
3. pridajte do lokálneho súboru riadok a overte, že ho agent pozná,  
   ale kolega v zdieľanom priečinku nie.  

### 6.3 Poznámky, ktoré si agent píše sám

Claude Code má **automatickú pamäť**: počas práce si zapisuje poznámky do  
vlastného priečinka priradeného projektu. Zapisuje štyri druhy poznámok:  
kto ste (`user`), vaše opravy (`feedback`), rozhodnutia a termíny  
(`project`) a kde hľadať informácie mimo priečinka (`reference`).  

```text
~/.claude/projects/<projekt>/memory/
├── MEMORY.md
├── user_rola.md
├── feedback_vystupy.md
└── reference_cennik.md
```

Index `MEMORY.md` drží jeden riadok na poznámku, detail je v samostatnom  
súbore. Na začiatku relácie sa načíta prvých 200 riadkov indexu alebo  
25 kB; jednotlivé poznámky si agent dočíta podľa potreby.  

```markdown
- [user] Účtovníčka, sumy chce v eurách. (user_rola.md)
- [feedback] Prehľady patria do vystupy/, nie do podklady/.
  (feedback_vystupy.md)
- [reference] Cenník dodávateľov je na zdieľanom disku.
  (reference_cennik.md)
```

Poznámku pridáte aj priamo: „Zapamätaj si, že faktúry od firmy X chodia  
vždy s DPH.“ Automatická pamäť je uložená len na tomto počítači. Do  
nového počítača ani do cloudu sa neprenesie.  

Aplikácia Claude si poznámky drží vo svojej pamäti a funguje na všetkých  
zariadeniach. Ak váš nástroj automatickú pamäť nemá, požiadajte agenta,  
aby dôležité rozhodnutie dopísal do `AGENTS.md`.  

### Vyskúšajte

1. Otvorte `/memory` a pozrite si, čo agent zapísal,  
2. jednu poznámku upravte a overte, že ju agent použije,  
3. poznámku, ktorá už neplatí, zmažte a vysvetlite prečo.  

## 7. Praktický projekt: pamäť pre tím

Cieľ: nová relácia alebo nový kolega má po prečítaní súborov dosť  
kontextu na to, aby mohol pracovať bez vypytovania.  

1. **Zozbierajte opakovania.** Prejdite posledné relácie a vypíšte vety,  
   ktoré ste písali viackrát. Zvyčajne ide o priečinky, názvy súborov,  
   štýl a hranice.  
2. **Napíšte projektový súbor.** Začnite pod 60 riadkami: prehľad,  
   štruktúra priečinkov, tri až päť pravidiel.  
3. **Oddeľte osobné.** Preferencie a vlastné cesty presuňte do  
   používateľského alebo lokálneho súboru.  
4. **Overte v novej relácii.** Otvorte novú reláciu, v Claude Code  
   spustite `/context all` a položte otázku, na ktorú poznáte odpoveď.  
5. **Uložte s históriou.** Projektový súbor majte v gite alebo na disku  
   s históriou verzií, aby bolo vidieť, kto a kedy pravidlo zmenil.  
6. **Naplánujte kontrolu.** Raz za mesiac prejdite pravidlá a zmažte tie,  
   ktoré už neplatia. V Claude Code pomôže `/doctor prompt-audit`  
   (verzia 2.1.283 a novšia): nájde zastarané a protichodné pokyny.  

Výsledná štruktúra môže vyzerať takto:  

```text
kancelaria/
├── CLAUDE.md              (alebo AGENTS.md pre OpenCode)
├── CLAUDE.local.md        (len vy, nezdieľa sa)
├── .claude/
│   ├── rules/
│   │   └── zmluvy.md
│   └── skills/
│       └── mesacna-uzavierka/
├── podklady/
├── vystupy/
└── archiv/
```

Podpriečinky môžu mať vlastné `CLAUDE.md`. Priečinok `.claude/rules/`  
drží pravidlá, ktoré sa načítajú len pri práci s vybranými súbormi.  
Agent tak dostane kontext bližšie k miestu, kde pracuje. Súbor  
`zmluvy.md` platí len pre zmluvy:  

```markdown
---
paths:
  - "podklady/zmluvy/**"
---
- Pri zmluve vždy vypíš strany, predmet, sumu a dátum ukončenia.
- Ak je výpovedná lehota kratšia ako tri mesiace, zvýrazni ju.
```

## 8. Automatizácia: keď pamäť riadi aplikácia

Pri dlhých úlohách — spracovanie stoviek dokumentov, rozsiahle  
vyhľadávanie — sa pamäť nedá udržať ručne. Aplikácie preto používajú  
niekoľko techník, ktoré dopĺňajú trvalé súbory:  

| Technika | Čo rieši |  
| --- | --- |  
| kompakcia | skráti históriu tej istej relácie |  
| sumarizácia | zhrnie staré správy do odstavca |  
| odkladanie | veľký výstup uloží mimo kontextu |  
| subagent | prácu presunie do vlastného okna |  
| nástroj pamäte | zápis a čítanie poznámok cez API |  

**Kompakcia** je v Claude Code aj v OpenCode príkaz `/compact`: aplikácia  
zhrnie konverzáciu a pokyny ponechá. Hlavný `CLAUDE.md` si Claude Code po  
kompakcii načíta znova, ale pokyn daný len v chate sa môže stratiť.  

**Odkladanie** (offloading) uloží veľký výsledok — napríklad text zo  
100-stranového PDF — do súboru a modelu dá len ukážku. Keď potrebuje  
viac, prečíta si zvyšok.  

**Subagent** dostane vlastný kontext a rodičovi vráti len záver.  
Napríklad prejde 50 zmlúv a vráti jednu tabuľku s termínmi; hlavná  
relácia tak zostane čistá.  

**Nástroj pamäte** je určený pre vývojárov, ktorí stavajú vlastné  
aplikácie cez API (programové volanie modelu). Model si v ňom sám  
zakladá a číta súbory s poznámkami a vy rozhodujete, kde ležia a kto  
k nim má prístup.  

> **Tip:** pamäť má byť malá a presná. Každý riadok sa načíta pri  
> každej relácii, preto sa dlhý zoznam nevypláca.  

## 9. Bezpečnosť

Pamäť je súbor, ktorý agent číta a niekedy aj píše. Z toho vyplývajú  
riziká, ktoré sa netýkajú modelu, ale procesu okolo neho.  

- **Žiadne tajomstvá.** Heslá, PIN kódy, prístupové kľúče a čísla kariet  
  nepatria do `CLAUDE.md`, `AGENTS.md` ani do poznámok.  
- **Osobné údaje zvážte.** Mená klientov, rodné čísla, adresy  
  a zdravotné údaje nepatria do súboru, ktorý sa zdieľa.  
- **Cudzí text je podozrivý.** Webová stránka, e-mail alebo PDF od  
  neznámeho odosielateľa môže obsahovať skrytý pokyn. Ak ho agent uloží  
  do pamäte, bude ho poslúchať aj nabudúce. Preto pamäť čítajte  
  a čistite.  
- **Pamäť nie je oprávnenie.** Zápis „smieš mazať“ v Markdown súbore  
  neznamená, že to aplikácia dovolí. Hranice nastavte v nastaveniach  
  oprávnení.  
- **Zdieľajte vedome.** Projektový súbor vidia všetci, kto majú prístup  
  k priečinku. Pred zdieľaním si zmeny prečítajte.  
- **Majte záložnú kópiu.** Zmazaná pamäť sa nedá vrátiť; dôležité  
  pokyny držte v gite alebo na disku s históriou verzií.  

> **Pozor:** útočník, ktorý ovplyvní obsah pamäte, ovplyvní všetky  
> budúce relácie. Podozrivý záznam vymažte, nie len obíďte.  

## 10. Časté chyby

| Problém | Príčina | Riešenie |  
| --- | --- | --- |  
| pravidlo sa ignoruje | konflikt alebo dlhý súbor | skráťte a zjednoťte |  
| pamäť sa nenačíta | zlý názov alebo priečinok | overte `/context all` |  
| `AGENTS.md` sa nečíta | vedľa je `CLAUDE.md` | doň dajte `@AGENTS.md` |  
| agent má staré údaje | pamäť nikto neupravuje | mesačná kontrola |  
| tajomstvo uniklo | zápis priamo do pamäte | zmeňte heslo, zmažte |  
| osobné veci u kolegov | zdieľaný priečinok | používateľský súbor |  
| pamäť nafúkne | zapisuje sa každá maličkosť | len to, čo sa opakuje |  
| cudzí text v pamäti | skrytý pokyn z dokumentu | čítajte a mažte |  
| pokyn po `/compact` zmizol | bol len v chate | zapíšte ho do súboru |  
| nový počítač nič nevie | automatická pamäť je lokálna | pokyny v súbore |  

## 11. Úlohy na precvičenie

1. Vypíšte tri vety, ktoré ste agentovi povedali viackrát,  
2. z nich napíšte projektový súbor do 40 riadkov,  
3. overte ho v novej relácii otázkou, ktorej odpoveď poznáte,  
4. rozdeľte pravidlá na tímové a osobné,  
5. pridajte pravidlo len pre jeden podpriečinok (napríklad zmluvy),  
6. nájdite jednu poznámku, ktorá už neplatí, a odstráňte ju,  
7. ten istý priečinok otvorte v Claude Code aj v OpenCode a porovnajte,  
   či oba dodržia rovnaké pravidlá.  

## 12. Zhrnutie

- **Kontextové okno** je pracovná pamäť; **trvalá pamäť** žije v súboroch  
  a databázach mimo modelu.  
- **Pokyny** píše človek, **poznámky** agent, **znalosti** vznikajú  
  z dokumentov.  
- Claude Code číta `CLAUDE.md`, OpenCode `AGENTS.md`; jeden súbor môže  
  slúžiť obom.  
- Projektový súbor sa zdieľa, osobný nie.  
- **Automatická pamäť** je pohodlná, ale treba ju čítať a čistiť.  
- **Kompakcia**, **odkladanie** a **subagenti** chránia kontext pri  
  dlhých úlohách.  
- V pamäti nikdy nie sú tajomstvá a cudzí text sa kontroluje.  

## 13. Slovníček

| Anglicky | Slovensky | Význam |  
| --- | --- | --- |  
| memory | pamäť | informácie mimo kontextu |  
| context window | kontextové okno | časť, ktorú model vidí |  
| context rot | degradácia kontextu | presýtenie zhorší odpovede |  
| compaction | kompakcia | zhrnutie histórie relácie |  
| offloading | odkladanie | veľký výstup sa uloží mimo |  
| retrieval | vyhľadanie | načítanie relevantných častí |  
| RAG | doplnenie vyhľadaním | hľadanie v dokumentoch |  
| auto memory | automatická pamäť | poznámky agenta o projekte |  
| skill | skill, postup | uložený postup na jednu úlohu |  
| memory tool | nástroj pamäte | poznámky modelu cez API |  
| prompt injection | vložený pokyn | cudzí text ovláda agenta |  

## Zdroje

- Claude Code – How Claude remembers your project:  
  code.claude.com/docs/en/memory  
- Anthropic – Memory tool:  
  platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool  
- OpenCode – Rules: opencode.ai/docs/rules  
- AGENTS.md – otvorený štandard: agents.md
