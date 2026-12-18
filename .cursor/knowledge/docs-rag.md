# Docs RAG

n8n-flödet **Docs RAG - Retrieval (Markdown) - Optimerad** (`dSqXu7iwfEbEaXpE`) är publicerat och aktivt. Det är kunskapsbasen som läser den här sajtens källfiler och lägger dem i Postgres.

Det läser **Markdown i GitHub-repot** `kalkyldata/docs-kalkyldata` på `main`, inte den färdigrenderade sajten.

## Körning

- Schema: varje dag **03:20**
- Manuell start finns också
- Senast känt lyckat körningstillfälle: samma dag som den här noten skrevs, ungefär fem timmar före genomgången

## Steg

1. Skapa om `public.docs_pg_staging` som en kopia av `public.docs_pg`.
2. Hämta hela filträdet: `GET /repos/kalkyldata/docs-kalkyldata/git/trees/main?recursive=1`.
3. Behåll varje sökväg som slutar på `.md`. Listan `EXCLUDE` är tom.
4. För varje fil: hämta commitdatum, hämta filen, läs frontmatter och dela brödtexten i bitar på 1200 tecken med 150 teckens överlapp.
5. Skapa embeddings med OpenAI `text-embedding-3-small`.
6. Skriv raderna till `docs_pg_staging`.
7. När loopen är klar: töm `docs_pg` och kopiera in staging i samma transaktion.

En rad innehåller bland annat `content`, `embedding`, `file_path`, `title`, `category`, `permalink`, `github_url`, `site_url` och `frontmatter`.

`site_url` byggs som `https://kalkyldata.github.io/docs-kalkyldata` plus `permalink`. Filer utan `permalink` får `site_url` tom.

## Vad det betyder för det här repot

Varje `.md` som pushas till `main` kan hamna i assistentens kunskapsbas vid nästa nattkörning. Det gäller även `README.md`, `AGENTS.md`, `CONTRIBUTING.md` och `.cursor/knowledge/*.md`.

`.mdc`-regler indexeras inte. De slutar inte på `.md`.

Lägg inte interna arbetsnoter i `docs/`. De är användardokumentation och indexeras med en publik `site_url`.
