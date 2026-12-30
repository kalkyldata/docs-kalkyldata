# Sajtkarta

Källa: frontmatter i `docs/`. Permalänkar är sajtens URL:er under `baseurl` `/docs-kalkyldata`.

Filnamn är engelska. Permalänkar är svenska.

## Topp

| Fil | Titel | nav | Permalink |
| --- | --- | --- | --- |
| `docs/index.md` | Kalkyldata | 0.5 | `/` |
| `docs/overview/index.md` | Översikt | 1 | `/oversikt/` |
| `docs/get-started/index.md` | Kom igång | 2 | `/kom-igang/` |
| `docs/user-guide/index.md` | Användarguide | 3 | `/anvandarguide/` |
| `docs/reference/index.md` | Referens | 4 | `/referens/` |
| `docs/administration/index.md` | Administration | 5 | `/administration/` |
| `docs/news/index.md` | Nyheter | 6 | `/nyheter/` |
| `docs/advanced/index.md` | För avancerade användare | 7 | `/avancerat/` |
| `docs/help/index.md` | Hjälp och felsökning | 8 | `/hjalp/` |
| `docs/legal/index.md` | Villkor och integritet | 9 | `/villkor/` |
| `docs/partner/index.md` | Partner och B2B | 10 | `/partner/` |

## Översikt — parent `Översikt`

| Fil | Titel | nav | Permalink |
| --- | --- | --- | --- |
| `docs/overview/what-is-kalkyldata.md` | Vad är Kalkyldata? | 1 | `/oversikt/vad-ar-kalkyldata/` |
| `docs/overview/how-to-navigate.md` | Så här hittar du hjälp | 2 | `/oversikt/navigera-guiden/` |
| `docs/overview/quickstart.md` | Snabbstart | 3 | `/oversikt/snabbstart/` |

## Kom igång — parent `Kom igång`

| Fil | Titel | nav | Permalink |
| --- | --- | --- | --- |
| `docs/get-started/create-account.md` | Skapa konto | 1 | `/kom-igang/skapa-konto/` |
| `docs/get-started/first-calculation.md` | Din första kalkyl | 2 | `/kom-igang/forsta-kalkylen/` |
| `docs/get-started/discount-letters.md` | Ladda upp rabattbrev | 3 | `/kom-igang/rabattbrev/` |
| `docs/get-started/core-concepts.md` | Grundbegrepp: del, uppgift och kalkylartikel | 4 | `/kom-igang/grundbegrepp/` |

## Användarguide

### Chat och AI-agenten — parent `Chat och AI-agenten`, grand_parent `Användarguide`

Avsnitt: `docs/user-guide/chat/index.md` → `/anvandarguide/chat/` (nav 1 under Användarguide)

| Fil | Titel | nav | Permalink |
| --- | --- | --- | --- |
| `docs/user-guide/chat/effective-prompts.md` | Skriv effektiva frågor | 1 | `/anvandarguide/chat/effektiva-fragor/` |
| `docs/user-guide/chat/quick-search.md` | Snabbsök i chatten | 2 | `/anvandarguide/chat/snabbsok/` |
| `docs/user-guide/chat/category-tree.md` | Mappträdet | 2.5 | `/anvandarguide/chat/mapptradet/` |
| `docs/user-guide/chat/tool-progress.md` | Verktygsindikering | 3 | `/anvandarguide/chat/verktygsindikering/` |
| `docs/user-guide/chat/inline-actions.md` | Inline-knappar i chatten | 4 | `/anvandarguide/chat/inline-knappar/` |
| `docs/user-guide/chat/project-info.md` | Projektinfo | 5 | `/anvandarguide/chat/projektinfo/` |
| `docs/user-guide/chat/project-documents.md` | Projekthandlingar | 6 | `/anvandarguide/chat/projekthandlingar/` |

### Kalkyl — parent `Kalkyl`, grand_parent `Användarguide`

Avsnitt: `docs/user-guide/calculation/index.md` → `/anvandarguide/kalkyl/` (nav 2)

