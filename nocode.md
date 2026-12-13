# Low-code, no-code a vibe coding

*Verzia 1.0 · stav k decembru 2026. Nástroje sa menia rýchlo, pred  
kurzom si overte ich aktuálnu podobu.*  

## 1. Prečo o tom hovoríme

Kedysi platilo: kto chcel vlastnú aplikáciu, potreboval programátora.  
Dnes máte tri ďalšie cesty, pri ktorých programovať nemusíte vôbec,  
alebo len trochu:  

- **no-code:** aplikáciu poskladáte myšou z hotových blokov,  
- **low-code:** skladáte z blokov a občas dopíšete krátky kód,  
- **vibe coding:** poviete AI, čo chcete, a AI napíše celý program.  

V tejto kapitole si tri pojmy vysvetlíme a potom si vibe coding  
vyskúšate sami. Postavíte šesť malých aplikácií v jazyku Python  
s oknami, tlačidlami a menu. Kód za vás napíše AI.  

## 2. Tri pojmy

### 2.1 No-code: bez kódu

Pracujete v nástroji, ktorý má hotové stavebné bloky: formulár,  
tabuľku, tlačidlo, odoslanie e-mailu. Bloky ťaháte myšou a spájate  
ich. Kód nevidíte a nepíšete.  

Príklady nástrojov: **Make.com** a **Zapier** (automatizácie),  
**Airtable** (databáza ako tabuľka), **Glide** a **Google AppSheet**  
(mobilné aplikácie z tabuľky), **Google Forms** (formuláre).  

Výhoda: rýchly štart, nič nepokazíte. Nevýhoda: urobíte len to, čo  
nástroj ponúka. Keď blok chýba, ďalej sa nedostanete.  

### 2.2 Low-code: trochu kódu

Väčšinu práce robíte tiež myšou, ale na niektorých miestach môžete  
dopísať krátky vzorec alebo kúsok kódu. Tým obídete obmedzenia  
hotových blokov.  

Príklady nástrojov: **Microsoft Power Apps**, **n8n** (automatizácie  
s možnosťou vlastného kódu), firemné platformy **OutSystems** či  
**Mendix**. Aj vzorce v Exceli sú vlastne malé low-code.  

Výhoda: viac možností ako no-code. Nevýhoda: na tie „malé kúsky kódu“  
už potrebujete trochu vedomostí alebo pomoc.  

### 2.3 Vibe coding: AI píše program za vás

Opíšete bežnou rečou, čo má program robiť. AI napíše skutočný kód,  
vy ho spustíte, vyskúšate a poviete, čo zmeniť. Kód nemusíte čítať  
ani mu rozumieť riadok po riadku.  

Pojem vymyslel vo februári 2025 Andrej Karpathy, spoluzakladateľ  
OpenAI. Opísal ho ako spôsob, pri ktorom sa poddáte „vibes“ a takmer  
zabudnete, že nejaký kód existuje. Slovník Collins vybral „vibe  
coding“ za slovo roka 2025.  

Príklady nástrojov: **Claude**, **ChatGPT** a **Gemini** v chate,  
**Claude Code** a **OpenCode** (agent, ktorý sám vytvorí súbory  
a program spustí), **VS Code s Copilotom**, **Cursor**, webové  
nástroje **Lovable**, **Bolt** a **Replit**.  

> **Jednoducho povedané:** Predstavte si, že varíte.  
> No-code je polotovar, ktorý len ohrejete. Low-code je polotovar,  
> ktorý si dochutíte. Vibe coding je kuchár, ktorému poviete, čo  
> chcete, ochutnáte a poviete „trochu viac soli“.  

### 2.4 Porovnanie

| | No-code | Low-code | Vibe coding |  
|---|---|---|---|  
| Ako tvoríte | myšou z blokov | bloky a trochu kódu | slovami v chate |  
| Programovanie | netreba | trochu | netreba |  
| Možnosti | podľa nástroja | širšie | takmer neobmedzené |  
| Výsledok | v nástroji | v nástroji | váš vlastný program |  
| Cena | často mesačne | často mesačne | predplatné AI |  
| Riziko | nízke | stredné | treba testovať |  

### 2.5 Kedy čo použiť

| Situácia | Vhodná cesta |  
|---|---|  
| Nové riadky z formulára posielať do tabuľky | no-code (Make.com) |  
| Firemná aplikácia na schvaľovanie dovoleniek | low-code |  
| Malý pomocník na vlastnom počítači | vibe coding |  
| Jednorazová úprava 300 súborov | vibe coding |  
| Systém, ktorý spracúva peniaze zákazníkov | programátor |  

### 2.6 Silné a slabé stránky vibe codingu

Silné stránky:  

- program presne podľa vašich potrieb, aj keď ho nikto nepredáva,  
- prvá verzia hotová za pár minút,  
- program je váš, na jeho používanie netreba predplatné ani účet.  

Slabé stránky:  

- AI sa mýli a chyby niekedy nie sú vidieť na prvý pohľad,  
- keď kódu nerozumiete, ťažšie odhalíte, čo program naozaj robí,  
- väčší program sa s každou zmenou ťažšie udržiava.  

> **Pozor:** Vibe coding je výborný na malé pomocné programy pre vás  
> a váš tím. Na aplikácie, ktoré pracujú s cudzími osobnými údajmi  
> alebo peniazmi, prizvite programátora.  

## 3. Prečo Python a tkinter

Na príklady použijeme jazyk **Python** a jeho modul **tkinter**.  

- Python je zadarmo a beží na Windows, macOS aj Linuxe.  
- Modul tkinter je súčasťou Pythonu. Vytvára okná, tlačidlá, menu  
  a polia na písanie bez inštalácie čohokoľvek ďalšieho.  
- Program beží na vašom počítači a nič neposiela na internet.  
- AI pozná Python aj tkinter veľmi dobre, takže píše funkčný kód.  

Vyzerá to takto: okno s menu, tlačidlami a zoznamom, aké poznáte  
z bežných programov. Nie je to najmodernejší vzhľad, ale na pomocné  
programy úplne stačí.  

## 4. Príprava krok za krokom

1. Nainštalujte Python zo stránky python.org (sekcia Downloads).  
   Vo Windows pri inštalácii zaškrtnite **Add python.exe to PATH**.  
2. Otvorte terminál (Windows: PowerShell, macOS: Terminál) a overte  
   inštaláciu:  

```text
python --version
```

   Vo Windows funguje aj príkaz `py --version`.  
3. Overte tkinter. Príkaz otvorí malé skúšobné okno:  

```text
python -m tkinter
```

   Na Linuxe môže tkinter chýbať. Doinštalujete ho príkazom  
   `sudo apt install python3-tk`.  
4. Len pre prehliadač obrázkov (príklad 6.4) nainštalujte knižnicu  
   Pillow, ktorá vie čítať fotky vo formáte JPG:  

```text
python -m pip install pillow
```

5. Vytvorte si priečinok, napríklad `kurz-aplikacie`. Doň budete  
   ukladať všetky programy.  

### Ako spustiť program

1. Kód od AI skopírujte do Poznámkového bloku alebo do VS Code.  
2. Uložte ho do priečinka `kurz-aplikacie` s príponou `.py`,  
   napríklad `editor.py`. Pri ukladaní zvoľte kódovanie UTF-8.  
