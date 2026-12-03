# The Outer Worlds 2 — TEXT TOOL (Flego)

![Engine](https://img.shields.io/badge/Unreal%20Engine-5.4.4%20(Zen)-0E1128?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Windows%20x64-0078D6?style=flat-square)
![Content](https://img.shields.io/badge/Podpora-BaseGame%20%2B%20DLC%20(ARX1%2B)-2EA44F?style=flat-square)
![Format](https://img.shields.io/badge/V%C3%BDstup-.pak%20%2F%20.ucas%20%2F%20.utoc-orange?style=flat-square)

Samostatný lokalizačný nástroj pre hru **The Outer Worlds 2** (upravovaný Unreal Engine 5.4.4 so Zen Loaderom). Umožňuje jedným spustením extrahovať a deduplikovať všetky herné texty zo základnej hry aj DLC (`ARX1` + budúce DLC) a druhým spustením naimportovať preklad späť do hry a rovno vytvoriť hotový balíček na zdieľanie v komunite.

---

## Hlavné funkcie

- **Všetko v jednom súbore (`The Outer Worlds 2_TEXT_TOOL_Flego.exe`)** — obsahuje integrovaný `retoc.exe` a vlastný binárny parser/writer pre `StringTableBundleSet` (`.uasset` / `.uexp`). Nevyžaduje `UAssetGUI`, `.usmap`, Python ani `.NET Runtime`.
- **Automatický 2-krokový režim:**
  1. **1. spustenie** (bez TXT súborov) → extrakcia textov do `ORIGINAL.TXT` a `PREKLAD.TXT`.
  2. **2. spustenie** (ak existujú `ORIGINAL.TXT` aj `PREKLAD.TXT`) → import prekladu, zabalenie do UE 5.4 Zen archívu, inštalácia do hry a vytvorenie ZIP balíčka na zdieľanie.
- **Základná hra + DLC automaticky:** spracuje `BaseGame` (`73 481` textov) aj `ARX1` (`9 481` textov) a automaticky nájde aj akékoľvek ďalšie budúce DLC (`ARX2`, ...).
- **Čistenie duplicít:** z celkových `82 962` záznamov odstráni `7 886` duplicít → prekladáš iba `75 076` unikátnych riadkov. Pri importe sa preklad automaticky dosadí na všetky pôvodné výskyty.
- **Vždy čisté originály:** pri extrakcii aj importe pracuje výhradne s pôvodnými EN archívmi hry (`pakchunk*`) a automaticky ignoruje už nainštalované `*_P` módy.
- **Plná podpora slovenskej a českej diakritiky:** automatické prepínanie ASCII / UTF-16LE kódovania v UE5 `FString` a automatický prepočet binárnych hlavičiek `.uasset` (`SerialSize` a `BulkDataStartOffset`).
- **Flexibilná detekcia cesty k hre:** funguje na ľubovoľnom disku a platforme (Xbox Game Pass / Microsoft Store, Steam vrátane `libraryfolders.vdf`, Epic Games). Ak sa hra nenájde automaticky, otvorí sa výber priečinka (priečinok hry sa dá na `.exe` aj pretiahnuť).

---

## Rýchly návod na použitie

### 1. Extrakcia textov (prvé spustenie)
1. Umiestni `The Outer Worlds 2_TEXT_TOOL_Flego.exe` do prázdneho pracovného priečinka.
2. Spusti `The Outer Worlds 2_TEXT_TOOL_Flego.exe`.
3. Nástroj automaticky nájde hru a za ~2–3 sekundy vytvorí vedľa seba:
   - `ORIGINAL.TXT` — **neupravuj** (slúži ako 1:1 kľúč pre spätný import).
   - `PREKLAD.TXT` — **tento súbor prelož** (UTF-8).

### 2. Preklad súboru `PREKLAD.TXT`
- **Zachovaj presný počet riadkov** (1 riadok = 1 unikátny text). Nástroj pred importom kontroluje zhodu počtu riadkov a pri odchýlke bezpečne zastaví.
- Špeciálne sekvencie zalomenia riadkov ponechaj v texte na tom istom riadku:
  - `\n`, `\r\n`, `\v` — zalomenie riadku v hre
  - `\t` — tabulátor
- Herné premenné v zložených zátvorkách (napr. `{mpercent}`, `{duration}`, `{value}`) **neprekladaj**.
- Môžeš editovať v akomkoľvek editore (VS Code, Notepad++, Poznámkový blok, CAT nástroje) — nástroj podporuje UTF-8 s BOM aj bez BOM, Windows `CRLF` aj Unix `LF`.

### 3. Import prekladu a vytvorenie balíčka (druhé spustenie)
1. Keď máš `PREKLAD.TXT` pripravený vedľa `ORIGINAL.TXT`, znova spusti `The Outer Worlds 2_TEXT_TOOL_Flego.exe`.
2. Nástroj automaticky naimportuje všetky preložené texty (vrátane duplicít), zabalí ich do UE 5.4 Zen patchu a vytvorí 3 výsledné súbory:
   ```text
   z_The Outer Worlds 2_SK_300_P.pak
   z_The Outer Worlds 2_SK_300_P.ucas
   z_The Outer Worlds 2_SK_300_P.utoc
   ```
3. Výstup sa uloží na tri miesta:
   - **Priamo do hry** → `<CestaKHre>\Content\Arkansas\Content\Paks\` (Xbox) alebo `<CestaKHre>\Arkansas\Content\Paks\` (Steam/Epic),
   - **Priečinok na zdieľanie** → `BALICEK_NA_ZDIELANIE\` (3 súbory + `INSTALACIA.txt`),
   - **ZIP archív na zdieľanie** → `z_The Outer Worlds 2_SK_300_P.zip`.

---

## Inštalácia vytvoreného prekladu (pre hráčov)

Skopíruj všetky 3 súbory (`z_The Outer Worlds 2_SK_300_P.pak`, `.ucas`, `.utoc`) do priečinka `Paks` v nainštalovanej hre:

- **Xbox Game Pass / Microsoft Store:**
  ```text
  <Disk>:\XboxGames\The Outer Worlds 2\Content\Arkansas\Content\Paks\
  ```
- **Steam / Epic Games:**
  ```text
  <Disk>:\...\The Outer Worlds 2\Arkansas\Content\Paks\
  ```

Pre odinštalovanie stačí tieto 3 súbory z priečinka `Paks` zmazať.

---

## Voliteľné parametre príkazového riadku

```powershell
# Ručné zadanie cesty k hre (funguje aj pretiahnutím priečinka na .exe)
& ".\The Outer Worlds 2_TEXT_TOOL_Flego.exe" --game-dir "F:\XboxGames\The Outer Worlds 2"

# Vytvoriť len balíček na zdieľanie bez kopírovania do priečinka hry
& ".\The Outer Worlds 2_TEXT_TOOL_Flego.exe" --no-install

# Vlastný pracovný priečinok a ukončenie bez čakania na Enter
& ".\The Outer Worlds 2_TEXT_TOOL_Flego.exe" --work-dir "D:\Preklad_TOW2" --no-pause
```

---

## Zostavenie zo zdrojového kódu (Build)

Požiadavky:
- Python 3.10+ (testované na Python 3.14)
- PyInstaller (`pip install pyinstaller`)
- `retoc.exe` v nadradenom priečinku vedľa `Tool_Source\`

Spustenie zostavenia:
```powershell
powershell -ExecutionPolicy Bypass -File ".\Tool_Source\build_exe.ps1"
```

---

## Riešenie problémov

- **Chyba `POCET RIADKOV SA NEZHODUJE`:** v `PREKLAD.TXT` pribudol alebo ubudol riadok oproti `ORIGINAL.TXT`. Skontroluj, či niektorý text nebol zalomený reálnym Enterom namiesto `\n`.
- **Nepodarilo sa zapísať do priečinka hry (`PermissionError`):** hra práve beží a drží súbory uzamknuté. Zatvor hru a skopíruj 3 súbory z priečinka `BALICEK_NA_ZDIELANIE\` alebo spusti nástroj znova.
- **Zmena umiestnenia hry na inom disku:** ak presunieš hru inam, zmaž súbor `tow2_tool_config.ini` (alebo pretiahni nový priečinok hry na `.exe`) a nástroj si cestu znova automaticky nájde.

---

## Poďakovanie
- **Autor nástroja a slovenského lokalizačného balíčka:** Flego
- **Zen / Legacy konverzia:** [retoc](https://github.com/trumank/retoc)
