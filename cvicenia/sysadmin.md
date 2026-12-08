# AI agenti a správa Windows

AI agent nielen odpovedá na otázky. Dokáže na vašom počítači sám spúšťať príkazy, napríklad v PowerShelli, čítať ich výstup a rozhodnúť sa, čo urobí ďalej. Preto je vhodný na bežnú správu a údržbu systému.

Stačí napísať, čo chcete zistiť. Agent si vyberie príkaz, spustí ho a výsledok vám vysvetlí.

## Ako to funguje

1. Napíšete úlohu bežnou rečou: „Koľko mám voľného miesta na disku?“
2. Agent navrhne príkaz, napríklad `Get-PSDrive -PSProvider FileSystem`.
3. Pred spustením sa vás môže opýtať na povolenie.
4. Prečíta výsledok a zhrnie ho. Ak treba, pokračuje ďalším krokom.

## Bezpečnosť

- **Prompty, ktoré len čítajú údaje, sú bezpečné.** Agent nič nemení, iba zisťuje informácie.
- **Pri úlohách so znakom ⚠️ agent niečo mení:** maže, inštaluje alebo upravuje nastavenia. Vždy si najprv vypýtajte plán a skontrolujte, čo agent chce spraviť.
- Kým si nie ste istí, čo agent robí, nepovoľujte mu všetko automaticky.

## Príklady promptov

### Systém a hardvér
- Koľko mám RAM a koľko je práve voľnej?
- Koľko voľného miesta je na mojich diskoch? Ukáž to v tabuľke.
- Akú verziu Windows mám a aký mám procesor?
- Ako dlho beží počítač od posledného reštartu?
- Aký je stav batérie a aké je jej opotrebenie?

### Výkon a procesy
- Ktorých 10 procesov zaberá najviac pamäte?
- Prečo je môj počítač pomalý? Pozri CPU, RAM a disk.
- Ktoré programy sa spúšťajú pri štarte Windows?

### Disk a súbory
- Nájdi 20 najväčších súborov v mojom profile.
- Koľko miesta zaberá priečinok Temp?
- ⚠️ Usporiadaj priečinok Stiahnuté podľa typu súborov. Najprv mi ukáž plán.

### Sieť
- Aká je moja lokálna a verejná IP adresa?
- Som pripojený na internet? Otestuj odozvu.
- Ktorý program používa port 8080?

### Bezpečnosť a údržba
- Je zapnutý Windows Defender a firewall?
- Ktoré aktualizácie boli nainštalované za posledný mesiac?
- Zhrň chyby zo systémového denníka udalostí za posledných 24 hodín.
- Skontroluj stav mojich diskov (SMART).

### Softvér
- Aké programy mám nainštalované?
- Ktoré programy majú novšiu verziu cez winget?
- ⚠️ Nainštaluj mi 7-Zip cez winget.

### Zložitejšie úlohy
- Vytvor HTML report o stave počítača: hardvér, disky, RAM, sieť a top procesy.
- Sprav zdravotnú prehliadku počítača a ohodnoť ho známkou 1 až 10.
- ⚠️ Napíš skript, ktorý každý deň zapíše voľné miesto na disku do CSV, a naplánuj ho.

## Tipy

- **Píšte konkrétne.** Prompt „Ukáž top 10 procesov podľa RAM v tabuľke“ dá lepší výsledok ako „Čo beží?“.
- **Pýtajte sa prečo.** „Vysvetli mi, čo robí tento príkaz“ je dobrý spôsob, ako sa naučiť PowerShell.
- **Pri zmenách chcite najprv plán.** Napríklad: „Najprv mi ukáž, čo chceš spraviť.“
- **Skúšajte otvorené úlohy.** Pri prompte „Prečo mi nejde internet?“ uvidíte, ako agent postupuje krok za krokom.