3. V termináli prejdite do priečinka a program spustite:  

```text
cd kurz-aplikacie
python editor.py
```

Ak používate agenta (Claude Code, OpenCode, VS Code s Copilotom),  
súbor vytvorí a spustí on sám. Vy len opíšete, čo chcete.  

## 5. Ako prebieha vibe coding

Vibe coding je kruh, ktorý opakujete, kým nie ste spokojní:  

```mermaid
flowchart LR
    A[1. Opíšete,<br/>čo chcete] --> B[2. AI napíše<br/>kód]
    B --> C[3. Uložíte<br/>a spustíte]
    C --> D[4. Skúšate]
    D --> E[5. Poviete, čo zmeniť,<br/>alebo vložíte chybu]
    E --> B
```

Tri zásady, vďaka ktorým sa vám bude dariť:  

1. **Začnite malým základom.** Najprv program, ktorý vie jednu vec.  
   Ďalšie funkcie pridávajte po jednej.  
2. **Po každej zmene program vyskúšajte.** Keď sa niečo pokazí,  
   viete, ktorá zmena to spôsobila.  
3. **Funkčnú verziu si odložte** (napríklad `editor_v1.py`) skôr, než  
   požiadate o ďalšiu zmenu.  

### Šablóna promptu

Prompty píšeme s XML tagmi z kapitoly o tagoch. Šablónu si uložte  
a pri každej aplikácii vyplňte `<uloha>` a `<funkcie>`.  

```xml
<uloha>
Napíš v Pythone program s oknom v module tkinter, ktorý … .
</uloha>

<funkcie>
- …
- …
</funkcie>

<pravidla>
- Celý program v jednom súbore s názvom … .
- Použi len štandardnú knižnicu Pythonu, ak nenapíšem inak.
- Texty v okne a komentáre v kóde píš po slovensky.
- Súbory čítaj a ukladaj v kódovaní UTF-8.
- Nič nemaž ani neprepisuj bez potvrdenia používateľa.
</pravidla>

<format_vystupu>
Celý kód v jednom bloku a pod ním jednou vetou, ako program spustiť.
</format_vystupu>
```

Keď sa objaví chyba, nepopisujte ju vlastnými slovami. Skopírujte  
celú chybovú hlášku z terminálu:  

```xml
<uloha>
Pri spustení programu sa objavila chyba. Oprav ju a pošli celý
opravený kód.
</uloha>

<chyba>
(sem vložte celú hlášku z terminálu)
</chyba>
```

## 6. Praktické príklady

Príklady idú od najjednoduchšieho po najzložitejší. Pri každom  
nájdete prompt, overený kód, krátke vysvetlenie a nápady, čo pridať.  

| Príklad | Program | Náročnosť | Nové |  
|---|---|---|---|  
| 6.1 | textový editor | ★☆☆ | menu, otváranie a ukladanie súborov |  
| 6.2 | zoznam úloh | ★☆☆ | ukladanie údajov medzi spusteniami |  
| 6.3 | pomodoro časovač | ★★☆ | čas, ktorý beží |  
| 6.4 | prehliadač obrázkov | ★★☆ | externá knižnica Pillow |  
| 6.5 | vyhľadávač súborov so ZIP | ★★★ | prehľadávanie disku, archív |  
| 6.6 | hromadné premenovanie | ★★★ | zmena súborov, bezpečnosť |  

> **Dôležité:** AI vám nikdy nenapíše presne ten istý kód ako tu.  
> Každá odpoveď je trochu iná a to je v poriadku. Kód v tejto kapitole  
> je vyskúšaný. Ak váš program nefunguje, môžete ho s ním porovnať  
> alebo ho použiť ako náhradu.  

### 6.1 Textový editor

Jednoduchý editor ako Poznámkový blok: otvorí, upraví a uloží textový  
súbor. Dole ukazuje číslo riadka a počet slov.  

Prompt:  

```xml
<uloha>
Napíš v Pythone jednoduchý textový editor s oknom v module tkinter.
</uloha>

<funkcie>
- menu Súbor: Nový, Otvoriť, Uložiť, Uložiť ako, Koniec
- klávesové skratky Ctrl+N, Ctrl+O a Ctrl+S
- posuvník a zalamovanie dlhých riadkov
- stavový riadok dole: riadok, stĺpec a počet slov
- hviezdička v názve okna, keď sú zmeny neuložené
- pri zatváraní upozorni na neuložené zmeny
</funkcie>

<pravidla>
- Celý program v jednom súbore editor.py.
- Použi len štandardnú knižnicu Pythonu.
- Texty v okne a komentáre v kóde píš po slovensky.
- Súbory čítaj a ukladaj v kódovaní UTF-8.
</pravidla>

<format_vystupu>
Celý kód v jednom bloku a pod ním jednou vetou, ako program spustiť.
</format_vystupu>
```

Výsledok, súbor `editor.py`:  

