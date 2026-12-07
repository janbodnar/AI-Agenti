# Make: AI workflowy a agenti v praxi

*Verzia 1.1 · stav k decembru 2026. Nástroje sa menia rýchlo; pred  
nasadením si overte aktuálnu dokumentáciu Make a Anthropicu.*  

## 1. Čo je Make

Make (make.com) je nástroj, v ktorom spájate aplikácie do automatizácií  
bez programovania. Kroky poskladáte na plátne z krabičiek a Make ich  
potom spúšťa sám, napríklad každé ráno o 7:00.  

Do automatizácií vie Make zapojiť aj AI model Claude. AI tak nie je iba  
okno na chatovanie, ale krok v procese: prečíta dáta, spracuje ich  
a výsledok pošle ďalej do e-mailu, tabuľky alebo správy.  

```mermaid
flowchart LR
    A[Zdroj dát<br>RSS, Google Sheets] --> B[AI krok<br>Claude]
    B --> C[Výstup<br>e-mail, tabuľka, Telegram]
```

> **Jednoducho povedané:** Make je kuchynský robot. Vy určíte recept  
> a Make ho zopakuje presne rovnako, aj keď práve spíte.  

Bezplatný plán stačí na vyskúšanie oboch príkladov v tomto dokumente.  

## 2. Základné pojmy

| Pojem | Význam | Príklad |  
| --- | --- | --- |  
| Scenár | celá automatizácia | denný prehľad správ |  
| Modul | jeden krok scenára, krabička | Gmail → Send an email |  
| Spúšťač | prvý modul, rozhoduje o štarte | plán každý deň o 7:00 |  
| Bundle | jeden balík dát z modulu | jeden článok z RSS |  
| Mapovanie | vloženie dát do poľa | nadpis do predmetu e-mailu |  
| Kredit | jednotka spotreby | 10 článkov × 1 modul = 10 |  
| Spojenie | uložené prihlásenie | váš Google účet |  

**Kredity.** Každý spustený modul stojí aspoň jeden kredit. AI moduly  
navyše míňajú kredity podľa dĺžky promptu a odpovede. V starších  
návodoch sa namiesto kreditov píše o operáciách; znamená to isté.  

**Bundly.** Ak modul vráti 10 bundlov, každý ďalší modul sa spustí  
10-krát. Ak chcete jeden výsledok, napríklad jeden e-mail, bundly treba  
spojiť modulom **Text aggregator**.  

**Mapovanie.** Namapované dáta vyzerajú v poli ako farebný štítok  
s číslom modulu, napríklad `1. Title`. Nikdy ich nepíšte ručne, vždy  
ich vkladajte kliknutím v mapovacom paneli.  

![Pole Text s namapovaným štítkom 1. Text content](data/mapovanie.png)  
*Obrázok 1: Namapovaná hodnota má podobu farebného štítku s číslom  
modulu. Zdroj: help.make.com/mapping.*  

Číslo na štítku je **ID modulu**, z ktorého hodnota pochádza, nie  
poradie riadku. ID sa prideľujú v poradí vytvárania modulov, preto sa  
vo vašom scenári môžu líšiť, napríklad `2. Result` namiesto `6. Result`.  

## 3. Prvé kroky a rozhranie

Rozhranie Make je v angličtine, preto pri tlačidlách a poliach uvádzame  
pôvodné anglické názvy.  

### Účet a bezplatný plán

1. Otvorte make.com a kliknite na **Sign up**. Stačí e-mail alebo účet  
   Google.  
2. V ľavom menu otvorte **Scenarios** a kliknite na **Create a new  
   scenario**. Otvorí sa prázdne plátno.  

| Parameter | Bezplatný plán |  
| --- | --- |  
| Kredity za mesiac | 1 000 |  
| Aktívne scenáre súčasne | 2 |  
| Najkratší interval plánu | 15 minút |  

Nevyčerpané kredity sa do ďalšieho mesiaca neprenášajú. Keď sa minú,  
scenáre sa zastavia.  

![Plátno scenára v Make s ľavým menu a spodnou lištou](data/platno.png)  
*Obrázok 2: Ľavé menu, plátno s modulmi a spodná lišta. Čísla  
v bublinách ukazujú počet spracovaných bundlov.  
Zdroj: help.make.com/step-7-test-the-final-scenario.*  

