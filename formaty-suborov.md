# Formáty súborov v agentickej práci

*Verzia 1.1 · stav k decembru 2026. Nástroje sa menia rýchlo; pred  
nasadením si overte aktuálnu dokumentáciu.*  

## 1. Prečo na formáte záleží

Agent pracuje s textom. Prompt je text, odpoveď je text a väčšina  
nástrojov, ktoré agent volá, vracia text. Firemné dáta však často  
prichádzajú ako zmluva vo Worde, tabuľka v Exceli alebo naskenovaná  
faktúra v PDF. Kým s nimi agent môže pracovať, musí sa z nich dostať  
text v čitateľnej podobe.  

Formát súboru preto rozhoduje o tom:  

- či agent súbor prečíta priamo, alebo ho musí najprv previesť,  
- koľko informácií sa pri prevode stratí,  
- koľko tokenov (častí textu, za ktoré sa pri modeli platí) sa minie,  
- či sa dá zmena v súbore ľahko skontrolovať.  

> **Jednoducho povedané:** formát je obal. Niektoré obaly sú  
> priehľadné a obsah vidno hneď (TXT, Markdown, JSON). Iné treba  
> najprv rozbaliť (DOCX, XLSX) a pri niektorých ide skôr o fotografiu  
> obsahu než o obsah samotný (PDF, sken).  

Typický tok dokumentov v agentickej práci:  

```mermaid
flowchart LR
    A["Vstup: DOCX, XLSX,<br/>PDF, obrázok"] --> B["Prevod na<br/>MD, CSV"]
    B --> C["Agent číta,<br/>počíta, píše"]
    C --> D["Výstup: MD, JSON"]
    D --> E["Finálny súbor:<br/>DOCX, XLSX, PDF"]
```

Pravidlo, ktoré sa v kapitole bude opakovať: **agent má pracovať  
v textových formátoch a do Wordu, Excelu či PDF sa výsledok prevedie  
až na konci.**  

V kapitole sa dozviete:  

- ako sa líšia textové a binárne súbory,  
- čo znamenajú bežné prípony súborov,  
- na čo sa ktorý formát používa a ako s ním pracuje agent,  
- ako prevádzať súbory z jedného formátu do druhého,  
- ako pripraviť zložku zmiešaných dokumentov pre agenta.  

Formátom JSON a XML sa podrobne venujú kapitoly `json.md`  
a `xml-zaklady.md`.  

## 2. Ako sa formáty líšia

### 2.1 Textové a binárne súbory

**Textový súbor** obsahuje len znaky a konce riadkov. Otvoríte ho  
v ľubovoľnom editore (Poznámkový blok, VS Code) a prečítate ho.  
Patria sem TXT, Markdown, CSV, JSON, YAML, XML aj HTML.  

**Binárny súbor** obsahuje bajty, ktoré nie sú určené na priame  
čítanie: komprimované dáta, písma, obrázky. Patria sem DOCX, XLSX,  
PPTX, PDF, PNG a JPG. V textovom editore uvidíte len nečitateľné znaky.  

| Vlastnosť | Textový súbor | Binárny súbor |  
|---|---|---|  
| čítanie v editore | áno | nie |  
| agent ho číta | priamo | cez nástroj alebo skill |  
| porovnanie zmien | riadok po riadku | len „súbor sa zmenil“ |  
| riziko pri úprave | nízke | poškodenie súboru |  
| príklady | MD, CSV, JSON, XML | DOCX, XLSX, PDF, PNG |  

### 2.2 Kódovanie: prečo sa niekedy pokazí diakritika

Aj textový súbor je v počítači uložený ako čísla (bajty).  
**Kódovanie** určuje, ktoré číslo znamená ktorý znak. Dnešný štandard  
je **UTF-8**, ktoré zvládne diakritiku aj znaky všetkých jazykov.  

Staršie slovenské súbory, najmä exporty z Excelu a účtovných  
programov, bývajú v kódovaní **Windows-1250**. Ak ich program číta  
ako UTF-8, namiesto „Školenie“ sa zobrazia nezmyselné znaky.  

Niektoré programy pridávajú na začiatok súboru neviditeľnú značku  
**BOM**, podľa ktorej Excel spozná, že ide o UTF-8.  

> **Pozor:** Claude Code odmietne upraviť súbor, ktorý nie je v UTF-8.  
> Stačí mu povedať: „Preveď súbor cennik.csv z Windows-1250 do UTF-8.“  

### 2.3 Presná a voľná štruktúra

| Štruktúra | Formáty | Čo to znamená |  
|---|---|---|  
| presná | JSON, XML, YAML, CSV | program nájde konkrétnu hodnotu |  
| voľná | TXT, Markdown, DOCX, PDF | text pre človeka, nadpisy, odseky |  

> **Tip:** keď má agent z dokumentu vytiahnuť údaje, nechajte ho  
> zapísať ich do JSON alebo CSV. Výsledok potom ľahko skontroluje  
> program aj človek.  

### 2.4 Prípona nie je formát

Prípona (napríklad `.pdf`) je len časť názvu súboru. Skutočný formát  
určuje obsah. Súbor premenovaný z `ponuka.docx` na `ponuka.pdf` je  
stále dokument Word, len ho PDF prehliadač neotvorí.  

Binárne formáty sa začínajú niekoľkými charakteristickými bajtmi,  
takzvaným **podpisom** (magic bytes):  

| Formát | Súbor sa začína |  
|---|---|  
| PDF | textom `%PDF-` |  
| ZIP, DOCX, XLSX, PPTX | písmenami `PK` |  
| PNG | bajtom `89` a textom `PNG` |  
| JPG | bajtmi `FF D8 FF` |  

