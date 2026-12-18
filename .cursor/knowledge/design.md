# Utseende

Sajten är hjälp, nyheter, guider och manual för Kalkyldata. Färg, typsnitt och storlek ska följa [kalkyldata.se](https://kalkyldata.se/). Mätvärdena är tagna från appens CSS-variabler.

## Tokens

Källa i repot: `_sass/custom/setup.scss`. Just the Docs läser dem via `_sass/color_schemes/kalkyldata.scss`.

| Token | Värde | I appen |
| --- | --- | --- |
| Text | `hsl(0 0% 2%)` | `--foreground` |
| Dämpad text | `hsl(0 0% 39%)` | `--muted-foreground` |
| Sidbakgrund | `hsl(40 13% 97%)` | `--background` |
| Sidomeny | `hsl(40 9% 93%)` | `--sidebar-bg` |
| Hover | `hsl(45 7% 89%)` | `--sidebar-hover` |
| Aktiv | `hsl(45 7% 86%)` | `--sidebar-active` |
| Kant | `hsl(40 6% 89%)` | `--border` |
| Knapp | samma som text, vit text | `--primary` |
| Tid | `#2f6f6b` | `--calc-time` |
| Material | `#7a5c2e` | `--calc-money` |
| Radie | `0.75rem` | `--radius` |

Typsnitt: **Geist** 400/500/600. Kod: **JetBrains Mono**. Laddas i `_includes/head_custom.html`.

## Storlekar

Manualen är lite luftigare än appens täta paneler, men samma skala.

| Yta | Storlek | Vikt |
| --- | --- | --- |
| Brödtext | 16 px | 400 |
| Navigation, korttext, sök | 14 px | 400 |
| H1 | 28 px | 600 |
| H2 | 20 px | 600 |
| H3 | 17 px | 600 |
| Radhöjd i text | 1.6 | |

Ändra storlek i `setup.scss` (`$kl-text-*`). Färgschemat mappar dem till Just the Docs `$font-size-5`–`$font-size-8`.

## Ram

Sidhuvudet visar märket från kalkyldata.se och namnet **Kalkyldata**. Märket är 18 px, namnet 15 px, samma mått som appens sidhuvud. Märket ligger i `assets/images/kalkyldata-mark.svg` och ritas av `_includes/title.html`.

Sökfältet säger **Sök i dokumentationen**. Sidfoten pekar på appen, support och villkor. Länken **Öppna Kalkyldata** ligger i sidhuvudet.
