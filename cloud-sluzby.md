# Cloudové služby: čo sú, odkiaľ prišli a ako ich využiť

*Verzia 1.0 · stav k decembru 2026. Ceny a kapacity sa menia; pred  
nákupom si overte aktuálnu ponuku.*  

## 1. Čo je cloud

**Cloud** (oblak) znamená, že vaše súbory, programy alebo výpočty  
nebežia vo vašom počítači, ale na serveroch poskytovateľa v dátovom  
centre. K nim pristupujete cez internet – z prehliadača, aplikácie  
alebo mobilu, odkiaľkoľvek a z akéhokoľvek zariadenia.  

> **Jednoducho povedané:** Cloud je „počítač niekoho iného“, ktorý  
> si prenajímate. Nemusíte sa starať o disky, zálohy ani aktualizácie;  
> platíte za to, čo použijete.  

```mermaid
flowchart LR
    A[Počítač] --> I((Internet))
    B[Mobil] --> I
    C[Tablet] --> I
    I --> D[Dátové centrum<br>poskytovateľa]
    D --> E[Úložisko<br>súbory, fotky]
    D --> F[Aplikácie<br>e-mail, dokumenty]
    D --> G[Výpočty<br>servery, AI modely]
```

### 1.1 Tri úrovne cloudových služieb

| Model | Čo dostanete | Pre koho |  
|---|---|---|  
| SaaS (softvér ako služba) | hotovú aplikáciu | bežní používatelia |  
| PaaS (platforma ako služba) | prostredie na vlastné aplikácie | vývojári |  
| IaaS (infraštruktúra ako služba) | servery, disky, siete | IT správcovia |  

| Model | Príklady |  
|---|---|  
| SaaS | Gmail, Google Drive, OneDrive, Microsoft 365, Claude |  
| PaaS | Google App Engine, Azure App Service, Heroku |  
| IaaS | AWS EC2, Azure Virtual Machines, Google Compute Engine |  

> **Tip:** Na prirovnanie poslúži pizza. IaaS je kuchyňa na prenájom,  
> PaaS sú pripravené suroviny, SaaS je pizza doručená až domov.  

### 1.2 Výhody a nevýhody

| Výhody | Nevýhody |  
|---|---|  
| prístup odkiaľkoľvek, z každého zariadenia | bez internetu nefunguje všetko |  
| automatické zálohy a história verzií | dáta sú u tretej strany |  
| jednoduché zdieľanie a spolupráca | predplatné sa platí stále |  
| žiadna starosť o hardvér | závislosť od jedného poskytovateľa |  
| výkon podľa potreby, aj na krátky čas | pri chybnom zdieľaní hrozí únik dát |  

## 2. História v skratke

Myšlienka „počítania ako verejnej služby“, podobne ako elektriny  
alebo vody, je stará už od 60. rokov 20. storočia. Prakticky sa však  
cloud rozšíril až s rýchlym internetom.  

| Rok | Udalosť |  
|---|---|  
| 1960s | myšlienka zdieľaného počítania ako služby (J. McCarthy) |  
| 1999 | Salesforce ponúka firemný softvér cez prehliadač |  
| 2004 | Gmail prináša 1 GB pošty zadarmo |  
| 2006 | Amazon spúšťa AWS (úložisko S3, servery EC2) |  
| 2006 | Google Docs a Sheets – kancelária v prehliadači |  
| 2007 | Microsoft spúšťa Windows Live SkyDrive |  
| 2008 | Dropbox popularizuje synchronizovaný priečinok |  
| 2010 | Microsoft Azure |  
| 2011 | Office 365 (dnes Microsoft 365) a Apple iCloud |  
| 2012 | Google Drive nahrádza a rozširuje Google Docs |  
| 2014 | SkyDrive sa premenúva na OneDrive |  
| 2020 | pandémia: práca na diaľku stojí na cloude |  
| 2023+ | AI služby ako ChatGPT, Claude, Gemini bežia v cloude |  

```mermaid
timeline
    title Cloud v čase
    2006 : AWS : Google Docs
    2007 : SkyDrive
    2008 : Dropbox
    2010 : Azure
    2012 : Google Drive
    2014 : OneDrive
    2023 : AI asistenti v cloude
```

## 3. Využitie cloudu v praxi

