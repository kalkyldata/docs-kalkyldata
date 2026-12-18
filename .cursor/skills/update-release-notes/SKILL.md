---
name: update-release-notes
description: Adds Kalkyldata changelog, news, or price-list log entries as JSON under _data. Use when the user asks to document a release, product update, news item, or price-list refresh.
---

# Uppdatera nyheter och loggar

## Välj flöde

| Användaren vill | Mapp | Sida som visar posten |
| --- | --- | --- |
| Produktändring / changelog | `_data/changelog/` | `/nyheter/changelog/` |
| Nyhet | `_data/news/` | `/nyheter/vad-ar-nytt/` |
| Prislistorna är inlästa | `_data/pricelists/` | `/administration/prislistor/` |

Redigera inte Liquid-looparna i Markdown-sidorna för en vanlig ny post.

## Filnamn

- Changelog och nyheter: `YYYY-MM-DD-HH-MM.json`
- Prislistor: `prislista-YYYY-MM-DD-HH-MM.json`

Använd ett klockslag som inte redan finns i mappen. Titta på senaste filerna först.

## Innehåll

```json
{
  "date": "2026-12-18",
  "title": "Kort rubrik",
  "description": "Text som användaren ser."
}
```

- `date` ska matcha datumet i filnamnet.
- Changelog: användaren ser ofta Markdown i `description` (`###` och punktlistor). Följ senaste changelog-filen.
- Nyheter och prislistor: oftast en eller två meningar.
- Skriv på svenska, med användaren i fokus.
- Skriv inte över äldre JSON-filer.

## Efteråt

Bygg sajten och kontrollera att posten syns. Committa bara om användaren ber om det.