> **Tip:** keď neviete, čo je súbor zač, spýtajte sa agenta: „Zisti  
> podľa obsahu, aký formát má súbor priloha.dat.“  

## 3. Prehľad súborových prípon

Prípony sú v tabuľkách zoradené podľa typu. Stĺpec **Agent** hovorí,  
ako s formátom pracuje agent, napríklad Claude Code.  

Vysvetlivky: **priamo** = číta ako text; **nástroj** = potrebuje  
prevod alebo skill; **obrázok** = číta ako obrázok (vision).  

### 3.1 Text a dáta

| Prípona | Názov | Na čo slúži | Agent |  
|---|---|---|---|  
| `.txt` | čistý text | poznámky, jednoduché exporty | priamo |  
| `.log` | log | záznamy programov a serverov | priamo |  
| `.md` | Markdown | dokumentácia, README, skills | priamo |  
| `.csv` | hodnoty oddelené čiarkou | tabuľky, exporty z bánk | priamo |  
| `.tsv` | hodnoty oddelené tabulátorom | tabuľky, exporty | priamo |  
| `.json` | JSON | API, konfigurácia | priamo |  
| `.jsonl` | JSON Lines | logy, záznamy relácií | priamo |  
| `.xml` | XML | e-faktúry, štátna správa | priamo |  
| `.yaml`, `.yml` | YAML | konfigurácia, hlavičky skills | priamo |  
| `.toml` | TOML | konfigurácia programov | priamo |  
| `.ini`, `.cfg` | konfigurácia | nastavenia starších programov | priamo |  
| `.env` | premenné prostredia | heslá a API kľúče | nemá čítať |  

### 3.2 Web

| Prípona | Názov | Na čo slúži | Agent |  
|---|---|---|---|  
| `.html`, `.htm` | HTML | webové stránky, reporty | priamo, lepšie po prevode |  
| `.css` | CSS | vzhľad webových stránok | priamo |  
| `.js` | JavaScript | správanie webových stránok | priamo |  
| `.svg` | vektorový obrázok | ikony, logá, diagramy | priamo |  

### 3.3 Kancelárske dokumenty

| Prípona | Názov | Na čo slúži | Agent |  
|---|---|---|---|  
| `.docx` | dokument Word | zmluvy, listy, ponuky | nástroj |  
| `.doc` | starý dokument Word | dokumenty spred roku 2007 | nástroj |  
| `.docm` | Word s makrami | dokumenty s programom | neotvárať |  
| `.xlsx` | zošit Excel | tabuľky, financie | nástroj |  
| `.xls` | starý zošit Excel | tabuľky spred roku 2007 | nástroj |  
| `.xlsm` | Excel s makrami | tabuľky s programom | neotvárať |  
| `.pptx` | prezentácia PowerPoint | prezentácie | nástroj |  
| `.ppt` | stará prezentácia | prezentácie spred roku 2007 | nástroj |  
| `.odt` | dokument OpenDocument | LibreOffice, úrady | nástroj |  
| `.ods` | tabuľka OpenDocument | LibreOffice, úrady | nástroj |  
| `.odp` | prezentácia OpenDocument | LibreOffice | nástroj |  
| `.rtf` | Rich Text Format | jednoduché formátované texty | nástroj |  
| `.pdf` | Portable Document Format | hotové dokumenty, skeny | priamo |  

### 3.4 Obrázky

| Prípona | Názov | Na čo slúži | Agent |  
|---|---|---|---|  
| `.png` | PNG | snímky obrazovky, grafy | obrázok |  
| `.jpg`, `.jpeg` | JPEG | fotografie, skeny z mobilu | obrázok |  
| `.gif` | GIF | jednoduché animácie | obrázok |  
| `.webp` | WebP | obrázky na webe | obrázok |  
| `.heic` | HEIC | fotky z iPhonu | nástroj |  
| `.tif`, `.tiff` | TIFF | skeny vo vysokej kvalite | nástroj |  

### 3.5 Zvuk a video

| Prípona | Názov | Na čo slúži | Agent |  
|---|---|---|---|  
| `.mp3` | MP3 | hudba, nahrávky | nástroj (prepis) |  
| `.wav` | WAV | nahrávky bez kompresie | nástroj (prepis) |  
| `.m4a` | M4A | nahrávky z mobilu | nástroj (prepis) |  
| `.mp4` | MP4 | video | nástroj |  

Zvuk a video agent nečíta priamo. Najprv sa musia previesť na text  
(prepis reči) alebo na jednotlivé obrázky.  

### 3.6 E-mail, archívy a ostatné

| Prípona | Názov | Na čo slúži | Agent |  
|---|---|---|---|  
| `.eml` | e-mail | uložená e-mailová správa | priamo |  
| `.msg` | e-mail Outlook | správa z Outlooku | nástroj |  
| `.zip` | ZIP archív | viac súborov v jednom | po rozbalení |  
| `.rar`, `.7z` | archívy | viac súborov v jednom | po rozbalení |  
| `.ipynb` | Jupyter notebook | výpočty a grafy s popisom | priamo |  
| `.py` | skript Python | programy | priamo |  
| `.exe`, `.msi` | program Windows | inštalácia programov | neotvárať |  

> **Tip:** Windows predvolene skrýva prípony súborov. Zapnite ich  
> v Prieskumníkovi: **Zobraziť > Zobraziť > Prípony názvov súborov**.  
> Ľahšie tak spoznáte podvrhnutý súbor `faktura.pdf.exe`.  

## 4. Najdôležitejšie formáty podrobnejšie