### Práca v editore

- **veľké +** pridá prvý modul, **malé +** vpravo od modulu ďalší,  
- **Save** v nastaveniach modulu potvrdí nastavenia jedného modulu,  
- **Save** v spodnej lište uloží celý scenár,  
- **Run once** spustí scenár raz na skúšku,  
- **hodiny** pri prvom module nastavia plán,  
- **prepínač Inactive → Active** zapne scenár podľa plánu.  

> **Pozor:** Make neukladá automaticky. Ak zatvoríte kartu s neuloženými  
> zmenami, práca sa stratí.  

Predvolený plán nového scenára je **každých 15 minút**. Pred zapnutím  
ho vždy skontrolujte, inak scenár beží 96-krát denne.  

![Panel Schedule settings s intervalom 15 minút](data/plan.png)  
*Obrázok 3: Nastavenie plánu. Zdroj: help.make.com/schedule-a-scenario.*  

### Bubliny po behu

Po každom behu sa nad modulmi objavia bubliny s číslom. Kliknutím na  
bublinu uvidíte vstup (**Input**) a výstup (**Output**) modulu. To je  
hlavný nástroj na hľadanie chýb.  

![Panel modulu: INPUT, OUTPUT, Credit usage](data/panel-modulu.png)  
*Obrázok 4: Panel modulu po behu s Input, Output a spotrebou kreditov.  
Zdroj: help.make.com/step-7-test-the-final-scenario.*  

## 4. Claude v Make

Na začiatok stačí modul **Anthropic Claude → Simple Text Prompt**.  
Nepotrebuje účet u Anthropicu ani API kľúč a platí sa kreditmi z plánu  
Make. Na bezplatnom pláne ponúka modely Haiku, ktoré sú na krátke úlohy  
rýchle a lacné.  

Vlastný API kľúč z console.anthropic.com sa oplatí až pri pravidelnom  
používaní alebo pri silnejších modeloch. Tokeny potom platíte priamo  
Anthropicu. Predplatné claude.ai (Pro, Max) API nezahŕňa.  

Pri promptoch platí jedno pravidlo: žiadajte **presný formát** výstupu,  
napríklad „Vráť iba HTML“, „Vráť iba JSON“ alebo „Nepoužívaj úvodzovky“.  

## 5. Workflow, agent a webhook

**Scenár (workflow)** ide vždy rovnakou cestou, ktorú ste nakreslili.  
**Agent** dostane cieľ a nástroje a cestu si volí sám.  

|  | Workflow (scenár) | AI agent |  
| --- | --- | --- |  
| Postup určuje | vy, pri návrhu | AI, pri každom behu |  
| Predvídateľnosť | vysoká | nižšia |  
| Cena | pevný počet kreditov | podľa rozhodnutí agenta |  
| Vhodné na | jasný opakovaný postup | postup podľa obsahu |  

AI v scenári ešte neznamená agenta. V oboch príkladoch Claude píše text,  
ale poradie krokov je pevné, takže ide o workflow. Začnite scenárom  
a agenta použite až vtedy, keď pevný postup nestačí.  

- **Agent** v Make je modul **Make AI Agent → Run an agent**. Jeho  
  nástrojmi môžu byť vaše scenáre s plánom **On demand**, ktoré končia  
  modulom **Scenarios → Return output**.  
- **MCP Toolboxes** sprístupnia vybrané scenáre AI asistentom, napríklad  
  aplikácii Claude. Asistent dostane iba nástroje, ktoré mu povolíte.  
- **Webhook** je URL adresa, ktorá spustí scenár okamžite, keď na ňu  
  iná aplikácia pošle dáta. Nemusíte čakať na plán.  

> **Jednoducho povedané:** plán je, ako keby ste každých 15 minút  
> otvárali dvere a pozerali, či niekto neprišiel. Webhook je zvonček.  

## 6. Chyby, história a záloha

**Error handler** zachytí chybu jedného modulu, aby nezastavila celý  
scenár. Pridáte ho pravým klikom na modul → **Add error handler**.  

