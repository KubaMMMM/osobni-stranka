# Osobní stránka – Jakub Macek

Školní projekt: přístupná osobní stránka, která se přizpůsobuje nastavení uživatele
(tmavý režim, vyšší kontrast, omezení pohybu a průhlednosti, vynucené barvy)
a splňuje WCAG 2.2 na úrovni AA.

**Nasazená stránka:** https://kubammmm.github.io/osobni-stranka/

## Co na stránce je

- úvod se jménem a navigace na jednotlivé sekce
- sekce O mně s obrázkem
- tři projekty, každý s obrázkem a popisem
- tabulka dovedností
- kontakt (odkaz na GitHub)

## Soubory

| Soubor | Obsah |
| --- | --- |
| `index.html` | obsah stránky |
| `css/style.css` | styly včetně všech media rules |
| `img/` | obrázky (SVG) |
| `ACCESSIBILITY.md` | zpráva o přístupnosti a tabulka kritérií WCAG 2.2 |
| `.github/workflows/pages.yml` | automatické nasazení na GitHub Pages po pushi do `main` |

## Jak stránku spustit lokálně

Stačí otevřít `index.html` v prohlížeči. Media rules se dají vyzkoušet v Chrome DevTools:
Ctrl+Shift+P, „Show Rendering“, „Emulate CSS media feature“.

## Media rules

| Pravidlo | Co se mění a proč |
| --- | --- |
| Šířka okna (`min-width`) | Ve třech zlomech (40, 60 a 80 em) se navigace z pod sebe přeskupí do řádku a projekty do více sloupců, aby stránka byla čitelná od telefonu po široký monitor bez vodorovného posuvníku. |
| `prefers-color-scheme: dark` | Přepnou se CSS proměnné na tmavé barvy a `color-scheme` ztmaví i posuvníky, aby stránka neoslňovala lidi, kteří mají v systému tmavý režim; kontrast textu zůstává nad 4,5 : 1. |
| `prefers-contrast: more` | Text má kontrast alespoň 7 : 1 (AAA), okraje jsou silnější a černé, odkazy podtržené a za textem nejsou přechody, protože lidé se slabším zrakem potřebují co nejjasnější rozlišení textu a ovládacích prvků. |
| `prefers-reduced-motion: reduce` | Vypne se animace objevení karet, plynulé rolování a posun odkazů v navigaci, protože pohyb může lidem s vestibulární poruchou způsobit závrať; stav odkazu je dál poznat podle barvy a podtržení. |
| `prefers-reduced-transparency: reduce` | Poloprůhledné pozadí karet a navigace se nahradí plnou barvou a zruší se rozostření (`backdrop-filter`), protože průhlednost může zhoršit čitelnost textu. |
| `forced-colors: active` | Karty, tabulka a odkazy v navigaci mají okraj se systémovými barvami (`CanvasText`, `LinkText`) a fokus silný `outline` v barvě `Highlight`, protože stíny a vlastní barvy systém v tomto režimu zahodí. |
| Kombinace | Při tmavém režimu a vyšším kontrastu zároveň je bílý text na černém pozadí, jinak by pravidlo pro kontrast tmavý režim přepsalo na světlý. |