### 4.1 Markdown (MD)

Text s jednoduchými značkami: `#` pre nadpis, `-` pre zoznam,  
`**tučné**` pre zvýraznenie. Čitateľný je aj bez prevodu.  

Pre jazykové modely je to prirodzený formát, väčšinou v ňom aj  
odpovedajú. Používa sa na dokumentáciu, súbory CLAUDE.md  
a AGENTS.md, skills aj na kapitoly tohto kurzu. Je ideálnou  
medzistanicou pri prevode z Wordu alebo webovej stránky.  

### 4.2 CSV

Tabuľka zapísaná ako text. Každý riadok je jeden záznam, stĺpce sú  
oddelené čiarkou alebo bodkočiarkou.  

```text
Kód;Názov;Cena bez DPH;Platí od
A01;Školenie AI – základy;450,00;1.1.2026
```

Na čo si dať pozor pri slovenských súboroch:  

- slovenský Excel ukladá CSV s **bodkočiarkou**, lebo čiarka je  
  desatinný oddeľovač,  
- staršie exporty bývajú v kódovaní **Windows-1250**,  
- CSV nepozná čísla ani dátumy; `90,50` aj `1.6.2026` sú len text.  

### 4.3 JSON a JSONL

**JSON** zapisuje štruktúrované dáta ako dvojice kľúč – hodnota:  

```json
{"kod": "A01", "nazov": "Školenie AI", "cena": 450.0}
```

Používa sa v API, v konfigurácii (`settings.json`, `.mcp.json`) a ako  
štruktúrovaný výstup modelu. Agent ho vie spoľahlivo čítať aj písať.  

**JSONL** má na každom riadku jeden samostatný JSON. Používa sa na  
logy a záznamy relácií Claude Code; dá sa čítať riadok po riadku.  

### 4.4 YAML a TOML

Oba formáty slúžia najmä na **konfiguráciu**. YAML je hlavička  
(frontmatter) v súboroch SKILL.md:  

```yaml
name: suhrn-faktur
description: Zhrnie faktúry v PDF do tabuľky.
```

> **Pozor:** v YAML určuje štruktúru odsadenie. Tabulátor nie je  
> povolený a nesprávne odsadenie zmení význam.  

### 4.5 .env – tajné údaje

Riadky v tvare `NAZOV=hodnota` s API kľúčmi a heslami. Agent tento  
súbor **nemá čítať ani posielať modelu**. Patrí do `.gitignore`  
a v nastaveniach agenta sa k nemu má zakázať prístup.  

### 4.6 HTML

Značkovací jazyk webových stránok. Okrem obsahu obsahuje navigáciu,  
skripty a štýly, ktoré len míňajú tokeny. Pred spracovaním je lepšie  
stránku previesť na Markdown – býva zhruba trikrát kratší.  

### 4.7 DOCX – dokument Word

DOCX je v skutočnosti **ZIP archív s XML súbormi**. Text dokumentu je  
v súbore `word/document.xml`, štýly, obrázky a nastavenia v ďalších  
súboroch. Formát sa volá **Office Open XML** (OOXML) a je to  
medzinárodná norma.  

Agentovi na čítanie stačí prevod na Markdown. Úprava je náročnejšia:  
jednoduchý prevod stratí štýly, sledované zmeny a komentáre.  

Do roku 2007 Word ukladal dokumenty v uzavretom formáte **DOC**.  
Tlak verejnej správy na otvorené formáty viedol k jeho zverejneniu:  

| Rok | Udalosť |  
|---|---|  
| 2004 | program EÚ IDABC odporučil štandardizovať formáty Office |  
| 2005 | vznikol konkurenčný otvorený formát ODF |  
| 2006 | Ecma schválila štandard ECMA-376 (OOXML) |  
| 2007 | Office 2007 ukladá štandardne do DOCX, XLSX a PPTX |  
| 2008 | OOXML sa stal normou ISO/IEC 29500 |  

Pre agenta z toho vyplýva výhoda: vnútro DOCX je zdokumentované  
a dá sa prečítať aj bez Wordu.  

### 4.8 XLSX – zošit Excel

Tiež ZIP archív s XML súbormi; každý hárok je samostatný súbor.  

Najčastejšia pasca je rozdiel medzi **vzorcom** a **hodnotou**.  
V bunke je uložený vzorec `=B2*C2` a vedľa neho posledný výsledok.  
Výsledok však uloží len program, ktorý vzorce počíta, napríklad Excel  
alebo LibreOffice. Ak zošit vytvoril agent skriptom, výsledky v ňom  
chýbajú, kým ho niekto neotvorí a neuloží.  

> **Pozor:** keď agent vytvorí Excel so vzorcami a hneď z neho číta  
> výsledky, nemusí ich nájsť. Požiadajte ho, aby zošit prepočítal  
> v LibreOffice alebo výsledok overil iným spôsobom.  

### 4.9 XLSX a Google Sheets

Google Sheets vyzerá podobne ako Excel, ale pre agenta je to iný  
svet. **XLSX je súbor, Google Sheets je služba.**  

| Vlastnosť | XLSX | Google Sheets |  
|---|---|---|  
| kde je | súbor na disku, v prílohe | dokument na serveroch Google |  
| agent pristupuje | čítaním súboru | cez konektor (MCP) alebo API |  
| prihlásenie | netreba | účet Google |  
| spolupráca | posielanie kópií | viac ľudí naraz |  
| história zmien | len ak ju vediete sami | automatická |  
| makrá | VBA (XLSM) | Apps Script |  
| bez internetu | áno | len obmedzene |  

Z toho vyplývajú dva rôzne postupy:  