- **úložisko a záloha** – dokumenty a fotky sú v bezpečí, aj keď sa  
  pokazí alebo stratí počítač či mobil,  
- **synchronizácia** – ten istý súbor máte v počítači, mobile aj na  
  webe vždy v aktuálnej verzii,  
- **spolupráca** – viac ľudí upravuje ten istý dokument naraz,  
- **zdieľanie** – namiesto prílohy v e-maile pošlete odkaz,  
- **kancelária v prehliadači** – dokumenty, tabuľky, prezentácie  
  bez inštalácie,  
- **e-mail a kalendár** – Gmail, Outlook, zdieľané kalendáre tímu,  
- **videohovory** – Google Meet, Microsoft Teams, Zoom,  
- **firemné systémy** – účtovníctvo, CRM, fakturácia ako služba,  
- **weby a aplikácie** – hosting bez vlastného servera,  
- **umelá inteligencia** – modely ako Claude bežia v obrovských  
  dátových centrách, nie vo vašom počítači.  

## 4. Google Drive

Google Drive je cloudové úložisko od Google, spustené v apríli 2012.  
Je jadrom balíka Google Workspace a priamo v ňom vytvárate a upravujete  
Google Dokumenty, Tabuľky a Prezentácie.  

### 4.1 Kapacita

Každý účet Google má zadarmo až 15 GB. Tento priestor zdieľajú  
**Google Drive, Gmail a Google Fotky** spolu.  

| Plán | Úložisko | Poznámka |  
|---|---|---|  
| zadarmo | 15 GB | spolu pre Drive, Gmail a Fotky |  
| Google One | od 100 GB | priestor možno zdieľať s rodinou |  
| Google AI plány | od stoviek GB po TB | spolu s AI Gemini |  
| Google Workspace | podľa firemného plánu | pre firmy a školy |  

### 4.2 Hlavné funkcie

- Google Dokumenty, Tabuľky, Prezentácie a Formuláre priamo v Drive,  
- spoločná úprava v reálnom čase a komentáre,  
- zdieľanie s úrovňami **Viewer**, **Commenter** a **Editor**,  
- história verzií – návrat k staršej podobe dokumentu,  
- aplikácia **Drive pre počítač** synchronizuje priečinky,  
- vyhľadávanie aj v texte naskenovaných PDF a obrázkov,  
- zdieľané disky (Shared drives) pre tímy vo Workspace,  
- AI asistent Gemini zabudovaný v aplikáciách Google.  

### 4.3 Kedy zvoliť Google Drive

- používate Gmail, Android alebo Chromebook,  
- pracujete najmä v prehliadači,  
- dôležitá je spoločná práca na dokumentoch v reálnom čase,  
- chcete viac miesta zadarmo.  

## 5. Microsoft OneDrive

OneDrive je cloudové úložisko od Microsoftu. Vznikol v roku 2007 ako  
Windows Live SkyDrive a v roku 2014 bol premenovaný na OneDrive. Je  
zabudovaný priamo vo Windowse a prepojený s Wordom, Excelom  
a PowerPointom.  

### 5.1 Kapacita

| Plán | Úložisko | Poznámka |  
|---|---|---|  
| zadarmo | 5 GB | pre OneDrive aj prílohy Outlook.com |  
| Microsoft 365 Basic | 100 GB | bez desktopových aplikácií Office |  
| Microsoft 365 Personal | 1 TB | Word, Excel, PowerPoint, Outlook |  
| Microsoft 365 Family | do 6 TB | 1 TB pre každého zo 6 ľudí |  
| Microsoft 365 Business | od 1 TB na osobu | s SharePointom a Teams |  

Pošta Outlook.com má navyše vlastných 15 GB zadarmo.  

### 5.2 Hlavné funkcie

- priečinok OneDrive priamo v Prieskumníkovi Windows,  
- záloha priečinkov Plocha, Dokumenty a Obrázky,  
- **súbory na požiadanie** – súbor sa stiahne až pri otvorení,  
- spoločná úprava dokumentov Office cez web aj desktop,  
- história verzií a ochrana pred ransomvérom (v Microsoft 365),  
- **Osobný trezor** (Personal Vault) na najcitlivejšie súbory,  
- vo firmách prepojenie so SharePointom a Teams,  
- AI asistent Copilot v aplikáciách Microsoft 365.  