```python
import tkinter as tk
from tkinter import filedialog, messagebox


class Editor:
    def __init__(self, root):
        self.root = root
        self.subor = None  # cesta k otvorenému súboru
        root.geometry("800x600")

        # Textové pole s posuvníkom
        ram = tk.Frame(root)
        ram.pack(fill="both", expand=True)
        posuvnik = tk.Scrollbar(ram)
        posuvnik.pack(side="right", fill="y")
        self.text = tk.Text(ram, wrap="word", undo=True,
                            font=("Consolas", 12),
                            yscrollcommand=posuvnik.set)
        self.text.pack(fill="both", expand=True)
        posuvnik.config(command=self.text.yview)

        # Stavový riadok dole
        self.stav = tk.Label(root, anchor="w", padx=5)
        self.stav.pack(fill="x")

        # Menu Súbor
        menu = tk.Menu(root)
        m_subor = tk.Menu(menu, tearoff=False)
        m_subor.add_command(label="Nový", accelerator="Ctrl+N",
                            command=self.novy)
        m_subor.add_command(label="Otvoriť…", accelerator="Ctrl+O",
                            command=self.otvorit)
        m_subor.add_command(label="Uložiť", accelerator="Ctrl+S",
                            command=self.ulozit)
        m_subor.add_command(label="Uložiť ako…", command=self.ulozit_ako)
        m_subor.add_separator()
        m_subor.add_command(label="Koniec", command=self.koniec)
        menu.add_cascade(label="Súbor", menu=m_subor)
        root.config(menu=menu)

        # Klávesové skratky
        root.bind("<Control-n>", lambda e: self.novy())
        root.bind("<Control-o>", lambda e: self.otvorit())
        root.bind("<Control-s>", lambda e: self.ulozit())
        self.text.bind("<KeyRelease>", lambda e: self.obnov_stav())
        root.protocol("WM_DELETE_WINDOW", self.koniec)

        self.obnov_titulok()
        self.obnov_stav()

    def obnov_titulok(self):
        nazov = self.subor or "nový súbor"
        hviezdicka = "*" if self.text.edit_modified() else ""
        self.root.title(f"{hviezdicka}{nazov} – Editor")

    def obnov_stav(self):
        obsah = self.text.get("1.0", "end-1c")
        riadok, stlpec = self.text.index("insert").split(".")
        self.stav.config(text=f"Riadok {riadok}, stĺpec {int(stlpec) + 1}"
                              f"   |   Slov: {len(obsah.split())}")
        self.obnov_titulok()

    def mozem_pokracovat(self):
        """Pri neuložených zmenách sa opýta, čo robiť."""
        if not self.text.edit_modified():
            return True
        odpoved = messagebox.askyesnocancel(
            "Neuložené zmeny", "Chcete uložiť zmeny?")
        if odpoved is None:      # Zrušiť
            return False
        if odpoved:              # Áno
            return self.ulozit()
        return True              # Nie

    def novy(self):
        if self.mozem_pokracovat():
            self.text.delete("1.0", "end")
            self.subor = None
            self.text.edit_modified(False)
            self.obnov_stav()

    def otvorit(self):
        if not self.mozem_pokracovat():
            return
        cesta = filedialog.askopenfilename(
            filetypes=[("Textové súbory", "*.txt *.md *.csv *.py"),
                       ("Všetky súbory", "*.*")])
        if not cesta:
            return
        try:
            with open(cesta, encoding="utf-8") as f:
                obsah = f.read()
        except (OSError, UnicodeDecodeError) as chyba:
            messagebox.showerror("Chyba", f"Súbor sa nedá otvoriť:\n{chyba}")
            return
        self.text.delete("1.0", "end")
        self.text.insert("1.0", obsah)
        self.subor = cesta
        self.text.edit_modified(False)
        self.obnov_stav()

    def ulozit(self):
        if self.subor is None:
            return self.ulozit_ako()
        try:
            with open(self.subor, "w", encoding="utf-8") as f:
                f.write(self.text.get("1.0", "end-1c"))
        except OSError as chyba:
            messagebox.showerror("Chyba", f"Súbor sa nedá uložiť:\n{chyba}")
            return False
        self.text.edit_modified(False)
        self.obnov_stav()
        return True

    def ulozit_ako(self):
        cesta = filedialog.asksaveasfilename(
            defaultextension=".txt",
            filetypes=[("Textové súbory", "*.txt"),
                       ("Všetky súbory", "*.*")])
        if not cesta:
            return False
        self.subor = cesta
        return self.ulozit()

    def koniec(self):
        if self.mozem_pokracovat():
            self.root.destroy()


root = tk.Tk()
Editor(root)
root.mainloop()
```

Spustenie: `python editor.py`  

Na čo si všimnúť:  

- `undo=True` zapne vracanie zmien cez Ctrl+Z bez ďalšej práce.  
- `edit_modified()` si pamätá, či ste od uloženia niečo zmenili.  
  Podľa toho sa zobrazí hviezdička a otázka pri zatváraní.  
- `encoding="utf-8"` zaručí, že sa nestratí slovenská diakritika.  

#### Vyskúšajte (pridávajte po jednom)

- „Pridaj menu Upraviť s položkami Späť, Znova a Nájsť.“  
- „Pridaj tmavý režim, ktorý sa zapína v menu Zobraziť.“  
- „Pridaj zväčšovanie a zmenšovanie písma cez Ctrl+plus a Ctrl+mínus.“  

### 6.2 Zoznam úloh

Úlohy píšete do poľa, odškrtávate ich dvojklikom a mažete. Zoznam sa  
uloží, takže po zatvorení a novom spustení programu ostane zachovaný.  

Prompt:  

```xml
<uloha>
Napíš v Pythone zoznam úloh s oknom v module tkinter.
</uloha>

<funkcie>
- pole na novú úlohu, pridanie tlačidlom aj klávesom Enter
- dvojklik označí úlohu ako hotovú alebo nehotovú
- hotové úlohy majú značku ✔ a sivú farbu
- tlačidlá Zmazať a Zmazať hotové
- dole počítadlo, napríklad „Hotovo 2 z 5“
- úlohy sa ukladajú do súboru ulohy.json vedľa programu
</funkcie>

<pravidla>
- Celý program v jednom súbore ulohy.py.
- Použi len štandardnú knižnicu Pythonu.
- Texty v okne a komentáre v kóde píš po slovensky.
- Súbory čítaj a ukladaj v kódovaní UTF-8.
</pravidla>

<format_vystupu>
Celý kód v jednom bloku a pod ním jednou vetou, ako program spustiť.
</format_vystupu>
```

Výsledok, súbor `ulohy.py`:  

```python
import json
from pathlib import Path
import tkinter as tk
from tkinter import messagebox

# Úlohy sa ukladajú vedľa programu do súboru ulohy.json
SUBOR = Path(__file__).with_name("ulohy.json")


class Ulohy:
    def __init__(self, root):
        self.root = root
        self.ulohy = self.nacitaj()   # zoznam: {"text": …, "hotovo": …}
        root.title("Zoznam úloh")
        root.geometry("550x500")

        # Pole na novú úlohu
        hore = tk.Frame(root)
        hore.pack(fill="x", padx=5, pady=5)
        self.vstup = tk.Entry(hore, font=("Arial", 12))
        self.vstup.pack(side="left", fill="x", expand=True)
        self.vstup.bind("<Return>", lambda e: self.pridaj())
        self.vstup.focus()
        tk.Button(hore, text="Pridať", command=self.pridaj).pack(
            side="left", padx=5)

        # Zoznam úloh
        self.zoznam = tk.Listbox(root, font=("Arial", 12),
                                 activestyle="none")
        self.zoznam.pack(fill="both", expand=True, padx=5)
        self.zoznam.bind("<Double-Button-1>", lambda e: self.prepni())
        self.zoznam.bind("<Delete>", lambda e: self.zmaz())

        # Tlačidlá dole
        dole = tk.Frame(root)
        dole.pack(fill="x", padx=5, pady=5)
        tk.Button(dole, text="Hotovo / nehotovo",
                  command=self.prepni).pack(side="left")
        tk.Button(dole, text="Zmazať", command=self.zmaz).pack(
            side="left", padx=5)
        tk.Button(dole, text="Zmazať hotové",
                  command=self.zmaz_hotove).pack(side="left")
        self.stav = tk.Label(dole)
        self.stav.pack(side="right")

        self.obnov()

    def nacitaj(self):
        if SUBOR.exists():
            try:
                return json.loads(SUBOR.read_text(encoding="utf-8"))
            except (OSError, json.JSONDecodeError):
                messagebox.showwarning("Pozor",
                                       "Súbor s úlohami je poškodený.")
        return []

    def uloz(self):
        SUBOR.write_text(json.dumps(self.ulohy, ensure_ascii=False,
                                    indent=2), encoding="utf-8")

    def obnov(self):
        """Prekreslí zoznam a uloží úlohy na disk."""
        self.zoznam.delete(0, "end")
        for i, uloha in enumerate(self.ulohy):
            znacka = "✔" if uloha["hotovo"] else "☐"
            self.zoznam.insert("end", f"{znacka}  {uloha['text']}")
            if uloha["hotovo"]:
                self.zoznam.itemconfig(i, fg="gray")
        hotove = sum(u["hotovo"] for u in self.ulohy)
        self.stav.config(text=f"Hotovo {hotove} z {len(self.ulohy)}")
        self.uloz()

    def vybrany(self):
        vyber = self.zoznam.curselection()
        return vyber[0] if vyber else None

    def pridaj(self):
        text = self.vstup.get().strip()
        if text:
            self.ulohy.append({"text": text, "hotovo": False})
            self.vstup.delete(0, "end")
            self.obnov()

    def prepni(self):
        i = self.vybrany()
        if i is not None:
            self.ulohy[i]["hotovo"] = not self.ulohy[i]["hotovo"]
            self.obnov()
            self.zoznam.selection_set(i)

    def zmaz(self):
        i = self.vybrany()
        if i is not None:
            del self.ulohy[i]
            self.obnov()

    def zmaz_hotove(self):
        self.ulohy = [u for u in self.ulohy if not u["hotovo"]]
        self.obnov()


root = tk.Tk()
Ulohy(root)
root.mainloop()
```