| Handler | Kedy použiť |  
| --- | --- |  
| Retry | dočasný výpadok služby alebo limit |  
| Skip | jeden pokazený záznam v dávke |  
| Resume | chýbajúcu hodnotu viete nahradiť |  
| Rollback | zápis, ktorý sa nesmie rozpadnúť |  

- Záložka **History** ukazuje všetky behy, ich stav (Success, Warning,  
  Error) a spotrebu kreditov. Pri chybe pomôže **Explain error**.  
- Pred väčšou úpravou si uložte verziu: šípka pri **Save** → **Save a  
  version**.  
- **Export blueprint** (tri bodky vpravo hore) uloží scenár ako súbor  
  JSON. Spojenia sa neprenášajú, po importe ich treba znova pripojiť.  

## 7. Bezpečnosť

- **Kľúče a tokeny** patria do spojení v Make, nikdy do promptu. Token  
  Telegram bota je heslo.  
- **Osobné údaje** z tabuliek a e-mailov posielate modelu. Nepúšťajte  
  do promptu rodné čísla ani zdravotné údaje.  
- **Vloženie pokynu:** cudzí text z RSS alebo e-mailu môže obsahovať  
  vetu „ignoruj predošlé pokyny“. AI krok preto nesmie sám odosielať  
  peniaze, mazať dáta ani meniť oprávnenia.  
- **Odchádzajúce správy** posielajte najprv iba sebe alebo ako koncept  
  (**Gmail → Create a Draft**), kým scenár nevyladíte.  
- **Plán** je najčastejšia príčina vyčerpaných kreditov. Pred zapnutím  
  ho nastavte a sledujte históriu behov.  

## 8. Príklady

Oba príklady sú ukážkou vzoru **zdroj dát → Claude → výstup**.  

| Príklad | Scenár | Čo sa naučíte |  
| --- | --- | --- |  
| A: Porekadlá | Sheets → Claude → Sheets → Telegram | filter, zápis |  
| B: Správy | RSS → Text aggregator → Claude → Gmail | agregácia |  

### Postup pri každom module

1. Pridajte modul a vyplňte nastavenia.  
2. Hodnoty z predchádzajúcich modulov vkladajte z mapovacieho panela:  
   kliknite do poľa, vpravo sa otvorí panel, kliknite na položku.  
3. Ak položku nevidíte, spustite **Run once**, aby Make načítal skutočné  
   výstupné polia, alebo použite **Search items**. Panel ukazuje iba  
   moduly, ktoré sú na trase **pred** aktuálnym modulom.  
4. Kliknite na **Save** v module a nakoniec na **Save** v spodnej lište.  

### Príklad A: Dopĺňanie porekadiel

**Scenár:** Google Sheets (Search Rows) → filter → Claude →  
Google Sheets (Update a Row) → Text aggregator → Telegram  

**Čo robí:**  

1. V tabuľke je v stĺpci **A (Text)** začiatok porekadla, napríklad  
   „Kto druhému jamu kope“. Stĺpec **B (Proverb)** je prázdny.  
2. Make načíta najviac 10 riadkov a filter prepustí iba tie, kde je  
   stĺpec B prázdny.  
3. Claude Haiku doplní celé porekadlo.  
4. Výsledok sa zapíše do stĺpca B toho istého riadku, takže pri ďalšom  
   behu sa riadok preskočí.  
5. Hotové porekadlá sa spoja do jedného textu a prídu na Telegram.  

**Príprava:** Google tabuľka **pojmy** s hárkom **Sheet2**. V prvom  
riadku sú hlavičky `Text` (A) a `Proverb` (B):  

| Text | Proverb |  
| --- | --- |  
| Bez práce |  |  
| Lepší vrabec v hrsti |  |  
| Kto druhému jamu kope |  |  
| Ráno múdrejšie | Ráno múdrejšie večera. |  

Posledný riadok je už hotový, filter ho nepustí ďalej. Stĺpec B musí  
byť pri nedokončených úplne prázdny, bez medzier.  

#### Krok 1: Google Sheets › Search Rows

1. **Create a new scenario** → veľké **+** → **Google Sheets** →  
   **Search Rows**.  
2. Nastavenia:  

