# Bidra till Kalkyldata-dokumentationen

Det här repot är Jekyll-sajten för Kalkyldatas användardokumentation. Appens källkod ligger inte här.

## Innan du ändrar

1. Läs [AGENTS.md](AGENTS.md) och [`.cursor/knowledge/conventions.md`](.cursor/knowledge/conventions.md).
2. Använd begreppen i [`docs/reference/terminology.md`](docs/reference/terminology.md).
3. Skriv på svenska, med användaren i fokus.

## Lokal kontroll

```bash
bundle install
bundle exec jekyll build
python .github/scripts/check-doc-links.py
```

Förhandsvisning: `bundle exec jekyll serve` och öppna `http://localhost:4000/docs-kalkyldata/`.

## Publicering

Push till `main` görs från GitHub Desktop. GitHub Actions bygger om sajten och publicerar den. Räkna med några minuter innan den nya versionen syns.

## Pull request

Beskriv vad som ändrats och varför. För stavfel och uppenbara rättelser behövs ingen issue först.

Nya sidor behöver YAML-frontmatter, unik `permalink` och en länk från föräldrasidan. Interna länkar ska använda `relative_url`.
