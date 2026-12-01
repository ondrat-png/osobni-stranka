# Zpráva o přístupnosti

## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse (Accessibility) | 100 | 100 |
| WAVE (Errors a Contrast Errors) | 0 Errors, 0 Contrast Errors | 0 Errors, 0 Contrast Errors |
| Test klávesnicí | Přeskočení na obsah i odkazy funkční | Splněno (všechny prvky dostupné, fokus viditelný) |

## Nalezené problémy a jejich opravy

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| Fotografie v sekci O mně vedle textu snižovala čitelnost při velkém zvětšení | Ruční test zvětšení (200 % a 400 %) | `b85e450` | 1.4.10 |
| Klikací plocha odkazů v navigaci měla výšku jen 19 px (pod minimem 24 × 24 px) | Kontrola rozměrů v Chrome DevTools | `1e709f0` | 2.5.8 |
| Anglické výrazy (Python, HTML, CSS, JavaScript, E-mail) v českém textu neměly označený jazyk | Ruční kontrola zdrojového kódu `index.html` | `7dd44c3` | 3.1.2 |

## Test media rules

| Nastavení | Co jsem při emulaci viděl | V pořádku |
| --- | --- | --- |
| prefers-color-scheme: dark | Tmavé pozadí (`#121212`), světlý text (`#f3f4f6`) a upravená barva odkazů (`#60a5fa`) s vysokým kontrastem | Ano |
| prefers-contrast: more | Čistě bílé/černé pozadí, silnější rámečky (2 px) a tučné podtržené odkazy | Ano |
| prefers-reduced-motion: reduce | Vypnuto plynulé posouvání (`scroll-behavior: auto`) i veškeré přechody a animace | Ano |
| prefers-reduced-transparency: reduce | Vypnuto rozmazání pozadí (`backdrop-filter: none`) a použito plné pozadí karet | Ano |
| forced-colors: active | Stránka se plně přizpůsobila systémovým barvám (`Canvas`, `CanvasText`, `LinkText`, `Highlight`) | Ano |

## Kritéria WCAG 2.2 úrovně A a AA

Specifikace: https://www.w3.org/TR/WCAG22/ (kritérium najdete podle čísla).
Úrovně A a AA mají dohromady 55 kritérií (31 úrovně A a 24 úrovně AA). Kritérium
4.1.1 Parsing bylo ve verzi 2.2 odstraněno, proto v tabulce není.