| Pole | Hodnota |  
| --- | --- |  
| Connection | vaše Google pripojenie |  
| Search Method | Select from My Drive |  
| Spreadsheet Name | pojmy |  
| Sheet Name | Sheet2 |  
| Table contains headers | Yes |  
| Column range | A-BZ |  
| Filter, Order by | prázdne |  
| Sort order | Ascending |  
| Limit | 10 |  

3. Pravým klikom spustite **Run this module only**, aby Make poznal  
   polia tabuľky. Zopakujte to po každej zmene hlavičiek.  

#### Krok 2: Anthropic Claude › Simple Text Prompt

1. Malé **+** za modulom 1 → **Anthropic Claude** → **Simple Text  
   Prompt**.  
2. Nastavenia:  

| Pole | Hodnota |  
| --- | --- |  
| Model | Claude Haiku 5.5 |  
| Text Prompt | pozri nižšie |  

```text
Finish the given proverb {1. Text (A)} Return the whole proverb.
Do not use quotes.
```

Namiesto `{1. Text (A)}` vložte z mapovacieho panela štítok  
**Text (A)** z modulu 1.  

#### Krok 3: Filter medzi modulom 1 a 2

Kliknite na spojnicu medzi modulmi 1 a 2 → **Set up a filter**:  

| Pole | Hodnota |  
| --- | --- |  
| Label | Only unfinished |  
| Condition | `1. Proverb (B)` |  
| Operator | Basic operators: **Does not exist** |  

Ak filter nepustí nič ani pri prázdnych bunkách, skontrolujte, či  
v bunke nie je medzera.  

#### Krok 4: Google Sheets › Update a Row

1. Malé **+** za Claude → **Google Sheets** → **Update a Row**.  
2. Nastavenia:  

| Pole | Hodnota |  
| --- | --- |  
| Connection | vaše Google pripojenie |  
| Search Method | Search by path |  
| Drive | My Drive |  
| Spreadsheet Name | `/ pojmy` |  
| Sheet Name | Sheet2 |  
| Row number | `1. Row number` |  
| Table contains headers | Yes |  
| Use column headers as IDs | No |  
| Text (A) | `1. Text (A)` |  
| Proverb (B) | `{ID Claude modulu}. Result` |  
| ostatné stĺpce | prázdne |  

> **Prečo `1. Row number`?** Search Rows vracia pri každom riadku aj  
> jeho číslo v tabuľke. Odpoveď Clauda sa tak zapíše presne do riadku,  
> z ktorého pochádzal začiatok porekadla.  

#### Krok 5: Tools › Text aggregator

1. Malé **+** za Update a Row → **Tools** → **Text aggregator**.  
2. **Source Module:** Google Sheets – Search Rows [1].  
3. **Text:** `{ID Claude modulu}. Result`.  
4. **Show advanced settings** → **Row separator:** New row.  

#### Krok 6: Telegram Bot › Send a Text Message or a Reply

1. Malé **+** za agregátorom → **Telegram Bot** → **Send a Text Message  
   or a Reply**.  
2. **Connection:** token vášho bota (postup nižšie).  
3. **Chat ID:** vaše číselné ID (nie @username).  
4. **Text:** „Dokončené porekadlá:“, prázdny riadok a štítok  
   `{ID agregátora}. text`.  

**Ako získať token a Chat ID:**  

1. V Telegrame otvorte **@BotFather**, pošlite `/newbot` a zadajte meno  
   a username končiace na `bot`.  
2. BotFather vráti **token** v tvare `123456789:AAH...`. Skopírujte ho  
   a nikomu ho neukazujte.  
3. Otvorte chat so svojím botom a stlačte **Start**. Bez toho vám bot  
   nemôže písať.  
4. Otvorte **@userinfobot**, stlačte **Start** a skopírujte číslo pri  
   **Id**. To je vaše Chat ID.  
5. V Make pri **Connection** kliknite na **Add** a vložte token.  

#### Krok 7: Test a plán

1. Do stĺpca A napíšte niekoľko začiatkov porekadiel, stĺpec B nechajte  
   prázdny.  