Spustenie: `python ulohy.py`  

Na čo si všimnúť:  

- Údaje sú v súbore `ulohy.json`. Je to obyčajný text, otvorte si ho  
  v editore z príkladu 6.1 a pozrite sa, ako vyzerá.  
- Program ukladá po každej zmene, takže o nič neprídete ani pri  
  nečakanom zatvorení.  

#### Vyskúšajte (pridávajte po jednom)

- „Ku každej úlohe pridaj termín a zoraď úlohy podľa termínu.“  
- „Úlohy po termíne zobraz červenou farbou.“  
- „Pridaj tlačidlo, ktoré uloží úlohy do súboru CSV pre Excel.“  

### 6.3 Pomodoro časovač

Časovač pre techniku Pomodoro: 25 minút práce, 5 minút prestávka.  
Po skončení bloku zapípa, prepne režim a okno vyskočí dopredu.  

Prompt:  

```xml
<uloha>
Napíš v Pythone pomodoro časovač s oknom v module tkinter.
</uloha>

<funkcie>
- veľké hodiny vo formáte MM:SS
- režimy Práca (predvolene 25 min) a Prestávka (5 min)
- dĺžku oboch režimov si používateľ nastaví v minútach
- tlačidlá Štart / Pauza a Reset
- po skončení zapípa, prepne režim a ukáže okno navrchu
- počítadlo dokončených pracovných blokov
- práca červenou farbou, prestávka zelenou
</funkcie>

<pravidla>
- Celý program v jednom súbore casovac.py.
- Použi len štandardnú knižnicu Pythonu.
- Okno nesmie počas odpočítavania zamrznúť.
- Texty v okne a komentáre v kóde píš po slovensky.
</pravidla>

<format_vystupu>
Celý kód v jednom bloku a pod ním jednou vetou, ako program spustiť.
</format_vystupu>
```

Výsledok, súbor `casovac.py`:  

```python
import time
import tkinter as tk

FARBY = {"praca": "#c0392b", "prestavka": "#27ae60"}
NAZVY = {"praca": "Práca", "prestavka": "Prestávka"}


class Casovac:
    def __init__(self, root):
        self.root = root
        self.rezim = "praca"
        self.bezi = False
        self.koniec = 0.0           # kedy časovač skončí
        self.zostava = 0            # zostávajúce sekundy pri pauze
        self.pocet = 0              # dokončené pracovné bloky
        root.title("Pomodoro časovač")
        root.resizable(False, False)

        # Nastavenie dĺžky v minútach
        nastavenie = tk.Frame(root)
        nastavenie.pack(pady=5)
        tk.Label(nastavenie, text="Práca (min):").pack(side="left")
        self.min_praca = tk.Spinbox(nastavenie, from_=1, to=90, width=4)
        self.min_praca.delete(0, "end")
        self.min_praca.insert(0, "25")
        self.min_praca.pack(side="left", padx=5)
        tk.Label(nastavenie, text="Prestávka (min):").pack(side="left")
        self.min_prestavka = tk.Spinbox(nastavenie, from_=1, to=30, width=4)
        self.min_prestavka.delete(0, "end")
        self.min_prestavka.insert(0, "5")
        self.min_prestavka.pack(side="left", padx=5)

        # Veľké hodiny
        self.napis = tk.Label(root, font=("Arial", 16))
        self.napis.pack()
        self.hodiny = tk.Label(root, font=("Arial", 64, "bold"),
                               width=6)
        self.hodiny.pack(padx=20)

        tlacidla = tk.Frame(root)
        tlacidla.pack(pady=10)
        self.start = tk.Button(tlacidla, text="Štart", width=10,
                               command=self.start_pauza)
        self.start.pack(side="left", padx=5)
        tk.Button(tlacidla, text="Reset", width=10,
                  command=self.reset).pack(side="left", padx=5)
        self.skore = tk.Label(root, text="Dokončené bloky: 0")
        self.skore.pack(pady=(0, 10))

        self.reset()
        self.tik()

    def dlzka(self):
        spin = self.min_praca if self.rezim == "praca" else self.min_prestavka
        try:
            return int(spin.get()) * 60
        except ValueError:
            return 25 * 60

    def start_pauza(self):
        if self.bezi:
            self.zostava = max(0, round(self.koniec - time.monotonic()))
            self.bezi = False
            self.start.config(text="Pokračovať")
        else:
            self.koniec = time.monotonic() + self.zostava
            self.bezi = True
            self.start.config(text="Pauza")

    def reset(self):
        self.bezi = False
        self.zostava = self.dlzka()
        self.start.config(text="Štart")
        self.vykresli(self.zostava)

    def vykresli(self, sekundy):
        minuty, sek = divmod(sekundy, 60)
        self.hodiny.config(text=f"{minuty:02d}:{sek:02d}",
                           fg=FARBY[self.rezim])
        self.napis.config(text=NAZVY[self.rezim], fg=FARBY[self.rezim])

    def tik(self):
        """Volá sa 5-krát za sekundu a prepočíta zostávajúci čas."""
        if self.bezi:
            zostava = max(0, round(self.koniec - time.monotonic()))
            self.vykresli(zostava)
            if zostava == 0:
                self.prepni_rezim()
        self.root.after(200, self.tik)

    def prepni_rezim(self):
        self.root.bell()
        if self.rezim == "praca":
            self.pocet += 1
            self.skore.config(text=f"Dokončené bloky: {self.pocet}")
            self.rezim = "prestavka"
        else:
            self.rezim = "praca"
        self.reset()
        self.root.deiconify()      # okno vyskočí dopredu
        self.root.lift()


root = tk.Tk()
Casovac(root)
root.mainloop()
```

Spustenie: `python casovac.py`  

Na čo si všimnúť:  

- Okno sa nesmie „uspať“ čakaním, inak zamrzne. Preto program pomocou  
  `after(200, …)` päťkrát za sekundu len skontroluje, koľko času  
  ostáva. Pravidlo o zamŕzaní v prompte túto chybu predchádza.  
- Čas sa počíta podľa hodín počítača (`time.monotonic`), takže  
  časovač sa neoneskoruje ani po hodine behu.  

#### Vyskúšajte (pridávajte po jednom)

- „Po skončení bloku zobraz okno so správou, čo nasleduje.“  
- „Každá štvrtá prestávka nech trvá 15 minút.“  
- „Počet dokončených blokov za každý deň ukladaj do súboru.“  