### 1 Perceivable (vnímatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 1.1.1 | Non-text Content | A | Splněno | Všechny obrázky (`foto.jpeg`, `projekt1.jpg`–`projekt3.jpg`) mají výstižný atribut `alt` |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | Na stránce není žádný zvukový ani video záznam |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | Na stránce není žádné předtočené video |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | Na stránce není žádné video |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | Na stránce není žádný živý přenos |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | Na stránce není žádné video |
| 1.3.1 | Info and Relationships | A | Splněno | Použity sémantické značky (`header`, `nav`, `main`, `section`, `article`, `footer`), nadpisy `h1`–`h3` a tabulka s `caption` a `th scope` |
| 1.3.2 | Meaningful Sequence | A | Splněno | Pořadí prvků v HTML odpovídá vizuálnímu zobrazení i čtení ve čtečce VoiceOver |
| 1.3.3 | Sensory Characteristics | A | Splněno | Navigace a popisky se neodkazují pouze na tvar, barvu nebo umístění na obrazovce |
| 1.3.4 | Orientation | AA | Splněno | Stránka funguje na výšku i na šířku bez uzamčení orientace |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | Na stránce není žádný vstupní formulář |
| 1.4.1 | Use of Color | A | Splněno | Odkazy jsou kromě barvy odlišeny podtržením, fokus má výrazný obrys |
| 1.4.2 | Audio Control | A | Nevztahuje se | Na stránce se automaticky nepřehrává žádný zvuk |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | Kontrast textu vůči pozadí přesahuje 4,5:1 ve světlém i tmavém režimu (ověřeno v WAVE a DevTools) |
| 1.4.4 | Resize Text | AA | Splněno | Velikosti jsou v relativních jednotkách (`rem`, `em`), text lze zvětšit na 200 % bez ztráty obsahu |
| 1.4.5 | Images of Text | AA | Splněno | Veškerý text je zapsán přímo v HTML, nikoli jako součást obrázků |
| 1.4.10 | Reflow | AA | Splněno | Responzivní rozložení se při zvětšení na 400 % zalomí do jednoho sloupce bez vodorovného posuvníku (opraveno v commitu `b85e450`) |
| 1.4.11 | Non-text Contrast | AA | Splněno | Rámečky karet, buněk tabulky i obrys fokusu `:focus-visible` mají dostatečný kontrast vůči okolí |
| 1.4.12 | Text Spacing | AA | Splněno | Otestováno v DevTools se zvýšeným `line-height`, `letter-spacing` a `word-spacing` – žádný text se neořízl ani nepřekryl |
| 1.4.13 | Content on Hover or Focus | AA | Nevztahuje se | Na stránce se při najetí myší ani při fokusu nezobrazuje žádný dodatečný plovoucí obsah |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | Celá stránka včetně přeskočení na obsah a všech odkazů je plně ovladatelná klávesnicí |
| 2.1.2 | No Keyboard Trap | A | Splněno | Klávesnicí lze projít celou stránkou tam i zpět (`Tab` / `Shift+Tab`) bez uvíznutí fokusu |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | Stránka nepoužívá žádné jednopísmenné klávesové zkratky |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | Na stránce nejsou žádné časové limity |
| 2.2.2 | Pause, Stop, Hide | A | Nevztahuje se | Na stránce není žádný automaticky se pohybující ani blikající obsah |
| 2.3.1 | Three Flashes or Below Threshold | A | Splněno | Stránka neobsahuje žádné blikající prvky |
| 2.4.1 | Bypass Blocks | A | Splněno | Na začátku stránky je odkaz `Přejít na obsah` mířící na `#obsah` |
| 2.4.2 | Page Titled | A | Splněno | Stránka má výstižný nadpis v `<title>Ondřej Tomášek - osobní stránka</title>` |
| 2.4.3 | Focus Order | A | Splněno | Pořadí procházení klávesou `Tab` odpovídá logickému pořadí čtení odshora dolů |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | Všechny odkazy mají srozumitelný text (O mně, Projekty, Dovednosti, Kontakt a e-mailová adresa) |
| 2.4.5 | Multiple Ways | AA | Nevztahuje se | Jde o jednostránkovou prezentaci, nikoli web s více podstránkami |
| 2.4.6 | Headings and Labels | AA | Splněno | Všechny sekce a sloupce/řádky tabulky mají výstižné nadpisy a záhlaví |
| 2.4.7 | Focus Visible | AA | Splněno | Aktivní fokus je zřetelně zvýrazněn pomocí `:focus-visible` s obrysem `3px solid` |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | Splněno | Stránka nepoužívá pevně ukotvené prvky, takže prvek s fokusem není nikdy zakryt |
| 2.5.1 | Pointer Gestures | A | Nevztahuje se | Ovládání nevyžaduje vícedotyková gesta ani tažení po dráze |
| 2.5.2 | Pointer Cancellation | A | Splněno | Odkazy se aktivují standardně až po uvolnění tlačítka myši nebo klávesy |
| 2.5.3 | Label in Name | A | Splněno | Viditelný text všech odkazů odpovídá jejich přístupnému názvu |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | Stránka nereaguje na naklánění ani pohyb zařízení |
| 2.5.7 | Dragging Movements (nové) | AA | Nevztahuje se | Na stránce nejsou žádné prvky ovládané přetahováním |
| 2.5.8 | Target Size (Minimum) (nové) | AA | Splněno | Odkazy v navigaci mají minimální rozměr 24 × 24 px (`min-width`, `min-height`, `padding` z commitu `1e709f0`), e-mail má dostatečný odstup v řádku |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | Hlavní jazyk stránky je nastaven v `<html lang="cs">` |
| 3.1.2 | Language of Parts | AA | Splněno | Anglické výrazy (Python, HTML, CSS, JavaScript, E-mail) jsou označeny pomocí `<span lang="en">` v commitu `7dd44c3` |
| 3.2.1 | On Focus | A | Splněno | Samotné zaostření prvku klávesnicí nevyvolává žádnou neočekávanou změnu kontextu |
| 3.2.2 | On Input | A | Nevztahuje se | Na stránce nejsou žádné formulářové vstupy měnící nastavení |
| 3.2.3 | Consistent Navigation | AA | Nevztahuje se | Web tvoří jediná stránka, takže se navigace neopakuje napříč více stránkami |
| 3.2.4 | Consistent Identification | AA | Nevztahuje se | Web tvoří jediná stránka bez opakovaných komponent na více stránkách |
| 3.2.6 | Consistent Help (nové) | A | Nevztahuje se | Stránka neobsahuje opakovaný blok nápovědy napříč více stránkami |
| 3.3.1 | Error Identification | A | Nevztahuje se | Na stránce není žádný formulář |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | Na stránce nejsou žádné formulářové vstupy |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | Na stránce není žádný formulář |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | Na stránce neprobíhají žádné právní, finanční ani datové transakce |
| 3.3.7 | Redundant Entry (nové) | A | Nevztahuje se | Na stránce se nezadávají žádné údaje |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | Nevztahuje se | Na stránce není žádné přihlašování |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | Všechny prvky používají standardní sémantické HTML značky a atributy `aria-label` / `aria-labelledby` se správným názvem a rolí |
| 4.1.3 | Status Messages | AA | Nevztahuje se | Na stránce se dynamicky nezobrazují žádné stavové zprávy |