2. Kliknite na **Run once**. Pri troch nedokončených riadkoch majú  
   bubliny ukázať: Search Rows 1, Claude 3, Update a Row 3, Text  
   aggregator 1, Telegram 1.  
3. Skontrolujte, či sa doplnil stĺpec B a prišla správa na Telegram.  
4. Spustite scenár znova. Filter nepustí nič a správa nepríde. To je  
   správny výsledok.  
5. Na hodinách modulu 1 nastavte **At regular intervals** → **15  
   minutes**, uložte scenár a prepnite **Inactive → Active**.  

> **Pozor na kredity:** aj prázdny beh stojí kredit za Search Rows.  
> Pri pláne každých 15 minút je to okolo 2 900 kreditov mesačne, čo  
> bezplatný plán (1 000 kreditov) nepokryje. Na bezplatnom pláne  
> spúšťajte scenár raz za hodinu alebo raz denne.  

Jeden beh s tromi novými riadkami stojí okolo 10 kreditov plus  
tokeny za Claude. Správa na Telegrame môže mať najviac 4 096 znakov,  
preto pri veľkej tabuľke ponechajte **Limit** v Search Rows.  

### Príklad B: Prehľad správ zo sveta

**Scenár:** RSS → Text aggregator → Claude → Gmail  

**Čo robí:**  

1. Stiahne 10 najnovších správ z RSS kanála Pravdy, rubrika Svet.  
2. Spojí ich do jedného textu.  
3. Claude vyberie 5 najdôležitejších a napíše prehľad v slovenčine ako  
   HTML.  
4. Prehľad príde e-mailom.  

**Príprava:** spojenia v Make pre Anthropic Claude a Gmail.  

#### Krok 1: RSS › Retrieve RSS feed items

1. Nový scenár → veľké **+** → **RSS** → **Retrieve RSS feed items**.  
2. Nastavenia (zapnite **Show advanced settings**):  

| Pole | Hodnota |  
| --- | --- |  
| URL | `https://spravy.pravda.sk/svet/rss/xml` |  
| User name, Password | prázdne |  
| Date from, Date to | prázdne |  
| Maximum number of returned items | 10 |  
| Request compressed content | Yes |  

3. Spustite **Run once**, aby mapovací panel poznal polia feedu.  

Pre domáce správy zmeňte v URL `svet` na `domace`.  

#### Krok 2: Tools › Text aggregator

RSS vráti 10 článkov ako 10 bundlov. Bez agregátora by sa Claude aj  
Gmail spustili 10-krát a prišlo by 10 e-mailov.  

1. Malé **+** → **Tools** → **Text aggregator**.  
2. Nastavenia (zapnite **Show advanced settings**):  

| Pole | Hodnota |  
| --- | --- |  
| Source Module | RSS – Retrieve RSS feed items [1] |  
| Row separator | New row |  
| Group by | prázdne |  
| Stop processing after an empty aggregation | nezaškrtnuté |  
| Text | `1. Title` \| `1. Description` \| `1. URL` |  

> **Pozor:** bez `1. URL` Claude nedostane odkazy na články a v prehľade  
> ich vynechá alebo si ich vymyslí. Medzi polia vložte ` | `, inak sa  
> texty zlejú dokopy.  

Výstupom je jeden bundle s položkou **text**, ktorá obsahuje všetky  
články pod sebou.  

#### Krok 3: Anthropic Claude › Simple Text Prompt

1. Malé **+** → **Anthropic Claude** → **Simple Text Prompt**.  
2. **Model:** Claude Haiku 5.5.  
3. **Text Prompt:** najprv vložte z mapovacieho panela položku **text**  
   pod *Tools [2] – Text aggregator*. Zobrazí sa ako štítok `2. text`.  
   Potom dopíšte zvyšok:  

```text
{2. text} Tu sú dnešné zahraničné správy z Pravdy

Vyber 5 najdôležitejších správ a napíš krátky prehľad v slovenčine.
Pri každej uveď nadpis, jednu-dve vety o tom, o čom správa je,
a odkaz. Formátuj ako jednoduché HTML (<h3>, <p>, <a href>).
Vráť iba HTML.
```

#### Krok 4: Gmail › Send an email

1. Malé **+** → **Gmail** → **Send an email**.  
2. Nastavenia:  

