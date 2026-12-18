# Kända luckor och inkonsekvenser

Åtgärda bara när uppdraget gäller just detta. Annars lämna orört och undvik att sprida mönstret vidare.

## Navigation

Flera syskon delar samma `nav_order`. Just the Docs faller då tillbaka på titelordning.

| Grupp | Krock |
| --- | --- |
| Topp | Referens och Administration har båda `nav_order: 4` |
| Topp | För avancerade användare och Nyheter har båda `nav_order: 6` |
| Kalkyl | Materialpriser, Kommentarer och Prisoptimering har alla `7` |
| Referens | Terminologi och Söksyntax har båda `2` |
| Referens | Vad AI-agenten kan göra och Rapportkonfiguration har båda `4` |
| Administration | Hantera prisprofiler och Prislistor har båda `2` |
| Avancerat | API och Ersättningsregler har båda `7` |

`docs/reference/columns.md` ligger i `docs/reference/` men har `parent: "Kalkyl"` och permalink `/anvandarguide/referens/kolumnreferens/`.

Flera sidor under Användarguide saknar `grand_parent: "Användarguide"`, bland annat de flesta kalkylsidor. Chat-, rapport- och kalkylartikelsidor har det oftast.

## Länkar

`docs/partner/index.md` använder rotabsoluta länkar:

- `/avancerat/kdx-format/`
- `/hjalp/kontakt/`

`check-doc-links.py` flaggar `](/...)`. CI kan därför faila tills de byts till `relative_url`.

README pekar både på `kalkyldata.github.io/docs-kalkyldata/` och `docs.kalkyldata.se`. `_config.yml` använder GitHub Pages-URL:en.

## Innehåll och metadata

- `docs/user-guide/reports/terms-header-footer.md` har titeln **Validering och felsökning av rapporter**, inte villkor/sidhuvud.
- `docs/index.md` har inbäddad HTML/JS för startsidan.
- Nyheter, changelog och vissa referenssidor har ociterad YAML.
- `docs/legal/*.txt` är parallella källtexter till Markdown-sidorna.
- `LICENSE` är Just the Docs MIT-licens från mallen, inte en Kalkyldata-produktlicens.
- `Gemfile.lock` och `.ruby-version` saknas. CI pinnar Ruby 3.3.
- `assets/images/images.txt` är tom.
- FAQ har `AI_METADATA` bara på frågan om att byta namn på kalkyl.

## Produktpåståenden att inte hitta på

Partner-sidan beskriver API, MCP-verktyg, CDN och SLA. Behandla det som publicerad partnertext. Utöka inte listan med påhittade endpoints.

Avancerat API: åtkomst ges efter förfrågan. Det finns inget självbetjäningsflöde för API-nycklar i appen.