### 6.4 Prehliadač obrázkov

Vyberiete priečinok a program ukazuje obrázky jeden po druhom.  
Prepínate tlačidlami alebo šípkami na klávesnici. Obrázok sa vždy  
prispôsobí veľkosti okna.  

Tento program potrebuje knižnicu Pillow (časť 4, krok 4). Samotný  
tkinter fotky vo formáte JPG nezobrazí.  

Prompt:  

```xml
<uloha>
Napíš v Pythone prehliadač obrázkov s oknom v module tkinter.
</uloha>

<funkcie>
- tlačidlo Otvoriť priečinok
- zobrazí obrázky JPG, PNG, GIF, BMP a WEBP z vybraného priečinka
- tlačidlá Predchádzajúci a Ďalší, prepínanie aj šípkami
- obrázok sa zmenší tak, aby sa celý zmestil do okna, aj po zmene
  veľkosti okna
- fotky z mobilu sa zobrazia správne otočené
- hore informácia: poradie, názov súboru a pôvodný rozmer
- poškodený súbor nespôsobí pád programu
</funkcie>

<pravidla>
- Celý program v jednom súbore prehliadac.py.
- Na čítanie obrázkov použi knižnicu Pillow.
- Texty v okne a komentáre v kóde píš po slovensky.
</pravidla>

<format_vystupu>
Celý kód v jednom bloku. Pod ním napíš, ako nainštalovať Pillow
a ako program spustiť.
</format_vystupu>
```

Výsledok, súbor `prehliadac.py`:  

```python
from pathlib import Path
import tkinter as tk
from tkinter import filedialog

from PIL import Image, ImageOps, ImageTk

PRIPONY = {".jpg", ".jpeg", ".png", ".gif", ".bmp", ".webp"}


class Prehliadac:
    def __init__(self, root):
        self.root = root
        self.obrazky = []   # zoznam ciest k obrázkom
        self.index = 0      # ktorý obrázok práve ukazujeme
        self.foto = None    # odkaz na obrázok, inak by zmizol
        root.title("Prehliadač obrázkov")
        root.geometry("900x700")

        # Horný panel s tlačidlami
        panel = tk.Frame(root)
        panel.pack(fill="x", padx=5, pady=5)
        tk.Button(panel, text="Otvoriť priečinok…",
                  command=self.otvor).pack(side="left")
        tk.Button(panel, text="◀ Predchádzajúci",
                  command=self.predosly).pack(side="left", padx=5)
        tk.Button(panel, text="Ďalší ▶",
                  command=self.dalsi).pack(side="left")
        self.info = tk.Label(panel, text="Vyberte priečinok s obrázkami")
        self.info.pack(side="left", padx=10)

        # Plocha, na ktorej sa kreslí obrázok
        self.plocha = tk.Canvas(root, bg="#222", highlightthickness=0)
        self.plocha.pack(fill="both", expand=True)

        # Šípky na klávesnici a zmena veľkosti okna
        root.bind("<Left>", lambda e: self.predosly())
        root.bind("<Right>", lambda e: self.dalsi())
        self.plocha.bind("<Configure>", lambda e: self.zobraz())

    def otvor(self):
        priecinok = filedialog.askdirectory()
        if not priecinok:
            return
        self.obrazky = sorted(
            p for p in Path(priecinok).iterdir()
            if p.suffix.lower() in PRIPONY)
        self.index = 0
        self.zobraz()

    def predosly(self):
        if self.obrazky:
            self.index = (self.index - 1) % len(self.obrazky)
            self.zobraz()

    def dalsi(self):
        if self.obrazky:
            self.index = (self.index + 1) % len(self.obrazky)
            self.zobraz()

    def zobraz(self):
        self.plocha.delete("all")
        sirka = self.plocha.winfo_width()
        vyska = self.plocha.winfo_height()
        if not self.obrazky:
            self.info.config(text="V priečinku nie sú obrázky")
            return
        if sirka < 2 or vyska < 2:
            return
        cesta = self.obrazky[self.index]
        try:
            with Image.open(cesta) as obr:
                obr = ImageOps.exif_transpose(obr)  # otočenie z mobilu
                povodna = obr.size
                obr.thumbnail((sirka, vyska))       # zmenší do okna
                self.foto = ImageTk.PhotoImage(obr)
        except OSError:
            self.info.config(text=f"{cesta.name}: obrázok sa nedá otvoriť")
            return
        self.plocha.create_image(sirka // 2, vyska // 2, image=self.foto)
        self.info.config(
            text=f"{self.index + 1}/{len(self.obrazky)}   {cesta.name}"
                 f"   {povodna[0]} × {povodna[1]} px")


root = tk.Tk()
Prehliadac(root)
root.mainloop()
```

Spustenie: `python prehliadac.py`  

Na čo si všimnúť:  

- Riadok `self.foto = …` vyzerá zbytočne, ale je nutný. Bez neho  
  tkinter obrázok hneď „zabudne“ a okno ostane prázdne. Je to častá  
  chyba aj v kóde od AI. Ak sa obrázok nezobrazí, povedzte to AI.  
- `exif_transpose` otočí fotky z mobilu tak, ako ste ich odfotili.  
- Obrázok na disku sa nemení. Zmenšuje sa len jeho kópia na obrazovke.  

#### Vyskúšajte (pridávajte po jednom)

- „Pridaj prezentáciu, ktorá každé 3 sekundy ukáže ďalší obrázok.“  
- „Pridaj tlačidlo na otočenie obrázka o 90 stupňov a jeho uloženie  
  ako nový súbor.“  
- „Dvojklik na obrázok prepne zobrazenie na celú obrazovku.“  

### 6.5 Vyhľadávač súborov so ZIP archívom

Prehľadá priečinok aj s podpriečinkami a nájde súbory podľa názvu  
alebo vzoru, napríklad všetky PDF. Nájdené súbory (všetky alebo len  
vybrané) zbalí do jedného ZIP archívu, napríklad na poslanie  
účtovníčke.  

Prompt:  

```xml
<uloha>
Napíš v Pythone vyhľadávač súborov s oknom v module tkinter, ktorý
nájdené súbory vie zbaliť do ZIP archívu.
</uloha>

<funkcie>
- výber priečinka, v ktorom sa hľadá
- pole na hľadaný text alebo vzor, napríklad *.pdf alebo faktura
- hľadanie bez ohľadu na veľké a malé písmená
- zaškrtávacie políčko „aj podpriečinky“
- tabuľka výsledkov: názov, veľkosť, dátum zmeny, priečinok
- dole počet nájdených súborov a ich celková veľkosť
- tlačidlá Zbaliť vybrané do ZIP a Zbaliť všetky do ZIP
- v archíve zostanú zachované podpriečinky
- súbory, ku ktorým nie je prístup, preskoč
</funkcie>

<pravidla>
- Celý program v jednom súbore hladac.py.
- Použi len štandardnú knižnicu Pythonu.
- Pôvodné súbory nikdy nemeň ani nemaž.
- Texty v okne a komentáre v kóde píš po slovensky.
</pravidla>

<format_vystupu>
Celý kód v jednom bloku a pod ním jednou vetou, ako program spustiť.
</format_vystupu>
```

