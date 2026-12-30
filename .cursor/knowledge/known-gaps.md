# Kända luckor och inkonsekvenser

Åtgärda bara när uppdraget gäller just detta. Annars lämna orört och undvik att sprida mönstret vidare.

## Navigation

`docs/reference/columns.md` ligger i `docs/reference/` men hör till Kalkyl i menyn. Permalinken är `/anvandarguide/referens/kolumnreferens/`.

## Länkar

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

Sidan Datatjänster, API och MCP beskriver API, MCP-verktyg, CDN och SLA. Behandla det som publicerad partnertext. Utöka inte listan med påhittade endpoints.

Avancerat API: åtkomst ges efter förfrågan. Det finns inget självbetjäningsflöde för API-nycklar i appen.