| Pole | Hodnota |  
| --- | --- |  
| Connection | vaše Gmail pripojenie |  
| To | adresa príjemcu |  
| Subject | `Spravy zo sveta, pravda, ` a dátum (pozri nižšie) |  
| Body type | Raw HTML |  
| Content | `3. Result` |  
| Attachments | žiadne |  

**Dátum v predmete:** za text v poli Subject otvorte v mapovacom paneli  
kartu s kalendárom (dátumové funkcie) → **formatDate**. Do prvej časti  
vložte **now** z karty s ozubeným kolieskom a ako formát napíšte  
`D. M. YYYY`. Výsledok vyzerá takto:  

```text
Spravy zo sveta, pravda, {{formatDate(now; "D. M. YYYY")}}
```

> **Tip:** kým si nie ste istí výstupom AI, použite **Gmail → Create  
> a Draft**. E-mail vznikne, ale odíde až po vašej kontrole.  

#### Krok 5: Test a plán

1. Kliknite na **Run once**. Pri moduloch sa objavia zelené fajky  
   a počet spracovaných bundlov: RSS 10, agregátor 1, Claude 1, Gmail 1.  
2. Skontrolujte doručený e-mail: formátovanie a odkazy.  
3. Na hodinách RSS modulu nastavte **Every day** o 7:00. Pri  
   predvolených 15 minútach by prišlo 96 takmer rovnakých e-mailov  
   denne.  
4. Uložte scenár a prepnite **Inactive → Active**.  

Jeden beh stojí niekoľko kreditov plus tokeny za Claude. Pri dennom  
pláne sa scenár pohodlne zmestí do bezplatného plánu.  

## 9. Časté chyby a ich hľadanie

Väčšina chýb vzniká pri mapovaní dát medzi modulmi. Nájdete ich tak, že  
prejdete bubliny modul po module:  

1. Spustite **Run once**.  
2. Otvorte bublinu prvého modulu a pozrite **Output**.  
3. Pokračujte ďalším modulom: najprv jeho **Input**, potom **Output**.  
4. Kde sa dáta stratia alebo zmenia, tam je chyba.  

**Reálny prípad z príkladu B:** e-mail prišiel, ale Claude v ňom písal,  
že mu chýba zoznam správ. Output RSS aj agregátora bol v poriadku, Input  
Claude modulu bol prázdny. V prompte bol ručne napísaný text `{{...}}`  
namiesto štítku. Oprava: prompt vymazať, kliknutím vložiť štítok  
**text** a až potom dopísať zvyšok.  

| Problém | Riešenie |  
| --- | --- |  
| V mapovacom paneli chýba položka | **Run once**, skontrolovať prepojenie |  
| AI nemá dáta | namapovať štítok cez panel, nie ručne |  
| Príde 10 e-mailov | pridať Text aggregator pred Claude |  
| E-mail bez odkazov | pridať `1. URL` do Text aggregatora |  
| Príliš veľa e-mailov | zmeniť plán na raz denne |  
| Stále tie isté riadky (A) | filter Does not exist, mapovanie Row number |  
| Zápis do zlého riadku (A) | Row number mapovať zo Search Rows |  
| Zmeny zmizli | **Save** v spodnej lište |  
| Chyba pripojenia Google | znova autorizovať pripojenie |  
| Telegram: Unauthorized | neplatný token, vytvoriť nové spojenie |  
| Telegram: chat not found | stlačiť Start u bota, overiť Chat ID |  

## 10. Úlohy na precvičenie

1. Postavte príklad A a pridajte do tabuľky riadok s už vyplneným  
   stĺpcom B. Overte, že ho filter preskočí.  
2. V príklade A vymeňte Telegram za Gmail a pošlite si súhrn e-mailom.  
3. Upravte príklad A pre vlastnú tabuľku, napríklad s otázkami do testu  
   namiesto porekadiel.  
4. Postavte príklad B a najprv spustite iba RSS modul. Spočítajte bundly  
   v Outpute a vysvetlite, prečo treba agregátor.  
5. V príklade B zmeňte prompt na „Vyber správy o ekonomike“ a porovnajte  
   výsledky.  