### 5.3 Kedy zvoliť OneDrive

- pracujete vo Windowse a s Wordom či Excelom,  
- firma používa Microsoft 365, Teams a SharePoint,  
- potrebujete veľa miesta spolu s balíkom Office.  

## 6. Porovnanie Google Drive a OneDrive

| Vlastnosť | Google Drive | OneDrive |  
|---|---|---|  
| vznik | 2012 | 2007 (SkyDrive), 2014 premenovanie |  
| zadarmo | 15 GB (s Gmailom a Fotkami) | 5 GB (s prílohami Outlooku) |  
| kancelária | Dokumenty, Tabuľky, Prezentácie | Word, Excel, PowerPoint |  
| silná stránka | spolupráca v prehliadači | integrácia s Windows a Office |  
| aplikácia v PC | Drive pre počítač | zabudovaný vo Windowse |  
| firemná verzia | Google Workspace | Microsoft 365, SharePoint |  
| AI asistent | Gemini | Copilot |  
| konektor v Claude | áno | áno (Microsoft 365) |  

Ďalšie známe úložiská: **Dropbox**, **Apple iCloud Drive**, **Box**,  
**pCloud** alebo európske **Proton Drive**.  

## 7. Claude beží v cloude

Keď píšete Claude, váš počítač model nespúšťa. Správa odíde cez  
internet do dátového centra, kde model beží na špecializovaných  
čipoch, a odpoveď sa vráti späť. Rovnako je to pri ChatGPT či Gemini.  

### 7.1 Na čom Claude beží

Anthropic trénuje a prevádzkuje Claude na viacerých typoch čipov:  
AWS Trainium (Amazon), Google TPU a grafických kartách NVIDIA.  
Hlavným cloudovým partnerom je Amazon Web Services. Firmy môžu Claude  
používať aj priamo cez tri najväčšie cloudy:  

| Cloud | Služba s Claude |  
|---|---|  
| Amazon Web Services | Amazon Bedrock |  
| Google Cloud | Vertex AI (Agent Platform) |  
| Microsoft Azure | Microsoft Foundry |  

### 7.2 Čo z Claude beží v cloude

| Funkcia | Čo sa deje v cloude |  
|---|---|  
| chat na claude.ai | model, história konverzácií, projekty |  
| pamäť | zapamätané údaje o vás medzi konverzáciami |  
| vytváranie súborov | Claude spúšťa kód v izolovanom prostredí |  
| artefakty | dokumenty, tabuľky a aplikácie na zdieľanie odkazom |  
| Claude Code na webe | virtuálny počítač s vaším repozitárom |  
| naplánované úlohy | bežia, aj keď máte počítač vypnutý |  
| konektory | Claude sa pripája k vašim službám zo svojho cloudu |  

> **Jednoducho povedané:** Aplikácia Claude v počítači či mobile je  
> len „okno“. Mozog, pamäť aj väčšina práce sú v cloude. Preto  
> funguje rovnako na každom zariadení a bez internetu nefunguje.  

> **Pozor:** Do cloudovej AI posielate obsah, ktorý zadáte alebo  
> nahráte. Pri osobných a firemných údajoch dodržujte GDPR a pravidlá  
> firmy; firemné plány (Team, Enterprise) majú prísnejšie podmienky  
> nakladania s dátami.  

## 8. Konektory: Claude a vaše cloudové služby

**Konektor** (connector) prepojí Claude s aplikáciou alebo službou,  
ktorú používate. Claude potom vie vyhľadávať vo vašich údajoch,  
čítať ich a v niektorých službách aj vykonávať akcie – napríklad  
vytvoriť udalosť v kalendári alebo poslať správu.  

```mermaid
flowchart LR
    U[Vy] --> C[Claude<br>v cloude Anthropicu]
    C -->|konektor| GD[Google Drive]
    C -->|konektor| GM[Gmail<br>Kalendár]
    C -->|konektor| MS[Microsoft 365<br>OneDrive, Outlook]
    C -->|konektor| O[Slack, Notion,<br>Asana a iné]
```

### 8.1 Ako konektory fungujú