| Fil | Titel | nav | Permalink |
| --- | --- | --- | --- |
| `docs/user-guide/calculation/manage-parts.md` | Skapa och hantera delar | 1 | `/anvandarguide/kalkyl/delar/` |
| `docs/user-guide/calculation/add-items.md` | Lägg till kalkylartiklar | 2 | `/anvandarguide/kalkyl/lagg-till-kalkylartiklar/` |
| `docs/user-guide/calculation/material-prices.md` | Materialpriser | 3 | `/anvandarguide/kalkyl/materialpriser/` |
| `docs/user-guide/calculation/search-and-filter.md` | Sök och filtrera i kalkylen | 4 | `/anvandarguide/kalkyl/sok-och-filtrera/` |
| `docs/user-guide/calculation/import-export.md` | Import och export av kalkyldata | 5 | `/anvandarguide/kalkyl/import-export/` |
| `docs/user-guide/calculation/price-optimization.md` | Prisoptimering | 6 | `/anvandarguide/kalkyl/prisoptimering/` |
| `docs/user-guide/calculation/comments-and-workflow.md` | Kommentarer | 7 | `/anvandarguide/kalkyl/kommentarer/` |
| `docs/reference/columns.md` | Kolumnreferens | 8 | `/anvandarguide/referens/kolumnreferens/` |

Kolumnreferens ligger fysiskt under `docs/reference/` men har `parent: "Kalkyl"` och `grand_parent: "Användarguide"`.

### Rapporter — parent `Rapporter`, grand_parent `Användarguide`

Avsnitt: `docs/user-guide/reports/index.md` → `/anvandarguide/rapporter/` (nav 3)

| Fil | Titel | nav | Permalink |
| --- | --- | --- | --- |
| `docs/user-guide/reports/create-offer.md` | Skapa en offert | 1 | `/anvandarguide/rapporter/skapa-offert/` |
| `docs/user-guide/reports/pricing-profiles.md` | Prisstrategier och profiler | 2 | `/anvandarguide/rapporter/prisstrategier-och-profiler/` |
| `docs/user-guide/reports/print-and-pdf.md` | Utskrift och PDF | 4 | `/anvandarguide/rapporter/utskrift-och-pdf/` |
| `docs/user-guide/reports/terms-header-footer.md` | Validering och felsökning av rapporter | 5 | `/anvandarguide/rapporter/validering/` |

### Kalkylartiklar — parent `Kalkylartiklar`, grand_parent `Användarguide`

Avsnitt: `docs/user-guide/items/index.md` → `/anvandarguide/kalkylartiklar/` (nav 4)

| Fil | Titel | nav | Permalink |
| --- | --- | --- | --- |
| `docs/user-guide/items/create-item.md` | Skapa egna kalkylartiklar | 1 | `/anvandarguide/kalkylartiklar/skapa/` |
| `docs/user-guide/items/fork-item.md` | Forka och anpassa | 2 | `/anvandarguide/kalkylartiklar/forka/` |
| `docs/user-guide/items/favorites.md` | Favoriter | 3 | `/anvandarguide/kalkylartiklar/favoriter/` |
| `docs/user-guide/items/publish-and-share.md` | Publicera och dela | 4 | `/anvandarguide/kalkylartiklar/publicera-och-dela/` |

## Referens — parent `Referens`

| Fil | Titel | nav | Permalink |
| --- | --- | --- | --- |
| `docs/reference/terminology.md` | Terminologi | 1 | `/referens/terminologi/` |
| `docs/reference/search-syntax.md` | Söksyntax | 2 | `/referens/soksyntax/` |
| `docs/reference/calculation-rules.md` | Beräkningsregler | 3 | `/referens/berakningsregler/` |
| `docs/reference/ai-actions.md` | Vad AI-agenten kan göra | 4 | `/referens/ai-atgarder/` |
| `docs/reference/report-config.md` | Rapportkonfiguration | 5 | `/referens/rapportkonfiguration/` |
| `docs/reference/data-sources.md` | Prislistor och tidlistor | 6 | `/referens/prislistor-och-tidlistor/` |

## Administration — parent `Administration`

| Fil | Titel | nav | Permalink |
| --- | --- | --- | --- |
| `docs/administration/account.md` | Konto och inställningar | 1 | `/administration/konto/` |
| `docs/administration/pricing-profiles.md` | Hantera prisprofiler | 2 | `/administration/prisprofiler/` |
| `docs/administration/price-lists.md` | Prislistor | 3 | `/administration/prislistor/` |
| `docs/administration/discount-letters.md` | Hantera rabattbrev | 4 | `/administration/rabattbrev/` |