- **XLSX:** agent upraví kópiu a uloží nový súbor. Zmena sa nikoho  
  nedotkne, kým súbor neodošlete.  
- **Google Sheets:** agent zapisuje priamo do živého dokumentu, ktorý  
  môžu mať otvorený aj kolegovia. Zmena platí okamžite.  

> **Pozor:** pri Google Sheets dávajte agentovi len oprávnenie, ktoré  
> potrebuje. Na analýzu stačí čítanie. Zápis povoľte len do  
> konkrétneho dokumentu a radšej po schválení.  

### 4.10 PPTX – prezentácia PowerPoint

Tiež ZIP s XML súbormi, každá snímka je samostatný súbor. Agent  
prečíta text aj poznámky prednášajúceho, ale rozloženie snímky  
z textu nespozná. Na kontrolu vzhľadu potrebuje snímku vidieť ako  
obrázok.  

### 4.11 ODT, ODS – OpenDocument

Otvorený formát kancelárskych dokumentov (**ODF**, norma ISO/IEC  
26300), ktorý používa LibreOffice. Je to tiež ZIP s XML súbormi.  
Slovenská vyhláška č. 78/2020 Z. z. o štandardoch pre informačné  
technológie verejnej správy uvádza ODF aj OOXML (aktuálne znenie si  
overte na slov-lex.sk).  

### 4.12 PDF

PDF vytvorila firma Adobe v roku 1993, dnes je to norma ISO 32000.  
Pre dlhodobú archiváciu slúži variant **PDF/A**.  

PDF neobsahuje odseky, vety ani tabuľky. Obsahuje **matematický popis  
vzhľadu strany**:  

- na súradniciach 72, 720 nakresli tieto znaky písmom veľkosti 24,  
- nakresli čiaru z bodu 72, 700 do bodu 540, 700,  
- nakresli krivku z bodu 72, 560 cez riadiace body do bodu 400, 560.  

Krivky sú **Bézierove krivky** – krivky dané rovnicou a niekoľkými  
bodmi. Rovnako sú opísané aj tvary písmen. Preto sa PDF dá zväčšiť  
bez straty kvality.  

Pre agenta z toho vyplýva hlavný problém. Prehliadač vidí tabuľku,  
lebo čiary a texty ležia pod sebou. V súbore však žiadna tabuľka nie  
je, len texty na súradniciach. Pri prevode na text sa tabuľky preto  
často rozpadnú na obyčajné riadky.  

| Druh PDF | Ako ho agent prečíta |  
|---|---|  
| textové PDF (z Wordu, z programu) | text priamo, tabuľky odhadom |  
| naskenované PDF | ako obrázok alebo rozpoznaním textu (OCR) |  
| formulár PDF | potrebuje nástroj alebo skill |  

> **Jednoducho povedané:** DOCX je recept („nadpis, odsek, tabuľka  
> s tromi stĺpcami“). PDF je presný nákres hotového jedla, z ktorého  
> recept musíte spätne odhadnúť.  

> **Tip:** Claude Code číta PDF aj ako obrázok strany. Tabuľky preto  
> často rozpozná lepšie, ako bežný prevod na text.  

### 4.13 Obrázky

| Formát | Vlastnosti | Na čo si dať pozor |  
|---|---|---|  
| PNG | bez straty kvality, priehľadnosť | snímky obrazovky, grafy |  
| JPG | stratová kompresia, malé súbory | **EXIF** môže obsahovať polohu GPS |  
| SVG | obrázok zapísaný ako text (XML) | môže obsahovať skripty |  

Model číta obrázky schopnosťou **vision**: rozpozná text na snímke,  
popíše graf alebo skontroluje vzhľad webu.  

### 4.14 E-mail a archívy

- **EML** – e-mailová správa s hlavičkami; prílohy v nej sú  
  zakódované a treba ich spracovať podľa ich formátu,  
- **ZIP** – viac súborov zabalených do jedného; ZIP je aj vnútri  
  DOCX, XLSX, PPTX, ODT a ODS.  

> **Pozor:** archív z neznámeho zdroja rozbaľujte do prázdneho  
> priečinka. Môže obsahovať **zip bombu** (malý archív, ktorý sa  
> rozbalí na obrovské množstvo dát) alebo súbory, ktoré sa pokúsia  
> zapísať mimo cieľového priečinka.  

## 5. Kde sa ktorý formát používa

Formát sa oplatí vyberať podľa toho, čo s dátami agent robí:  

| Úloha | Vstup pre agenta | Výstup od agenta |  
|---|---|---|  
| zhrnutie zmluvy | DOCX prevedený na MD | MD |  
| vytiahnutie údajov z faktúr | PDF | JSON, potom XLSX |  
| analýza predajov | XLSX prevedený na CSV | CSV, graf PNG |  
| úprava konfigurácie | JSON, YAML, TOML | ten istý formát |  
| kontrola vzhľadu stránky | snímka PNG | zoznam chýb v MD |  
| podklad pre klienta | MD | DOCX alebo PDF |  

Záleží aj na veľkosti. Tá istá malá tabuľka so štyrmi riadkami  
zaberá v rôznych formátoch:  

| Formát | Veľkosť |  
|---|---|  
| CSV | 110 B |  
| Markdown tabuľka | 205 B |  
| JSON s odsadením | 358 B |  
| XML hárka vo vnútri XLSX | 3 014 B |  
| celý súbor XLSX | 5 291 B |  

Pri tisícoch riadkov je rozdiel veľký a premietne sa do ceny aj do  
toho, koľko sa zmestí do kontextu modelu.  

