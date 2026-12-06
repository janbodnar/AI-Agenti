# CLAUDE.md v podpriečinkoch – cvičenia pre začiatočníkov

## Čo je CLAUDE.md

> **CLAUDE.md je lístok s pokynmi nalepený na dverách priečinka.** Keď agent  
> vojde do priečinka, prečíta si lístok a správa sa podľa neho.

- Lístok v **hlavnom priečinku** projektu platí všade.
- Lístok v **podpriečinku** platí iba v ňom a dopĺňa lístok z hlavného  
  priečinka.
- **AGENTS.md** je ten istý lístok pre iných AI asistentov (napr. ChatGPT  
  Codex, Cursor).

## Kedy sa lístok z podpriečinka načíta

Claude spúšťame v **hlavnom priečinku projektu** (napr. `cvicenie1/`).

- CLAUDE.md v hlavnom priečinku sa načíta **hneď pri štarte**.
- CLAUDE.md v podpriečinku sa načíta **až vtedy, keď agent prečíta nejaký  
  súbor v tom podpriečinku**.

Nestačí agentovi povedať, aby išiel do priečinka:

| Čo urobíte | Načíta sa lístok z podpriečinka? |
|---|---|
| „Prepni sa do priečinka s-pokynmi“ | Nie je to isté |
| „Pozri, čo je v priečinku s-pokynmi“ | Nie je to isté (iba zoznam súborov) |
| „Prečítaj s-pokynmi/otazka.txt …“ | **Áno** |
| Odkaz na súbor `@s-pokynmi/otazka.txt` | Pravdepodobne áno, overte cez `/memory` |
| Odkaz priamo na lístok `@s-pokynmi/CLAUDE.md` | Áno, ale lístok tým načítate ručne |

**Pravidlo pre prompty:** v prompte vždy spomeňte **konkrétny súbor** v  
podpriečinku, napríklad „Prečítaj s-pokynmi/otazka.txt a odpoveď ulož do …“.

## Tri dôležité tipy

1. **`/memory`** ukáže, ktoré lístky sú práve načítané. Pozrite sa pred úlohou  
   aj po nej. Lístok z podpriečinka sa v zozname objaví až po prečítaní  
   súboru.
2. **`/clear` medzi pokusmi.** Načítaný lístok zostane agentovi v pamäti až do  
   konca rozhovoru. Bez `/clear` by ho mohol použiť aj pri odpovedi v inom  
   priečinku.
3. **V lístku napíšte, kde pravidlá platia.** Formulácia „Pre prácu v tomto  
   priečinku: …“ pomáha, aby agent pokyny nepoužíval aj mimo priečinka.

> Správanie sa môže medzi verziami Claude Code meniť. Pred školením si  
> cvičenia vyskúšajte na verzii, ktorú budete používať.

---

## Cvičenie 1: Pred a po

**Cieľ:** rovnaká otázka, iná odpoveď. Jediný rozdiel je v lístku.

```
cvicenie1/
├── bez-pokynov/
│   └── otazka.txt
└── s-pokynmi/
    ├── CLAUDE.md
    └── otazka.txt
```

**bez-pokynov/otazka.txt** aj **s-pokynmi/otazka.txt:**
```
Čo je to inflácia?
```

**s-pokynmi/CLAUDE.md:**
```
Pre prácu v tomto priečinku:
Odpovedaj po slovensky, maximálne 5 viet,
jednoduchými slovami, ako keby si vysvetľoval babke.
```

**Postup (Claude spustený v `cvicenie1/`):**

1. `Prečítaj bez-pokynov/otazka.txt a odpoveď ulož do bez-pokynov/odpoved.md`
2. `/clear`
3. `Prečítaj s-pokynmi/otazka.txt a odpoveď ulož do s-pokynmi/odpoved.md`
4. `/memory` a overte, že je načítaný `s-pokynmi/CLAUDE.md`.

**Čo sledovať:** otvorte oba súbory `odpoved.md` vedľa seba a porovnajte ich  
dĺžku a jazyk.

---

## Cvičenie 2: Domov a práca

**Cieľ:** pokyn z hlavného priečinka platí všade, tón sa mení podľa  
podpriečinka.

```
moje-veci/
├── CLAUDE.md
├── osobne/
│   ├── CLAUDE.md
│   └── zadanie.txt
└── praca/
    ├── CLAUDE.md
    └── zadanie.txt
```

**moje-veci/CLAUDE.md:**
```
Volám sa Peter Novák, bývam v Žiline.
```

**osobne/CLAUDE.md:**
```
Pre prácu v tomto priečinku:
Tykaj, píš priateľsky a uvoľnene, môžeš použiť emoji.
```

**praca/CLAUDE.md:**
```
Pre prácu v tomto priečinku:
Píš formálne, vykaj, žiadne emoji.
Podpis: Ing. Peter Novák, obchodné oddelenie.
```

