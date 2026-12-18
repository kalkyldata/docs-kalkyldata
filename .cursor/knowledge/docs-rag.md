# Docs RAG

n8n-flödet **Docs RAG - Retrieval (Markdown) - Optimerad** (`dSqXu7iwfEbEaXpE`) är publicerat och aktivt. Det fyller Postgres-tabellen `public.docs_pg`, som assistenten söker i.

Det läser källfiler på `main` i `kalkyldata/docs-kalkyldata`, inte den färdigrenderade HTML-sajten.

## När det körs

- Varje natt **03:20**, som säkerhetsnät
- Vid push till `main`, om ändringen rör `docs/**/*.md` eller `_data/news|pricelists/`
- Manuellt från n8n

En push som bara ändrar tema, arbetsfiler eller CI startar inte om indexeringen.

## Vad som indexeras

- Markdown under `docs/`
- JSON-poster i `_data/news/` och `_data/pricelists/`

Changelog indexeras inte. Varken mallen `docs/news/changelog.md` eller posterna i `_data/changelog/` läses in. De är releasehistorik och blir brus i sökningen.

De här mallarna indexeras inte, eftersom deras innehåll är Liquid och posterna kommer från JSON:

- `docs/news/whats-new.md`
- `docs/administration/price-lists.md`

`README.md`, `AGENTS.md`, `CONTRIBUTING.md` och `.cursor/` ingår inte.

## Hur texten delas

Texten delas vid rubriker (`#` till `###`). Rubriken följer med i varje bit. En bit som är längre än 1200 tecken delas vidare, med 150 teckens överlapp. Embeddings skapas med OpenAI `text-embedding-3-small`.

Nyhets- och prislistposter får sajtadressen till sin sida:

- `/nyheter/vad-ar-nytt/`
- `/administration/prislistor/`

## Hur tabellen byts

1. `docs_pg_staging` skapas som en kopia av `docs_pg`.
2. Alla valda filer skrivs till staging.
3. `docs_pg` töms och fylls från staging i samma transaktion.

Den gamla kunskapsbasen ligger kvar tills den nya är färdig. Varje sparning till staging sätter först en tidsgräns på 60 sekunder. En insert som inte blir klar avbryts och försöks en gång till. Lyckas det inte byts tabellen inte.