## 6. Prevody z formátu do formátu

Prevod je najčastejšia úloha pri práci s dokumentmi. Nemusíte ho  
robiť sami – stačí agentovi povedať, čo chcete. Je však dobré vedieť,  
čo sa pri ktorom prevode stratí.  

| Z | Do | Čím | Čo sa stratí |  
|---|---|---|---|  
| DOCX | MD | pandoc | farby, písma, sledované zmeny |  
| MD | DOCX | pandoc | nič, vzhľad určí šablóna |  
| HTML | MD | pandoc | skripty, štýly, rozloženie |  
| DOCX | PDF | LibreOffice | možnosť ďalších úprav |  
| PDF | TXT | pdftotext | tabuľky, stĺpce, obrázky |  
| PDF | DOCX | LibreOffice | tabuľky, presné rozloženie |  
| XLSX | CSV | LibreOffice, skript | vzorce, formáty, ďalšie hárky |  
| XLSX | ODS | LibreOffice | niektoré funkcie a makrá |  
| CSV | JSON | skript | nič, pribudnú čísla a dátumy |  
| YAML | JSON | skript | komentáre |  
| obrázok | text | model (vision), OCR | rozloženie |  

### 6.1 Programy na prevody

| Program | Na čo slúži |  
|---|---|  
| pandoc | prevody medzi MD, DOCX, HTML, ODT a ďalšími |  
| LibreOffice | prevody kancelárskych formátov, prepočet vzorcov |  
| poppler-utils | `pdftotext` a `pdftoppm` na prácu s PDF |  
| VS Code + Hex Editor | prezeranie súborov bajt po bajte |  

Inštalácia:  

| Systém | Príkaz |  
|---|---|  
| Ubuntu, Debian | `sudo apt install pandoc libreoffice poppler-utils` |  
| macOS | `brew install pandoc poppler` |  
| Windows | `winget install JohnMacFarlane.Pandoc` |  

Na macOS a Windows nainštalujte LibreOffice z libreoffice.org.  

> **Tip:** nemusíte si pamätať príkazy. Povedzte Claude Code:  
> „Nainštaluj pandoc a over, že funguje.“ Agent vyberie správny  
> príkaz pre váš systém a pred spustením sa opýta.  

### 6.2 Najčastejšie prevody

Tieto príkazy agent spustí za vás. Ukazujeme ich, aby ste vedeli,  
čo sa deje:  

```bash
pandoc zmluva.docx -t gfm -o zmluva.md      # Word na Markdown
pandoc zapisnica.md -o zapisnica.docx       # Markdown na Word
pandoc clanok.html -t gfm -o clanok.md      # web na Markdown
soffice --headless --convert-to pdf ponuka.docx   # Word na PDF
pdftotext -layout vypis.pdf vypis.txt       # PDF na text
```

> **Tip:** LibreOffice z príkazového riadku (`soffice`) nič neurobí,  
> kým máte otvorené okno LibreOffice. Pred prevodom ho zavrite.  

### 6.3 Prompty na prevody

Namiesto príkazov môžete agentovi zadať úlohu bežnou rečou:  

1. Preveď všetky dokumenty Word v priečinku zmluvy/ na Markdown  
   a výsledky ulož do priečinka zmluvy-md/.  
2. Súbor cennik.csv je zo slovenského Excelu. Preveď ho na JSON,  
   ceny ako čísla a dátumy vo formáte RRRR-MM-DD.  
3. Z výpisu vypis.pdf vytiahni tabuľku transakcií do CSV. Over, že  
   súčet sedí so zostatkom na výpise.  
4. Zápisnicu zapisnica.md preveď do Wordu a potom do PDF.  
5. Z tabuľky objednavky.xlsx sprav CSV pre slovenský Excel  
   (bodkočiarka, UTF-8 s BOM).  

### Vyskúšajte

1. Zoberte jeden svoj dokument z Wordu, nechajte ho previesť na  
   Markdown a zapíšte si, čo sa stratilo.  
2. Ten istý Markdown nechajte previesť späť do Wordu a porovnajte.  
3. Uložte webovú stránku a porovnajte veľkosť HTML a MD po prevode.  
4. Preveďte PDF s tabuľkou na text a potom ho nechajte agenta  
   prečítať ako obrázok. Ktorý výsledok je lepší?  

## 7. Hexeditor: pohľad na jednotlivé bajty

Textový editor ukazuje bajty už prevedené na znaky. **Hexeditor**  
ukazuje súbor tak, ako je naozaj uložený: bajt po bajte. Každý bajt  
má hodnotu 0 až 255 a zapisuje sa šestnástkovo dvoma znakmi  
(`00` až `FF`).  

```text
00000000: 2550 4446 2d31 2e34 0a31 2030 206f 626a  %PDF-1.4.1 0 obj
└ posun ┘ └──────── bajty šestnástkovo ─────────┘  └── ako text ───┘
```

Na čo sa hexeditor hodí:  

- zistiť skutočný formát súboru podľa podpisu na začiatku,  
- zistiť kódovanie textu (UTF-8 alebo Windows-1250),  
- nájsť neviditeľné znaky: BOM, konce riadkov, nezlomiteľné medzery,  
- overiť, či súbor nie je prázdny alebo poškodený.  

> **Jednoducho povedané:** textový editor je prekladateľ, ktorý vám  
> bajty prerozpráva ako text. Hexeditor ukáže pôvodný zápis bez  
> prekladu.  

V kurze používame rozšírenie **Hex Editor** od Microsoftu pre  
VS Code. Nainštalujete ho v paneli Extensions (hľadajte „Hex  
Editor“). Súbor otvoríte pravým tlačidlom: **Open With… > Hex Editor**.  