Výsledok, súbor `hladac.py`:  

```python
import fnmatch
import os
import zipfile
from datetime import datetime
from pathlib import Path
import tkinter as tk
from tkinter import filedialog, messagebox, ttk


def citatelna_velkost(bajty):
    for jednotka in ("B", "kB", "MB", "GB"):
        if bajty < 1024:
            return f"{bajty:.0f} {jednotka}"
        bajty /= 1024
    return f"{bajty:.1f} TB"


class Hladac:
    def __init__(self, root):
        self.root = root
        self.najdene = []   # cesty k nájdeným súborom
        root.title("Vyhľadávač súborov")
        root.geometry("900x550")

        # Riadok 1: priečinok
        r1 = tk.Frame(root)
        r1.pack(fill="x", padx=5, pady=5)
        tk.Label(r1, text="Priečinok:").pack(side="left")
        self.priecinok = tk.StringVar(value=str(Path.home()))
        tk.Entry(r1, textvariable=self.priecinok).pack(
            side="left", fill="x", expand=True, padx=5)
        tk.Button(r1, text="Vybrať…",
                  command=self.vyber_priecinok).pack(side="left")

        # Riadok 2: čo hľadáme
        r2 = tk.Frame(root)
        r2.pack(fill="x", padx=5)
        tk.Label(r2, text="Názov obsahuje alebo vzor (*.pdf):").pack(
            side="left")
        self.vzor = tk.StringVar(value="*.pdf")
        vstup = tk.Entry(r2, textvariable=self.vzor, width=25)
        vstup.pack(side="left", padx=5)
        vstup.bind("<Return>", lambda e: self.hladaj())
        self.podpriecinky = tk.BooleanVar(value=True)
        tk.Checkbutton(r2, text="aj podpriečinky",
                       variable=self.podpriecinky).pack(side="left")
        tk.Button(r2, text="Hľadať", command=self.hladaj).pack(
            side="left", padx=5)

        # Tabuľka výsledkov
        stlpce = ("nazov", "velkost", "zmenene", "priecinok")
        self.tabulka = ttk.Treeview(root, columns=stlpce, show="headings",
                                    selectmode="extended")
        for stlpec, nadpis, sirka in [
                ("nazov", "Názov", 250), ("velkost", "Veľkosť", 80),
                ("zmenene", "Zmenené", 130), ("priecinok", "Priečinok", 400)]:
            self.tabulka.heading(stlpec, text=nadpis)
            self.tabulka.column(stlpec, width=sirka)
        self.tabulka.pack(fill="both", expand=True, padx=5, pady=5)

        # Spodný panel
        r3 = tk.Frame(root)
        r3.pack(fill="x", padx=5, pady=(0, 5))
        self.stav = tk.Label(r3, text="Zadajte vzor a stlačte Hľadať")
        self.stav.pack(side="left")
        tk.Button(r3, text="Zbaliť všetky do ZIP…",
                  command=lambda: self.zbal(vsetky=True)).pack(side="right")
        tk.Button(r3, text="Zbaliť vybrané do ZIP…",
                  command=lambda: self.zbal(vsetky=False)).pack(
            side="right", padx=5)

    def vyber_priecinok(self):
        priecinok = filedialog.askdirectory()
        if priecinok:
            self.priecinok.set(priecinok)

    def zhoduje_sa(self, nazov):
        vzor = self.vzor.get().strip().lower()
        if "*" in vzor or "?" in vzor:
            return fnmatch.fnmatch(nazov.lower(), vzor)
        return vzor in nazov.lower()

    def hladaj(self):
        koren = Path(self.priecinok.get())
        if not koren.is_dir():
            messagebox.showerror("Chyba", "Priečinok neexistuje.")
            return
        self.tabulka.delete(*self.tabulka.get_children())
        self.najdene = []
        spolu = 0
        self.stav.config(text="Hľadám…")
        self.root.update_idletasks()

        for priecinok, podpriecinky, subory in os.walk(koren):
            if not self.podpriecinky.get():
                podpriecinky.clear()   # nechodíme hlbšie
            for nazov in subory:
                if not self.zhoduje_sa(nazov):
                    continue
                cesta = Path(priecinok) / nazov
                try:
                    info = cesta.stat()
                except OSError:
                    continue           # súbor sa nedá prečítať
                zmenene = datetime.fromtimestamp(info.st_mtime)
                self.tabulka.insert("", "end", iid=str(len(self.najdene)),
                                    values=(nazov,
                                            citatelna_velkost(info.st_size),
                                            zmenene.strftime("%d.%m.%Y %H:%M"),
                                            priecinok))
                self.najdene.append(cesta)
                spolu += info.st_size
        self.stav.config(text=f"Nájdené súbory: {len(self.najdene)}, "
                              f"spolu {citatelna_velkost(spolu)}")

    def zbal(self, vsetky):
        if vsetky:
            subory = self.najdene
        else:
            subory = [self.najdene[int(i)] for i in self.tabulka.selection()]
        if not subory:
            messagebox.showinfo("ZIP", "Nie sú žiadne súbory na zbalenie.")
            return
        ciel = filedialog.asksaveasfilename(
            defaultextension=".zip", filetypes=[("ZIP archív", "*.zip")])
        if not ciel:
            return
        koren = Path(self.priecinok.get())
        with zipfile.ZipFile(ciel, "w", zipfile.ZIP_DEFLATED) as zip_subor:
            for cesta in subory:
                # V archíve zachováme podpriečinky
                zip_subor.write(cesta, arcname=cesta.relative_to(koren))
        messagebox.showinfo(
            "ZIP", f"Zbalených súborov: {len(subory)}\n{ciel}")


root = tk.Tk()
Hladac(root)
root.mainloop()
```

Spustenie: `python hladac.py`  

Na čo si všimnúť:  

- Vzor `*.pdf` znamená „čokoľvek, čo končí na .pdf“. Hviezdička  
  nahrádza ľubovoľný text, otáznik jeden znak. Bez hviezdičky program  
  hľadá text kdekoľvek v názve.  
- Výber viacerých riadkov: Ctrl+klik alebo Shift+klik.  
- Hľadanie v celom disku trvá dlhšie a okno medzitým nereaguje.  
  Začnite menším priečinkom, napríklad Dokumenty.  

#### Vyskúšajte (pridávajte po jednom)

- „Pridaj filter podľa veľkosti, napríklad len súbory väčšie ako 10 MB.“  
- „Dvojklik na riadok otvorí súbor v predvolenom programe.“  
- „Hľadanie nech beží na pozadí, aby okno nezamŕzalo, a pridaj  
  tlačidlo Zastaviť.“  
- „Pridaj tlačidlo Kopírovať vybrané do iného priečinka.“  

### 6.6 Hromadné premenovanie súborov

Premenuje všetky súbory v priečinku naraz. Buď ich očísluje  
(`Dovolenka_001.jpg`, `Dovolenka_002.jpg` …), alebo v názvoch nahradí  
jeden text iným. Pred premenovaním ukáže náhľad a vypýta si potvrdenie.  

Tento program **mení súbory na disku**. Preto má v prompte prísne  
pravidlá a vy ho prvýkrát skúšajte na kópii priečinka.  

