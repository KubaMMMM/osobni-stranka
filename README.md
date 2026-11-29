# Osobní stránka

Školní projekt: přístupná osobní stránka, která se přizpůsobuje nastavení uživatele
(tmavý režim, vyšší kontrast, omezení pohybu a průhlednosti, vynucené barvy).

## Media rules

| Pravidlo | Co se mění a proč |
| --- | --- |
| Šířka okna (`min-width`) | Ve třech zlomech (40, 60 a 80 em) se navigace z pod sebe přeskupí do řádku a projekty do více sloupců, aby stránka byla čitelná od telefonu po široký monitor bez vodorovného posuvníku. |
| `prefers-color-scheme: dark` | Přepnou se CSS proměnné na tmavé barvy a `color-scheme` ztmaví i posuvníky, aby stránka neoslňovala lidi, kteří mají v systému tmavý režim; kontrast textu zůstává nad 4,5 : 1. |
| `prefers-contrast: more` | TODO |
| `prefers-reduced-motion: reduce` | TODO |
| `prefers-reduced-transparency: reduce` | TODO |
| `forced-colors: active` | TODO |
| Kombinace | TODO |