Bajty, ktoré sa oplatí poznať:  

| Bajty | Význam |  
|---|---|  
| `25 50 44 46` | `%PDF`, začiatok PDF |  
| `50 4B 03 04` | `PK`, ZIP, DOCX, XLSX, PPTX, ODT |  
| `89 50 4E 47` | začiatok PNG |  
| `FF D8 FF` | začiatok JPG |  
| `EF BB BF` | BOM pre UTF-8 |  
| `0A` | koniec riadku (Linux, macOS) |  
| `0D 0A` | koniec riadku (Windows) |  
| `C2 A0` | nezlomiteľná medzera v UTF-8 |  

Písmená s diakritikou prezradia kódovanie:  

| Znak | Windows-1250 | UTF-8 |  
|---|---|---|  
| á | `E1` | `C3 A1` |  
| í | `ED` | `C3 AD` |  
| Š | `8A` | `C5 A0` |  

Vo Windows-1250 má každý znak jeden bajt, v UTF-8 majú písmená  
s diakritikou dva.  

> **Pozor:** hexeditor vie súbor aj upravovať. Stačí jeden zmenený  
> bajt a DOCX či PDF sa už nemusí dať otvoriť. Upravujte len kópie.  

### Vyskúšajte

1. Otvorte v hexeditore ľubovoľné PDF a nájdite text `%PDF-`.  
2. Otvorte dokument DOCX a nájdite na začiatku písmená `PK`.  
3. Otvorte snímku obrazovky PNG a nájdite podpis `89 50 4E 47`.  
4. Premenujte kópiu DOCX na `.pdf` a pozrite sa, či sa podpis zmenil.  

## 8. Projekt: zložka zmiešaných dokumentov

Situácia z praxe: dostanete zložku s ponukou vo Worde, objednávkami  
v Exceli, zápisnicou v PDF, cenníkom v CSV a faktúrou v XML. Chcete,  
aby agent zo všetkého pripravil prehľad.  

Ak agentovi dáte zložku priamo, bude každý súbor otvárať inak a časť  
z nich možno neprečíta. Lepšie je postupovať v dvoch krokoch: najprv  
všetko previesť na Markdown, potom robiť prehľad.  

```mermaid
flowchart LR
    A["vstup/<br/>docx, xlsx, pdf"] --> B["Krok 1: prevod<br/>na Markdown"]
    B --> C["vystup/*.md<br/>+ súhrnná tabuľka"]
    C --> D["Krok 2: prehľad<br/>prehlad.md"]
    D --> E["Krok 3: prevod<br/>do Wordu"]
```

### Krok 1: pripravte zložku

```text
projekt/
└── vstup/
    ├── cennik.csv
    ├── faktura.xml
    ├── objednavky.xlsx
    ├── ponuka.docx
    ├── poznamky.txt
    └── zapisnica.pdf
```

### Krok 2: prevod na Markdown

V priečinku `projekt/` spustite Claude Code (alebo zvoľte priečinok  
v Claude Desktop) a zadajte:  

```text
V priečinku vstup/ sú dokumenty v rôznych formátoch. Pôvodné súbory
nemeň. Každý súbor preveď na Markdown a ulož do priečinka vystup/
pod rovnakým názvom s príponou .md. Tabuľky zachovaj ako tabuľky
Markdownu. Na konci vytvor vystup/suhrn.md s tabuľkou: súbor, formát,
veľkosť, počet slov a či prevod prebehol v poriadku.
```

Čo by ste mali dostať: priečinok `vystup/` s jedným súborom `.md` pre  
každý dokument a súhrnnú tabuľku. Typický výsledok:  

| Súbor | Výsledok prevodu |  
|---|---|  
| ponuka.docx | text aj tabuľka bez straty |  
| objednavky.xlsx | tabuľka s vypočítanými hodnotami |  
| cennik.csv | tabuľka, diakritika po prevode z Windows-1250 |  
| faktura.xml | údaje faktúry |  
| zapisnica.pdf | text; tabuľka sa môže rozpadnúť na riadky |  

> **Pozor:** pri PDF skontrolujte, či tabuľky prešli správne. Ak nie,  
> povedzte agentovi: „Prečítaj zapisnica.pdf ako obrázok a tabuľku  
> prepíš znova.“  

### Krok 3: prehľad

```text
V priečinku vystup/ sú dokumenty prevedené na Markdown. Prečítaj ich
a vytvor súbor prehlad.md s týmito časťami:
1. Ponuky a ich celková suma.
2. Objednávky a faktúry – porovnaj položky a ceny s cenníkom.
3. Úlohy a termíny zo zápisnice a poznámok.
Ak sa údaje medzi dokumentmi nezhodujú, uveď to.
```

### Krok 4: výsledok vo Worde

```text
Preveď prehlad.md do Wordu ako prehlad.docx.
```

Agent pracoval s textom, ktorý sa ľahko číta, a pôvodné súbory  
zostali nezmenené.  

### Vyskúšajte

1. Pridajte do zložky prezentáciu PPTX a zopakujte krok 2.  
2. Zmeňte v cenníku jednu cenu a overte, či agent v kroku 3  
   nezhodu nájde.  
3. Celý postup uložte ako skill „priprav-zlozku“ (kapitola  
   `skills.md`).  

## 9. Formáty a Claude Code

### 9.1 Čo Claude Code prečíta priamo

| Druh súboru | Ako ho prečíta |  
|---|---|  
| textové súbory | ako text, veľké súbory po častiach |  
| obrázky PNG, JPEG, GIF, WebP | ako obrázok |  
| PDF | krátke celé, dlhšie (nad 10 strán) po častiach |  
| Jupyter notebooky (`.ipynb`) | bunky aj ich výstupy |  