- stoja na otvorenom štandarde **MCP** (Model Context Protocol),  
- Claude preberá **vaše oprávnenia**: uvidí len to, k čomu máte  
  prístup aj vy,  
- konektor zapnete v chate cez **+ > Connectors** alebo v  
  **Customize > Connectors**,  
- pri prvom pripojení sa prihlásite do služby a povolíte prístup,  
- v každej konverzácii si konektor zapnete alebo vypnete,  
- vlastné konektory sú vzdialené MCP servery; pripája sa k nim cloud  
  Anthropicu, preto musia byť dostupné z internetu.  

| Plán | Konektory |  
|---|---|  
| Free | konektory z adresára, 1 vlastný konektor |  
| Pro, Max, Ultra | konektory z adresára aj vlastné |  
| Team, Enterprise | najprv ich povolí vlastník organizácie |  

### 8.2 Príklady konektorov

| Konektor | Čo Claude zvládne |  
|---|---|  
| Google Drive | nájsť a prečítať dokumenty, tabuľky, prezentácie |  
| Gmail | vyhľadať e-maily, zhrnúť vlákno, pripraviť koncept |  
| Google Calendar | prehľad stretnutí, návrh voľného termínu |  
| Microsoft 365 | pracovať s OneDrive, SharePointom, Outlookom a Teams |  
| Slack | prehľadať kanály, zhrnúť diskusiu |  
| Notion, Asana, Jira | čítať a vytvárať stránky a úlohy |  

### 8.3 Konektor nie je to isté ako doplnok

| Nástroj | Kde pracujete | Čo robí |  
|---|---|---|  
| konektor Google Drive | v chate na claude.ai | hľadá a číta v celom Drive |  
| Claude for Google Workspace | v Docs, Sheets, Slides | upravuje súbor |  
| konektor Microsoft 365 | v chate na claude.ai | hľadá v OneDrive, Outlooku |  
| Claude for M365 | vo Worde, Exceli, PowerPointe | pracuje v otvorenom súbore |  

> **Pozor:** Pri konektoroch, ktoré vedia vykonávať akcie (poslať  
> e-mail, zmazať súbor), nechajte Claude pýtať sa pred každým krokom.  
> Akcie sa vykonajú pod vaším menom.  

## 9. Bezpečnosť v cloude

- zapnite **dvojfaktorové overenie** pre Google, Microsoft aj Claude,  
- zdieľajte konkrétnym ľuďom, nie „ktokoľvek s odkazom“,  
- pravidelne kontrolujte, čo a s kým zdieľate,  
- citlivé údaje (rodné čísla, zdravotné údaje) do cloudu ukladajte  
  len vtedy, keď to dovoľujú pravidlá firmy a GDPR,  
- pripájajte len konektory, ktoré naozaj potrebujete, a nepoužívané  
  odpojte,  
- dôležité dáta majte aj v druhej zálohe (pravidlo 3-2-1: 3 kópie,  
  2 typy médií, 1 mimo domu),  
- pozor na podvodné e-maily, ktoré napodobňujú prihlásenie do  
  Google či Microsoft,  
- firmy by mali vedieť, v ktorej krajine sú dáta uložené.  

## 10. Časté chyby

| Problém | Príčina | Riešenie |  
|---|---|---|  
| plné úložisko Google | Gmail a Fotky zaberajú miesto | upratať, Google One |  
| plný OneDrive | len 5 GB zadarmo | vypnúť zálohu priečinkov, Microsoft 365 |  
| súbor „zmizol“ z PC | súbory na požiadanie | **Always keep on this device** |  
| dvojité kópie súborov | konflikt synchronizácie | ponechať novšiu verziu |  
| kolega neotvorí odkaz | zdieľané len pre vás | pridať jeho e-mail |  
| Claude nevidí súbor | konektor vypnutý v chate | zapnúť v menu **+** |  
| Claude nevidí firemné dáta | konektor nepovolený | požiadať vlastníka |  

## 11. Úlohy na precvičenie

1. Zistite, koľko miesta využívate v Google účte a v OneDrive.  
2. Nahrajte dokument do Google Drive a zdieľajte ho s kolegom ako  
   **Commenter**.  
3. Otvorte ten istý dokument dvaja naraz a sledujte spoločnú úpravu.  
4. V histórii verzií obnovte staršiu podobu dokumentu.  
5. Nainštalujte Drive pre počítač alebo zapnite zálohu priečinkov  
   v OneDrive a overte, že súbor sa objaví na webe.  