Prislistor renderar `_data/pricelists/`.

## För avancerade användare — parent `För avancerade användare`

| Fil | Titel | nav | Permalink |
| --- | --- | --- | --- |
| `docs/advanced/json-overview.md` | Bygga kalkylartiklar med JSON | 1 | `/avancerat/json-oversikt/` |
| `docs/advanced/json-format.md` | JSON-formatet för en kalkylartikel | 2 | `/avancerat/json-format/` |
| `docs/advanced/json-comments.md` | Kommentarer och noteringar i JSON | 3 | `/avancerat/json-kommentarer/` |
| `docs/advanced/kdx-format.md` | Utbytesformatet kdx/1 | 4 | `/avancerat/kdx-format/` |
| `docs/advanced/github-contribute.md` | Bidra till artikelbiblioteket via GitHub | 5 | `/avancerat/github-bidrag/` |
| `docs/advanced/validate-json.md` | Validera och felsök din JSON | 6 | `/avancerat/validera-json/` |
| `docs/advanced/api-integration.md` | API och integrationer | 7 | `/avancerat/api/` |
| `docs/advanced/replacement-rules.md` | Ersättningsregler | 8 | `/avancerat/ersattningsregler/` |
| `docs/advanced/github-contribute-rules.md` | Bidra med ersättningsregler via GitHub | 9 | `/avancerat/github-bidrag-ersattningsregler/` |

## Nyheter — parent `Nyheter`

| Fil | Titel | nav | Permalink | Data |
| --- | --- | --- | --- | --- |
| `docs/news/whats-new.md` | Vad är nytt? | 1 | `/nyheter/vad-ar-nytt/` | `_data/news/` |
| `docs/news/changelog.md` | Changelog | 2 | `/nyheter/changelog/` | `_data/changelog/` |

## Hjälp — parent `Hjälp och felsökning`

| Fil | Titel | nav | Permalink |
| --- | --- | --- | --- |
| `docs/help/faq.md` | Vanliga frågor | 1 | `/hjalp/vanliga-fragor/` |
| `docs/help/error-messages.md` | Felmeddelanden och åtgärder | 2 | `/hjalp/felmeddelanden/` |
| `docs/help/contact-support.md` | Kontakta support | 3 | `/hjalp/kontakt/` |

## Villkor — parent `Villkor och integritet`

| Fil | Titel | nav | Permalink |
| --- | --- | --- | --- |
| `docs/legal/user-terms.md` | Användarvillkor | 1 | `/villkor/anvandarvillkor/` |
| `docs/legal/integrity.md` | Integritet och personuppgifter | 2 | `/villkor/integritet/` |
| `docs/legal/ai-data-processing.md` | AI och databehandling | 3 | `/villkor/ai-och-databehandling/` |
| `docs/legal/cookies.md` | Cookies och lokal lagring | 4 | `/villkor/cookies/` |

Parallella källtexter: `docs/legal/*.txt`.

## Partner — parent `Partner och B2B`

Avsnitt: `docs/partner/index.md` → `/partner/` (nav 10)

| Fil | Titel | nav | Permalink |
| --- | --- | --- | --- |
| `docs/partner/for-suppliers.md` | För leverantörer och partners | 1 | `/partner/for-leverantorer/` |
| `docs/partner/data-services.md` | Datatjänster, API och MCP | 2 | `/partner/datatjanster/` |

## Bilder

| Fil | Används på |
| --- | --- |
| `assets/images/kalkyldata-mark.svg` | Sidhuvud och favicon, samma märke som kalkyldata.se |
| `assets/images/kalkyl-overview.png` | Startsida, standard-OG |
| `assets/images/kalkyl-vyer.png` | Vad är Kalkyldata? |
| `assets/images/kalkyl-snabbsok.png` | Snabbsök |
| `assets/images/kalkyl-mapptrad.png` | Mappträdet |
| `assets/images/kalkyl-ersattning.png` | Prisoptimering |
| `assets/images/kalkyl-rabattbrev.png` | Ladda upp rabattbrev |