DOCX, XLSX ani PPTX priamo nečíta. Na ne použije prevodný program  
(napríklad pandoc) alebo **skill**.  

> **Pozor:** čítanie dlhších PDF po stranách potrebuje program  
> `pdftoppm` z balíka poppler-utils. Ak chýba, agent vás na to  
> upozorní.  

### 9.2 Skills pre dokumenty

Anthropic zverejňuje skills pre DOCX, XLSX, PPTX a PDF. Do Claude Code  
ich pridáte ako plugin:  

```text
/plugin marketplace add anthropics/skills
/plugin install document-skills@anthropic-agent-skills
```

Skill obsahuje návod, ako s formátom správne pracovať: ako zachovať  
štýly vo Worde, ako prepočítať vzorce v Exceli alebo ako vyplniť  
formulár v PDF. Agent si ho načíta sám, keď úloha zodpovedá jeho  
popisu. V Claude Desktop a na claude.ai sú tieto schopnosti  
zabudované.  

### 9.3 Google Docs a Google Sheets

Dokumenty Google nie sú súbory na disku. Agent k nim pristupuje cez  
konektor (MCP) alebo cez API. Zmeny sa prejavia hneď a vidia ich  
všetci, s ktorými je dokument zdieľaný (pozri časť 4.9 a kapitolu  
`cloud-sluzby.md`).  

### 9.4 Pravidlá pre agenta v CLAUDE.md

Postup z tejto kapitoly môžete agentovi zapísať do súboru CLAUDE.md:  

```markdown
## Práca so súbormi

- Pôvodné súbory v priečinku vstup/ nikdy neupravuj.
- DOCX, XLSX a PDF najprv preveď na Markdown, CSV alebo JSON
  a pracuj s prevedenou kópiou.
- Údaje z dokumentov zapisuj do JSON alebo CSV a over súčty.
- Výsledok priprav v Markdowne. Do DOCX alebo PDF ho preveď až
  na konci.
- Súbory .env a priečinky s kľúčmi nečítaj.
```

## 10. Bezpečnosť

Dokument, ktorý agent číta, môže obsahovať pokyny. Model ich ľahko  
považuje za súčasť zadania. Tomuto útoku sa hovorí **prompt  
injection**. Pri kancelárskych formátoch je nebezpečný najmä preto,  
že pokyn v dokumente človek nemusí vôbec vidieť – napríklad biely  
text na bielom pozadí.  

| Riziko | Kde sa vyskytuje | Ochrana |  
|---|---|---|  
| skrytý text | PDF a DOCX, komentáre | kontrolovať prevod na text |  
| prompt injection | akýkoľvek dokument z vonku | agent bez zápisu a siete |  
| makrá | XLSM, DOCM, staré XLS a DOC | neotvárať, prevod bez makier |  
| škodlivé XML | XML z neznámeho zdroja | spracovať bezpečným nástrojom |  
| skripty | SVG, HTML, PDF | neotvárať v prehliadači |  
| zip bomba | ZIP, DOCX, XLSX | rozbaľovať do prázdneho priečinka |  
| metadáta | autor v DOCX, GPS v JPG | odstrániť pred zdieľaním |  
| tajné kľúče | `.env`, konfigurácia | zakázať čítanie v nastaveniach |  
| dvojitá prípona | `faktura.pdf.exe` | zobraziť prípony, neotvárať |  

Bezpečné zásady:  

- dokumenty z neznámych zdrojov spracúvajte v samostatnom priečinku,  
- pri ich čítaní agentovi nepovoľujte posielať e-maily ani zapisovať  
  do zdieľaných dokumentov,  
- pôvodné súbory nechajte nezmenené a pracujte s kópiami,  
- čísla vo výstupe si nechajte overiť výpočtom, nie len pohľadom,  
- súbory `.env` vylúčte z gitu aj z prístupu agenta.  

> **Pozor:** pri prevode PDF na text sa skrytý text objaví rovnako  
> ako viditeľný. To je výhoda pri kontrole, ale aj dôvod, prečo text  
> z cudzieho PDF nie je dôveryhodné zadanie.  

## 11. Časté chyby

| Problém | Príčina | Riešenie |  
|---|---|---|  
| zlá diakritika v CSV | súbor je vo Windows-1250 | previesť do UTF-8 |  
| CSV v Exceli v jednom stĺpci | oddeľovač je čiarka | bodkočiarka, BOM |  
| `90,50` nie je číslo | desatinná čiarka | nechať agenta previesť |  
| v Exceli chýbajú výsledky | vzorce sa neprepočítali | prepočet v LibreOffice |  
| prázdny text z PDF | PDF je sken | OCR alebo čítanie ako obrázok |  
| nečitateľný text z PDF | chýba tabuľka písma | čítať ako obrázok |  
| rozpadnutá tabuľka z PDF | PDF tabuľky nepozná | čítať ako obrázok, kontrola |  
| agent odmietne upraviť súbor | súbor nie je v UTF-8 | previesť do UTF-8 |  
| agent nečíta DOCX | binárny formát | pandoc alebo skill |  
| LibreOffice nič neprevedie | beží okno LibreOffice | zavrieť LibreOffice |  
| chyba v YAML | tabulátor, odsadenie | použiť medzery |  
| po prevode chýbajú štýly | Markdown nepozná štýly | šablóna Wordu |  
| súbor po úprave nejde otvoriť | poškodený bajt | upravovať len kópiu |  
| v CSV je neviditeľný znak | BOM alebo `C2 A0` | nájsť v hexeditore |  