6. V Claude pripojte konektor Google Drive alebo Microsoft 365.  
7. Spýtajte sa Claude: „Nájdi v mojom Drive posledný report  
   a zhrň ho v piatich bodoch.“  
8. Pripojte Google Calendar a nechajte si zhrnúť stretnutia na  
   tento týždeň.  
9. Skontrolujte, ktoré aplikácie majú prístup k vášmu účtu Google  
   a Microsoft, a odoberte nepoužívané.  
10. Zapnite dvojfaktorové overenie vo všetkých troch účtoch.  

## 12. Prompty na skúšku s konektormi

1. Nájdi v mojom Google Drive všetky dokumenty o rozpočte z tohto  
   roka a vypíš ich v tabuľke s dátumom poslednej úpravy.  
2. Porovnaj dve verzie cenovej ponuky v mojom OneDrive a vypíš rozdiely.  
3. Zhrň e-maily od zákazníka XY za posledný mesiac.  
4. Nájdi mi v kalendári hodinu voľna tento týždeň dopoludnia.  
5. Z tabuľky v Drive „Predaj 2026“ sprav prehľad podľa mesiacov.  
6. Z poznámok z porád v Drive vytvor zoznam otvorených úloh.  

## 13. Zhrnutie

- **cloud** je prenajatý výkon a úložisko u poskytovateľa,  
  dostupné cez internet,  
- modely **SaaS, PaaS a IaaS** sa líšia tým, koľko práce za vás  
  urobí poskytovateľ,  
- cloud vznikol okolo roku 2006 (AWS, Google Docs), dnes je základom  
  práce aj AI,  
- **Google Drive** ponúka 15 GB zadarmo a silnú spoluprácu  
  v prehliadači,  
- **OneDrive** ponúka 5 GB zadarmo a úzke prepojenie s Windows  
  a Office,  
- **Claude beží v cloude** – model, pamäť, artefakty aj Claude Code  
  na webe; aplikácia je len okno,  
- **konektory** cez MCP prepájajú Claude s Drive, OneDrive, Gmailom,  
  kalendárom a ďalšími službami s vašimi oprávneniami,  
- bezpečnosť: dvojfaktorové overenie, opatrné zdieľanie, GDPR.  

## 14. Slovníček

| Anglicky | Slovensky | Význam |  
|---|---|---|  
| cloud | cloud, oblak | služby na serveroch poskytovateľa |  
| data center | dátové centrum | budova plná serverov |  
| storage | úložisko | miesto na súbory |  
| sync | synchronizácia | rovnaké súbory na všetkých zariadeniach |  
| backup | záloha | kópia pre prípad straty |  
| SaaS | softvér ako služba | hotová aplikácia v prehliadači |  
| PaaS | platforma ako služba | prostredie na vlastné aplikácie |  
| IaaS | infraštruktúra ako služba | prenajaté servery a disky |  
| files on demand | súbory na požiadanie | stiahnu sa až pri otvorení |  
| version history | história verzií | staršie podoby súboru |  
| connector | konektor | prepojenie Claude so službou |  
| MCP | Model Context Protocol | štandard na pripájanie nástrojov k AI |  
| 2FA | dvojfaktorové overenie | heslo plus kód z mobilu |  
| vendor lock-in | závislosť od dodávateľa | ťažký prechod k inému |  

## Zdroje

- Google: viac úložiska Google:  
  https://support.google.com/drive/answer/2375123  
- Google One – plány:  
  https://one.google.com/about/  
- Microsoft: časté otázky o úložisku:  
  https://support.microsoft.com/en-us/onedrive/microsoft-storage-faqs  
- OneDrive – plány:  
  https://www.microsoft.com/en/microsoft-365/onedrive/online-cloud-storage  
- OneDrive – história (Wikipedia):  
  https://en.wikipedia.org/wiki/OneDrive  
- Anthropic – výpočtový výkon a cloudoví partneri:  
  https://www.anthropic.com/news/google-broadcom-partnership-compute  
- Konektory v Claude:  
  https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities  
- Model Context Protocol:  
  https://modelcontextprotocol.io/
