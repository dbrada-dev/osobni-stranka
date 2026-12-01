# Zpráva o přístupnosti

Příklady řádků nahraďte vlastními výsledky. Zapište alespoň tři skutečné nálezy
a u každého hash commitu, který ho opravil (najdete ho v `git log --oneline`).

## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse (Accessibility) | `bce8a61` | `bf6c6db` |
| WAVE (Errors a Contrast Errors) | `bce8a61` | `bf6c6db` |
| Test klávesnicí | `bce8a61` | `bf6c6db` |

## Nalezené problémy a jejich opravy

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| Links overflow at 320px | Testing | `af98df9` | 1.4.10 |
| No skip to content button | Testing | `af98df9` | 2.4.1 |
| Nav hover (and focus) does not contrast enough | Testing | `af98df9` | 1.4.11 / 2.4.7 |

## Test media rules

| Nastavení | Co jsem při emulaci viděl | V pořádku |
| --- | --- | --- |
| prefers-color-scheme: dark | Dark mode | `+` |
| prefers-contrast: more | Less but more visible colors | `+` |
| prefers-reduced-motion: reduce | No animations, just instant moves | `+` |
| prefers-reduced-transparency: reduce | Slightly different surface color | `+` |
| forced-colors: active | contrast-more, but different | `+` |

## Kritéria WCAG 2.2 úrovně A a AA

Specifikace: https://www.w3.org/TR/WCAG22/ (kritérium najdete podle čísla).
Úrovně A a AA mají dohromady 55 kritérií (31 úrovně A a 24 úrovně AA). Kritérium
4.1.1 Parsing bylo ve verzi 2.2 odstraněno, proto v tabulce není.

U každého kritéria nahraďte TODO. Ve sloupci Stav ponechte jedno ze tří slov:

- **Splněno**: do posledního sloupce napište, kde a jak (například „všechny obrázky mají alt“).
- **Nevztahuje se**: do posledního sloupce napište, proč (například „na stránce není video“).
- **Nesplněno**: kritérium opravte a stav změňte. V odevzdané verzi nesmí zůstat žádné
  Nesplněno ani TODO.

Kritéria označená „nové“ přibyla ve verzi 2.2.

### 1 Perceivable (vnímatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 1.1.1 | Non-text Content | A | Splněno | Non-decorative imgs have alt, visual range in table has narrating alternative |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | No video/audio |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | No video/audio |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | No video/audio |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | No audio |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | No audio |
| 1.3.1 | Info and Relationships | A | Splněno | HTML structure |
| 1.3.2 | Meaningful Sequence | A | Splněno | HTML contents |
| 1.3.3 | Sensory Characteristics | A | Splněno | Nav menu |
| 1.3.4 | Orientation | AA | Splněno | Nothing obstructs anything else |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | No input field |
| 1.4.1 | Use of Color | A | Splněno | Nav border, link underscores |
| 1.4.2 | Audio Control | A | Nevztahuje se | No audio |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | Headings and text in both light and dark mode |
| 1.4.4 | Resize Text | AA | Splněno | Font does not break and web scales to lower resolution to compensate |
| 1.4.5 | Images of Text | AA | Splněno | Images serve decorative or presentation purpose |
| 1.4.10 | Reflow | AA | Splněno | Links can break, needed at 320px |
| 1.4.11 | Non-text Contrast | AA | Splněno | Nav menu |
| 1.4.12 | Text Spacing | AA | Splněno | CSS in body {} and p {} |
| 1.4.13 | Content on Hover or Focus | AA | Splněno | Nav menu and links |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | Nav menu and links |
| 2.1.2 | No Keyboard Trap | A | Splněno | No elements traps TAB |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | No shortcuts |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | No timers |
| 2.2.2 | Pause, Stop, Hide | A | Nevztahuje se | No such element |
| 2.3.1 | Three Flashes or Below Threshold | A | Nevztahuje se | No flashing element |
| 2.4.1 | Bypass Blocks | A | Splněno | Skip to content button |
| 2.4.2 | Page Titled | A | Splněno | Page has a title set |
| 2.4.3 | Focus Order | A | Splněno | No links have priority over another |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | Only nav and contact links |
| 2.4.5 | Multiple Ways | AA | Nevztahuje se | Single page only |
| 2.4.6 | Headings and Labels | AA | Splněno | Sections have describing headings |
| 2.4.7 | Focus Visible | AA | Splněno | Border shown and same as hover indication is shown |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | Splněno | Only indication, not obstruction is shown |
| 2.5.1 | Pointer Gestures | A | Splněno | Only links that can be click using a single pointer |
| 2.5.2 | Pointer Cancellation | A | Splněno | Link click need to be executed (essential) |
| 2.5.3 | Label in Name | A | Splněno | All such elements are self explanatory or have alt text |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | No such input needed |
| 2.5.7 | Dragging Movements (nové) | AA | Splněno | Only dragging needed is scroll |
| 2.5.8 | Target Size (Minimum) (nové) | AA | Splněno | Nav has enough padding |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | Page has lang attribute |
| 3.1.2 | Language of Parts | AA | Splněno | Page follows page language |
| 3.2.1 | On Focus | A | Splněno | No such element |
| 3.2.2 | On Input | A | Nevztahuje se | No such input component |
| 3.2.3 | Consistent Navigation | AA | Nevztahuje se | Single page only |
| 3.2.4 | Consistent Identification | AA | Nevztahuje se | Single page only |
| 3.2.6 | Consistent Help (nové) | A | Nevztahuje se | Single page only |
| 3.3.1 | Error Identification | A | Nevztahuje se | No input element |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | No input element |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | No input element |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | No such functionality |
| 3.3.7 | Redundant Entry (nové) | A | Nevztahuje se | No input element |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | Nevztahuje se | No such element |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | All controls have labels |
| 4.1.3 | Status Messages | AA | Nevztahuje se | No such element |
