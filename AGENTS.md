# AGENTS.md — docs-kalkyldata

Det här är Kalkyldatas **hjälp, nyheter, guider och manual**. Appens källkod finns inte här. Utseendet ska följa kalkyldata.se. Tokens och storlekar finns i [`.cursor/knowledge/design.md`](.cursor/knowledge/design.md).

Publicerad sajt: [kalkyldata.github.io/docs-kalkyldata](https://kalkyldata.github.io/docs-kalkyldata/)  
App: [kalkyldata.se](https://kalkyldata.se/)

## Läs först

1. [`.cursor/knowledge/README.md`](.cursor/knowledge/README.md) — karta över kunskapsfilerna
2. [`.cursor/knowledge/product.md`](.cursor/knowledge/product.md) — produktfakta och terminologi
3. [`.cursor/knowledge/site-map.md`](.cursor/knowledge/site-map.md) — alla sidor, föräldrar och permalänkar
4. [`.cursor/knowledge/conventions.md`](.cursor/knowledge/conventions.md) — frontmatter, länkar, stil
5. [`.cursor/knowledge/known-gaps.md`](.cursor/knowledge/known-gaps.md) — kända inkonsekvenser
6. [`.cursor/knowledge/docs-rag.md`](.cursor/knowledge/docs-rag.md) — nattligt n8n-flöde som indexerar Markdown till Postgres

## Arbetssätt

- Skriv **användardokumentation på svenska**. Tekniska fältnamn (`itm_*`, `tsk_*`, `SV-ENR`) behålls i avancerade sidor.
- Följ ordlistan i `docs/reference/terminology.md`. Använd **kalkylartikel**, **uppgift**, **del**, **AI-agenten**.
- Hitta inte på produktbeteende. Om något saknas i `docs/`, fråga eller markera osäkerhet.
- Interna länkar: `[Text]({{ "/sokvag/" | relative_url }})`. Rotabsoluta länkar som `](/sokvag/)` failar CI.
- Nya eller flyttade sidor: uppdatera föräldrasidans lista och `site-map.md`.
- Ändra inte juridiska texter, partnererbjudanden eller publicerade nyheter utan uttryckligt uppdrag.
- Committa bara när användaren ber om det. Pusha inte. Användaren publicerar själv från **GitHub Desktop**.

## Publicering

Push till `main` från GitHub Desktop startar ombyggnaden. GitHub Actions bygger Jekyll-sajten och publicerar den till GitHub Pages. Det tar några minuter. Den publicerade sajten är oförändrad tills bygget är klart. Ladda om [docs-sajten](https://kalkyldata.github.io/docs-kalkyldata/) efter det, inte direkt efter push.

## Verifiera

```bash
bundle install
bundle exec jekyll build
python .github/scripts/check-doc-links.py
```

På Windows kan `python3` saknas; använd `python`. Länkskriptet kräver att `_site/` finns.

Lokal förhandsvisning: `bundle exec jekyll serve` → `http://localhost:4000/docs-kalkyldata/`

## Skills

| Skill | När |
| --- | --- |
| `add-docs-page` | Ny eller omstrukturerad dokumentationssida |
| `update-release-notes` | Changelog, nyheter eller prislistelogg |
| `verify-docs` | Efter innehållsändringar, före PR |

## Vad som inte hör hemma här

- Appkod, API-implementation, kalkylartikel-JSON för biblioteket (`kalkyldata/items`)
- Agentfiler i `docs/` — de publiceras och kan indexeras av RAG-flödet. Håll interna noter i `AGENTS.md` och `.cursor/`
- Flödet **Docs RAG - Retrieval (Markdown) - Optimerad** indexerar användardokumentationen i `docs/` samt nyheter och prislistor. Changelog indexeras inte. Se `docs-rag.md`