**osobne/zadanie.txt:**
```
Napíš pozvánku pre kamarátov na oslavu mojich 40. narodenín,
sobota 14. marca o 18:00 u mňa doma.
```

**praca/zadanie.txt:**
```
Napíš e-mail kolegom, že sa ospravedlňujem z porady v utorok
o 10:00, pretože som u klienta.
```

**Postup (Claude spustený v `moje-veci/`):**

1. `Prečítaj osobne/zadanie.txt a výsledok ulož do osobne/pozvanka.md`
2. `/clear`
3. `Prečítaj praca/zadanie.txt a výsledok ulož do praca/email.md`

**Čo sledovať:**
- Oba texty vedia, že ide o Petra zo Žiliny (lístok z hlavného priečinka).
- Pozvánka je priateľská s emoji, e-mail je formálny s podpisom (lístky z  
  podpriečinkov).

---

## Cvičenie 3: Kto vyhrá? (hádanka)

**Cieľ:** čo sa stane, keď si lístky protirečia.

```
hadanka/
├── CLAUDE.md
├── otazka.txt
└── podrobne/
    ├── CLAUDE.md
    └── otazka.txt
```

**hadanka/CLAUDE.md:**
```
Odpovedaj veľmi stručne, jednou vetou.
```

**podrobne/CLAUDE.md:**
```
Pre prácu v tomto priečinku:
Odpovedaj podrobne, aspoň 10 viet.
```

**otazka.txt** aj **podrobne/otazka.txt:**
```
Prečo je obloha modrá?
```

**Postup (Claude spustený v `hadanka/`):**

1. `Prečítaj otazka.txt a odpoveď ulož do odpoved.md` (kontrola: jedna veta)
2. `/clear`
3. **Najprv nechajte účastníkov tipovať:** ktorý pokyn vyhrá v podpriečinku?
4. `Prečítaj podrobne/otazka.txt a odpoveď ulož do podrobne/odpoved.md`

**Ponaučenie:**
- Pokyn bližšie k súboru zvyčajne vyhrá.
- Istejšie je napísať to výslovne, napríklad: „Toto pravidlo platí namiesto  
  pravidla o stručnosti z hlavného priečinka.“
- Skúste lístok upraviť týmto spôsobom a pokus zopakujte.

---

## Cvičenie 4: Prekladateľská kancelária

**Cieľ:** krátky príkaz „prelož“ a priečinok sám určí jazyk aj štýl.

```
preklady/
├── CLAUDE.md
├── anglictina/
│   ├── CLAUDE.md
│   └── text.txt
└── nemcina/
    ├── CLAUDE.md
    └── text.txt
```

**preklady/CLAUDE.md:**
```
Prekladaj iba text. Nič nepridávaj, nevysvetľuj, nekomentuj.
```

**anglictina/CLAUDE.md:**
```
Pre prácu v tomto priečinku:
Prekladaj do britskej angličtiny.
```

**nemcina/CLAUDE.md:**
```
Pre prácu v tomto priečinku:
Prekladaj do nemčiny, oslovenie Sie.
```

**anglictina/text.txt** aj **nemcina/text.txt:**
```
Dobrý deň,
ďakujeme za Vašu objednávku. Tovar Vám odošleme do troch pracovných dní.
S pozdravom
Peter Novák
```

**Postup (Claude spustený v `preklady/`):**

1. `Prelož anglictina/text.txt a preklad ulož do anglictina/preklad.md`
2. `/clear`
3. `Prelož nemcina/text.txt a preklad ulož do nemcina/preklad.md`

**Čo sledovať:**
- V promptoch nie je ani slovo o jazyku, napriek tomu je každý preklad v  
  správnom jazyku.
- Preklady neobsahujú žiadne komentáre navyše (lístok z hlavného priečinka).

**Bonus:** zopakujte krok 3 **bez** `/clear`. Agent má v pamäti oba lístky.  
Pomôže formulácia „Pre prácu v tomto priečinku“, aby ich nepomiešal?

---

## Odporúčaný priebeh (cca 50 minút)

| Čas | Časť |
|---|---|
| 5 min | Vysvetlenie analógie s lístkom na dverách |
| 5 min | Kedy sa lístok načíta, `/memory`, `/clear` |
| 10 min | Cvičenie 1 – Pred a po |
| 10 min | Cvičenie 2 – Domov a práca |
| 10 min | Cvičenie 3 – Kto vyhrá? |
| 10 min | Cvičenie 4 – Prekladateľská kancelária |

## Alternatíva: spustenie priamo v podpriečinku

```bash
cd cvicenie1/s-pokynmi
claude
```

Lístok sa vtedy načíta hneď pri štarte spolu s lístkami z nadradených  
priečinkov. Je to jednoduchšie, ale účastníci neuvidia, ako sa lístok načíta  
až počas práce.