Prompt:  

```xml
<uloha>
Napíš v Pythone program s oknom v module tkinter, ktorý hromadne
premenuje súbory vo vybranom priečinku.
</uloha>

<funkcie>
- režim Očíslovať: zadaný názov + _001, _002 …, prípona ostane
- režim Nahradiť text: v názvoch nahradí jeden text iným
- tabuľka s náhľadom: pôvodný názov a nový názov
- náhľad sa obnoví hneď pri písaní do polí
- tlačidlo Premenovať
</funkcie>

<pravidla>
- Celý program v jednom súbore premenovanie.py.
- Použi len štandardnú knižnicu Pythonu.
- Pred premenovaním sa vždy opýtaj na potvrdenie.
- Ak by dva súbory dostali rovnaký názov alebo by nový názov
  prepísal existujúci súbor, nič nepremenuj a ukáž chybu.
- Nikdy žiadny súbor nemaž.
- Texty v okne a komentáre v kóde píš po slovensky.
</pravidla>

<format_vystupu>
Celý kód v jednom bloku a pod ním jednou vetou, ako program spustiť.
</format_vystupu>
```

Výsledok, súbor `premenovanie.py`:  

```python
from pathlib import Path
import tkinter as tk
from tkinter import filedialog, messagebox, ttk


class Premenovanie:
    def __init__(self, root):
        self.root = root
        self.plan = []   # dvojice (pôvodná cesta, nová cesta)
        root.title("Hromadné premenovanie súborov")
        root.geometry("800x550")

        # Výber priečinka
        r1 = tk.Frame(root)
        r1.pack(fill="x", padx=5, pady=5)
        tk.Button(r1, text="Vybrať priečinok…",
                  command=self.vyber).pack(side="left")
        self.priecinok = tk.Label(r1, text="(nevybraný)")
        self.priecinok.pack(side="left", padx=5)

        # Spôsob premenovania
        self.sposob = tk.StringVar(value="cislovat")
        self.predpona = tk.StringVar(value="Dovolenka")
        self.najdi = tk.StringVar()
        self.nahrad = tk.StringVar()

        r2 = tk.Frame(root)
        r2.pack(fill="x", padx=5)
        tk.Radiobutton(r2, text="Očíslovať: názov", value="cislovat",
                       variable=self.sposob,
                       command=self.nahlad).pack(side="left")
        tk.Entry(r2, textvariable=self.predpona, width=15).pack(side="left")
        tk.Label(r2, text="_001, _002 …").pack(side="left")

        r3 = tk.Frame(root)
        r3.pack(fill="x", padx=5, pady=5)
        tk.Radiobutton(r3, text="Nahradiť text", value="nahradit",
                       variable=self.sposob,
                       command=self.nahlad).pack(side="left")
        tk.Entry(r3, textvariable=self.najdi, width=15).pack(side="left")
        tk.Label(r3, text="za").pack(side="left", padx=5)
        tk.Entry(r3, textvariable=self.nahrad, width=15).pack(side="left")

        # Náhľad sa obnoví pri každej zmene v poliach
        for premenna in (self.predpona, self.najdi, self.nahrad):
            premenna.trace_add("write", lambda *a: self.nahlad())

        # Tabuľka s náhľadom
        self.tabulka = ttk.Treeview(root, columns=("stary", "novy"),
                                    show="headings")
        self.tabulka.heading("stary", text="Pôvodný názov")
        self.tabulka.heading("novy", text="Nový názov")
        self.tabulka.pack(fill="both", expand=True, padx=5)

        dole = tk.Frame(root)
        dole.pack(fill="x", padx=5, pady=5)
        self.stav = tk.Label(dole)
        self.stav.pack(side="left")
        tk.Button(dole, text="Premenovať",
                  command=self.premenuj).pack(side="right")
        self.cesta = None

    def vyber(self):
        priecinok = filedialog.askdirectory()
        if priecinok:
            self.cesta = Path(priecinok)
            self.priecinok.config(text=priecinok)
            self.nahlad()

    def novy_nazov(self, poradie, subor):
        if self.sposob.get() == "cislovat":
            return f"{self.predpona.get()}_{poradie:03d}{subor.suffix}"
        najdi = self.najdi.get()
        if not najdi:
            return subor.name
        return subor.name.replace(najdi, self.nahrad.get())

    def nahlad(self):
        """Ukáže, ako sa súbory premenujú. Zatiaľ nič nemení."""
        self.tabulka.delete(*self.tabulka.get_children())
        self.plan = []
        if self.cesta is None:
            return
        subory = sorted(p for p in self.cesta.iterdir() if p.is_file())
        for poradie, subor in enumerate(subory, start=1):
            novy = subor.with_name(self.novy_nazov(poradie, subor))
            self.tabulka.insert("", "end", values=(subor.name, novy.name))
            if novy != subor:
                self.plan.append((subor, novy))
        self.stav.config(text=f"Súbory v priečinku: {len(subory)}, "
                              f"zmenia sa: {len(self.plan)}")

    def kontrola(self):
        """Vráti popis problému alebo None, ak je všetko v poriadku."""
        nove = [novy for _, novy in self.plan]
        if len(set(nove)) != len(nove):
            return "Niektoré nové názvy by boli rovnaké."
        stare = {stary for stary, _ in self.plan}
        for novy in nove:
            if novy.exists() and novy not in stare:
                return f"Súbor {novy.name} už existuje."
        for novy in nove:
            if not novy.name or "/" in novy.name or "\\" in novy.name:
                return "Nový názov je prázdny alebo obsahuje lomku."
        return None

    def premenuj(self):
        if not self.plan:
            messagebox.showinfo("Premenovanie", "Nie je čo premenovať.")
            return
        problem = self.kontrola()
        if problem:
            messagebox.showerror("Premenovanie", problem)
            return
        if not messagebox.askyesno(
                "Premenovanie",
                f"Premenovať {len(self.plan)} súborov?"):
            return
        # Dva kroky: najprv dočasné názvy, potom nové.
        # Tak sa súbory navzájom neprepíšu.
        docasne = []
        for i, (stary, novy) in enumerate(self.plan):
            tmp = stary.with_name(f"__premenovanie_{i}.tmp")
            stary.rename(tmp)
            docasne.append((tmp, novy))
        for tmp, novy in docasne:
            tmp.rename(novy)
        messagebox.showinfo("Premenovanie",
                            f"Premenovaných súborov: {len(docasne)}")
        self.nahlad()


root = tk.Tk()
Premenovanie(root)
root.mainloop()
```

Spustenie: `python premenovanie.py`  

Na čo si všimnúť:  

- Funkcia `kontrola` overí všetky nové názvy skôr, než sa čokoľvek  
  zmení. Vznikla vďaka pravidlám v prompte. Bez nich by AI kontrolu  
  často vynechala.  
- Premenovanie prebieha v dvoch krokoch cez dočasné názvy. Tak sa  
  súbory neprepíšu ani vtedy, keď si názvy navzájom vymieňajú.  
- V režime Očíslovať sa premenujú **všetky** súbory v priečinku.  
  Do priečinka preto dajte len súbory, ktoré chcete premenovať.  

#### Vyskúšajte (pridávajte po jednom)

