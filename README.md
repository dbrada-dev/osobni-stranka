# Osobní stránka

Jednoduchá statická osobní vizitka s moderním responzivním CSS. Stránka představuje mé zaměření, přehled vybraných projektů v Javě a Rustu, přehled dovedností a kontaktní údaje.

Web je navržen s důrazem na přístupnost (splňuje WCAG 2.2 úrovně AA), plnou ovladatelnost z klávesnice a podporu systémových uživatelských preferencí.

## Nasazená verze

- **GitHub Pages:** [https://dbrada-dev.github.io/osobni-stranka/](https://dbrada-dev.github.io/osobni-stranka)

## Media rules

| Pravidlo | Co se mění a proč |
| :--- | :--- |
| `@media (min-width: 30em)` | Zvětšuje velikost nadpisů, maximální šířku obrázků a mezery v mřížce (včetně úpravy odsazení patičky), aby stránka lépe využila prostor na větších mobilních displejích. |
| `@media (min-width: 45em)` | Mění rozvržení mřížky z jednoho sloupce na dvousloupcové zobrazení obsahu a navigace vedle sebe a zvětšuje vnitřní odsazení, aby se na tabletech a menších monitorech efektivně využila šířka obrazovky. |
| `@media (min-width: 75em)` | Omezuje maximální šířku hlavního kontejneru na `75rem`, upravuje poměr sloupců a povoluje větší obrázky, aby řádky textu zůstaly na širokých monitorech pohodlně čitelné. |
| `@media (prefers-color-scheme: dark)` | Přepíná barevné proměnné na tmavé pozadí se světlým textem při zachování dostatečného kontrastu, aby se snížila únava očí při prohlížení v tmavém prostředí. |
| `@media (prefers-contrast: more)` | Zvyšuje kontrast barev na úroveň WCAG AAA, zesiluje okraje prvků, podtrhává odkazy a odstraňuje barevné přechody i rozostření, aby byl obsah maximálně čitelný pro uživatele se zrakovým znevýhodněním. |
| `@media (prefers-reduced-motion: reduce)` | Vypíná plynulé posouvání stránky (`scroll-behavior: auto`), vstupní animaci karet i přechodové efekty odkazů, aby pohyb na stránce nezpůsoboval nevolnost či nesoustředěnost citlivým uživatelům. |
| `@media (prefers-reduced-transparency: reduce)` | Nahrazuje poloprůhledné pozadí karet a efekt rozostření (`backdrop-filter`) plnou barvou povrchu, aby text zůstal dobře čitelný bez rušivého prosvítání pozadí. |
| `@media (forced-colors: active)` | Nahrazuje potlačené stíny a vlastní pozadí viditelnými okraji (`border`) a zvýrazněním fokusu (`outline`) pomocí systémových klíčových slov barev, aby zůstaly ovládací prvky a karty zřetelné v režimu vysokého kontrastu systému. |