## 12. Úlohy na precvičenie

1. Zapnite si vo Windowse zobrazovanie prípon súborov.  
2. Pre desať súborov zo svojho počítača určte podľa tabuľky v časti 3  
   formát, typ (textový, binárny) a ako by ich čítal agent.  
3. Vyexportujte z Excelu tabuľku do CSV a nechajte agenta zistiť jej  
   kódovanie a oddeľovač.  
4. Preveďte jeden svoj dokument z Wordu na Markdown a zapíšte, čo  
   sa stratilo.  
5. Otvorte v hexeditore PDF, DOCX a PNG a nájdite ich podpisy.  
6. Vypracujte projekt z časti 8 s vlastnými dokumentmi.  
7. Nechajte agenta z troch faktúr v PDF vytiahnuť údaje do CSV  
   a overiť súčty.  
8. Vložte do kópie dokumentu Word biely text s pokynom pre agenta.  
   Overte, či ho prevod na text zobrazí, a navrhnite ochranu.  
9. Zapíšte pravidlá z časti 9.4 do CLAUDE.md a vyskúšajte, či ich  
   agent dodržiava.  

## 13. Zhrnutie

- **Textové formáty** (TXT, MD, CSV, JSON, YAML, XML) agent číta  
  priamo, **binárne** (DOCX, XLSX, PPTX) potrebujú nástroj alebo skill.  
- **Prípona** je len časť názvu; formát určuje obsah a jeho  
  **podpis** na začiatku súboru.  
- **UTF-8** je štandard kódovania. Staršie slovenské súbory bývajú  
  vo **Windows-1250**.  
- **DOCX, XLSX a PPTX** sú ZIP archívy s XML súbormi (norma OOXML).  
- **XLSX** obsahuje vzorce aj výsledky; výsledky uloží len Excel  
  alebo LibreOffice.  
- **Google Sheets** je služba, nie súbor. Agent v nej mení živý  
  dokument.  
- **PDF** je nákres strany: texty na súradniciach, čiary a krivky.  
  Tabuľky v ňom nie sú, preto sa pri prevode rozpadajú.  
- Agent má pracovať v **Markdowne, CSV a JSON**. Do Wordu, Excelu  
  alebo PDF sa výsledok prevedie až na konci.  
- Prevody robia **pandoc**, **LibreOffice** a **pdftotext** – agent  
  ich spustí za vás.  
- Dokumenty z neznámych zdrojov môžu obsahovať **prompt injection**,  
  makrá alebo skrytý text.  

## 14. Slovníček

| Anglicky | Slovensky | Význam |  
|---|---|---|  
| file format | formát súboru | spôsob, akým sú dáta v súbore uložené |  
| file extension | prípona | časť názvu za bodkou, napr. `.pdf` |  
| plain text | čistý text | text bez formátovania |  
| binary file | binárny súbor | súbor, ktorý nie je určený na čítanie |  
| encoding | kódovanie | prevod medzi znakmi a bajtmi |  
| BOM | BOM | značka UTF-8 na začiatku súboru |  
| magic bytes | podpis súboru | prvé bajty, podľa ktorých sa pozná formát |  
| byte | bajt | najmenšia jednotka súboru, hodnota 0 až 255 |  
| hex editor | hexeditor | program na prezeranie súboru po bajtoch |  
| line ending | koniec riadku | znak LF alebo dvojica CR LF |  
| delimiter | oddeľovač | znak medzi stĺpcami v CSV |  
| frontmatter | hlavička | údaje v YAML na začiatku MD súboru |  
| OOXML | Office Open XML | formát DOCX, XLSX a PPTX |  
| ODF | OpenDocument | otvorený formát ODT a ODS |  
| formula | vzorec | výpočet v bunke tabuľky |  
| Bézier curve | Bézierova krivka | krivka daná rovnicou a riadiacimi bodmi |  
| OCR | rozpoznávanie textu | prevod obrázka textu na text |  
| vision | vision | schopnosť modelu čítať obrázky |  
| conversion | prevod | zmena súboru do iného formátu |  
| metadata | metadáta | údaje o súbore, napríklad autor |  
| macro | makro | program uložený v dokumente |  
| prompt injection | prompt injection | podvrhnuté pokyny v dátach |  
| skill | skill | balík návodu a skriptov pre agenta |  
| MCP connector | MCP konektor | prepojenie agenta so službou |  

## Zdroje

- Claude Code – Tools reference: code.claude.com/docs/en/tools-reference  
- Anthropic – skills: github.com/anthropics/skills  
- Ecma – ECMA-376 Office Open XML:  
  ecma-international.org/publications-and-standards/standards/ecma-376  
- OASIS – OpenDocument: oasis-open.org/committees/office  
- ISO 32000 – PDF: pdfa.org/resource/iso-32000-pdf  
- CommonMark: commonmark.org  
- JSON Lines: jsonlines.org  
- YAML: yaml.org  
- pandoc – inštalácia a manuál: pandoc.org  
- LibreOffice – prevody z príkazového riadku:  
  help.libreoffice.org/latest/en-US/text/shared/guide/convertfilters.html  
- VS Code – Hex Editor:  
  marketplace.visualstudio.com/items?itemName=ms-vscode.hexeditor  
- RFC 4180 – formát CSV: rfc-editor.org/rfc/rfc4180  
- Vyhláška 78/2020 Z. z.: slov-lex.sk  
- Wikipedia – Standardization of Office Open XML:  
  en.wikipedia.org/wiki/Standardization_of_Office_Open_XML