- „Spracuj len súbory s príponou, ktorú vyberiem, napríklad .jpg.“  
- „Pridaj režim, ktorý dá pred názov dátum poslednej zmeny súboru,  
  napríklad 2026-12-13_.“  
- „Pridaj tlačidlo Vrátiť späť, ktoré obnoví pôvodné názvy.“  

## 7. Ďalšie nápady na aplikácie

Tieto programy si postavte sami. Opis programu vložte do tagu  
`<uloha>` v šablóne z časti 5 a funkcie pridávajte postupne.  

- **Triedič priečinka Stiahnuté:** roztriedi súbory do podpriečinkov  
  Obrázky, Dokumenty a Archívy podľa prípony, s náhľadom pred presunom.  
- **Zmenšovač fotiek:** zmenší vybrané fotky na šírku 1600 px do  
  nového priečinka, aby sa dali poslať e-mailom (knižnica Pillow).  
- **Hľadač duplicitných súborov:** nájde v priečinku súbory s rovnakým  
  obsahom a ukáže ich v tabuľke. Nič nemaže.  
- **Kalkulačka ceny:** vypočíta cenu s DPH a so zľavou. Sadzbu DPH  
  aj zľavu zadá používateľ.  
- **Generátor hesiel:** vytvorí náhodné heslo zvolenej dĺžky  
  a skopíruje ho do schránky.  
- **Prehliadač CSV:** otvorí súbor CSV a ukáže ho ako tabuľku, ktorú  
  možno triediť podľa stĺpca.  
- **Kartičky na slovíčka:** ukáže slovo, po kliknutí preklad.  
  Slovíčka načíta zo súboru.  
- **Denník výdavkov:** zapisuje výdavky s dátumom a kategóriou do  
  súboru CSV a ukáže súčet za mesiac.  
- **Prevodník jednotiek:** prevádza dĺžku, hmotnosť a teplotu.  

> **Tip:** Pri programoch, ktoré presúvajú alebo menia súbory  
> (triedič, zmenšovač), vždy pridajte do pravidiel náhľad pred  
> zmenou a potvrdenie, ako v príklade 6.6.  

## 8. Keď niečo nefunguje

- **`python` nie je rozpoznaný príkaz:** Python nie je v PATH.  
  Vo Windows skúste príkaz `py` alebo preinštalujte Python so  
  zaškrtnutým **Add python.exe to PATH**.  
- **`No module named 'tkinter'`:** na Linuxe chýba tkinter. Pomôže  
  `sudo apt install python3-tk`.  
- **`No module named 'PIL'`:** chýba Pillow. Pomôže  
  `python -m pip install pillow`.  
- **`SyntaxError` alebo `IndentationError`:** pravdepodobne ste  
  neskopírovali celý kód. Skopírujte celý blok znova.  
- **Okno sa ukáže a hneď zmizne:** program spadol. Spustite ho  
  z terminálu, aby ste videli chybovú hlášku.  
- **Rozbitá diakritika v okne:** kód nie je uložený v UTF-8. Uložte  
  ho znova a zvoľte kódovanie UTF-8.  
- **Program robí niečo iné, než chcete:** AI zle pochopila zadanie.  
  Opíšte presne, čo ste urobili, čo ste čakali a čo sa stalo.  

Vo všetkých prípadoch platí: skopírujte AI **celú** chybovú hlášku  
z terminálu, nie len posledný riadok. AI z nej zistí, kde je problém.  

## 9. Bezpečnosť a dobré návyky

- **Skúšajte na kópii.** Programy, ktoré menia súbory, spúšťajte  
  prvýkrát na skopírovanom priečinku.  
- **Náhľad a potvrdenie.** Žiadajte ich v prompte pri každej zmene  
  súborov.  
- **Odkladajte funkčné verzie.** `editor_v1.py`, `editor_v2.py` …  
  Keď sa niečo pokazí, vrátite sa späť.  
- **Testujte aj nezvyčajné prípady:** prázdny priečinok, súbor  
  s diakritikou v názve, veľmi veľký súbor, poškodený obrázok.  
- **Heslá a osobné údaje do promptov nevkladajte.** Ak program  
  potrebuje heslo, nech si ho vypýta pri spustení.  
- **Nespúšťajte kód z neznámych zdrojov.** Ak nerozumiete, čo program  
  robí, opýtajte sa AI: „Vysvetli jednoduchými slovami, čo tento  
  program robí so súbormi.“  

## 10. Úlohy na precvičenie

1. Postavte editor z príkladu 6.1 a pridajte k nemu dve funkcie  
   z časti Vyskúšajte. Po každej zmene program spustite.  
2. Otvorte súbor `ulohy.json` z príkladu 6.2 vo svojom editore.  
   Pridajte v ňom ručne úlohu a overte, že ju program zobrazí.  
3. Požiadajte AI, aby prehliadač obrázkov (6.4) vysvetlila  
   jednoduchými slovami. Ktorá časť kódu zmenšuje obrázok?  
4. Pomocou vyhľadávača (6.5) zbaľte všetky PDF z priečinka Dokumenty  
   za tento rok do jedného archívu.  
5. Vytvorte priečinok s piatimi kópiami fotiek a premenujte ich  
   programom 6.6. Potom vyskúšajte, čo urobí, keď by dva súbory  
   dostali rovnaký názov.  
6. Vyberte si jeden program z časti 7 a postavte ho od nuly.  
   Začnite jednou funkciou a pridajte aspoň tri ďalšie.  

## 11. Zhrnutie

- **No-code:** skladáte z hotových blokov, bez kódu (Make.com).  
- **Low-code:** bloky a trochu vlastného kódu (Power Apps, n8n).  
- **Vibe coding:** opíšete slovami, AI napíše celý program.  
- Python a tkinter stačia na užitočné programy s oknami.  
- Prompt s tagmi `<uloha>`, `<funkcie>` a `<pravidla>` dáva lepší kód.  
- Začnite **malým základom** a funkcie pridávajte **po jednej**.  
- Chybu riešte tak, že AI pošlete **celú chybovú hlášku**.  
- Pri zmenách súborov: **kópia, náhľad, potvrdenie**.  

## 12. Slovníček

| Pojem | Význam |  
|---|---|  
| no-code | tvorba aplikácií bez písania kódu |  
| low-code | tvorba aplikácií s malým množstvom kódu |  
| vibe coding | program podľa opisu bežnou rečou, kód píše AI |  
| Python | rozšírený programovací jazyk |  
| tkinter | súčasť Pythonu na okná a tlačidlá |  
| Pillow | doplnková knižnica Pythonu na prácu s obrázkami |  
| terminál | okno, do ktorého píšete príkazy |  
| `.py` | prípona súboru s programom v Pythone |  
| JSON, CSV | textové formáty na ukladanie údajov |  
| ZIP | archív, ktorý zbalí viac súborov do jedného |  

## Zdroje

- Python – stiahnutie: python.org/downloads  
- Python – dokumentácia modulu tkinter:  
  docs.python.org/3/library/tkinter.html  
- Pillow – dokumentácia: pillow.readthedocs.io  
- The Register – „Vibe coding“ ako slovo roka Collins 2025:  
  theregister.com/2025/11/06/vibe_coding_escape_the_clutches/