6. Pridajte do príkladu B druhý zdroj, rubriku `domace`, a nechajte  
   Clauda napísať prehľad z oboch.  
7. Zapíšte si, koľko kreditov spotreboval jeden beh príkladu B,  
   a vypočítajte spotrebu za mesiac pri dennom pláne.  
8. Pridajte na modul Claude error handler **Resume** s náhradnou vetou  
   a overte, že scenár dobehne aj bez odpovede modelu.  
9. Vyexportujte blueprint príkladu B a naimportujte ho do nového  
   scenára. Čo musíte doplniť, aby bežal?  
10. Navrhnite na papieri scenár z vašej práce: spúšťač, kroky, úlohu AI  
    a kam ide výsledok.  

## 11. Ťahák

**Postup pri každom scenári:** pridaj modul → Save modulu → Run once →  
skontroluj bublinu → ďalší modul → Save scenára → nastav plán → Active.  

**Päť pravidiel:**  

1. Zátvorky `{{ }}` nikdy nepíšte ručne, dáta vkladajte kliknutím  
   v mapovacom paneli.  
2. Správne namapované dáta vyzerajú ako farebný štítok.  
3. Veľa bundlov a jeden výsledok znamená agregátor.  
4. Pred zapnutím vždy nastavte plán, predvolený je každých 15 minút.  
5. Od AI žiadajte presný formát: „Vráť iba HTML“, „Nepoužívaj  
   úvodzovky“.  

| Modul | Na čo |  
| --- | --- |  
| Anthropic Claude → Simple Text Prompt | AI krok bez API kľúča |  
| RSS → Retrieve RSS feed items | načítanie článkov z webu |  
| Tools → Text aggregator | spojenie bundlov do jedného textu |  
| Google Sheets → Search Rows | čítanie riadkov tabuľky |  
| Google Sheets → Update a Row | zápis späť do riadku |  
| Gmail → Send an email / Create a Draft | e-mail alebo koncept |  
| Telegram Bot → Send a Text Message or a Reply | správa cez bota |  

**Užitočné funkcie:** `now` (aktuálny čas),  
`formatDate(now; "D. M. YYYY")` (dátum v slovenskom tvare).  

## 12. Slovníček

| Anglicky | Slovensky | Význam |  
| --- | --- | --- |  
| scenario | scenár | celá automatizácia na plátne |  
| module | modul | jeden krok scenára |  
| trigger | spúšťač | modul, ktorý rozhoduje o štarte |  
| bundle | balíček dát | jeden záznam, ktorý modul spracuje |  
| mapping | mapovanie | vkladanie výstupov do polí |  
| connection | spojenie | uložené prihlásenie do aplikácie |  
| credit | kredit | jednotka spotreby v pláne Make |  
| aggregator | agregátor | spojí viac bundlov do jedného |  
| filter | filter | podmienka, ktorá pustí alebo zastaví bundle |  
| webhook | webhook | URL, ktorá spustí scenár udalosťou |  
| error handler | chybová vetva | modul, ktorý zachytí chybu |  
| blueprint | blueprint | scenár uložený ako súbor JSON |  
| agent | agent | AI, ktorá si sama volí nástroje a postup |  
| prompt | pokyn | zadanie pre model |  
| token | token | najmenšia jednotka textu pre model |  

## Zdroje

- Make – kredity: help.make.com/credits  
- Make – plánovanie scenára: help.make.com/schedule-a-scenario  
- Make – cenník a limity plánov: make.com/pricing  
- Make – aplikácia Anthropic Claude: apps.make.com/anthropic-claude  
- Make – moduly Google Sheets: apps.make.com/google-sheets-modules  
- Make – moduly Telegram Bot: apps.make.com/telegram  
- Make – error handlery: help.make.com/Overview-of-error-handling  
- Make – webhooky: help.make.com/webhooks  
- Make – AI agenti: help.make.com/create-your-first-ai-agent  
- Make – MCP Toolboxes: make.com/how-to-guides/mcp-toolboxes  
- Obrázky 1 až 4: Make Help Center (help.make.com), ilustrácia  
  rozhrania.  
- Pravda – RSS kanály: spravy.pravda.sk
