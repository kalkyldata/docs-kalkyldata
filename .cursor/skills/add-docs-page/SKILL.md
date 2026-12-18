---
name: add-docs-page
description: Adds or restructures a Kalkyldata documentation page in the Jekyll docs repo. Use when creating a new docs page, moving a page, changing navigation, permalinks, or parent/child structure under docs/.
---

# Lägg till dokumentationssida

## Steg

1. Läs `.cursor/knowledge/site-map.md` och välj sektion.
2. Läs en närliggande sida i samma mapp och kopiera dess frontmatter-mönster.
3. Skapa `docs/<sektion>/<engelskt-filnamn>.md`.
4. Sätt unik `permalink` på svenska utan å/ä/ö, med avslutande `/`.
5. Sätt `parent` till förälderns `title`. Under Användarguide: sätt också `grand_parent: "Användarguide"`.
6. Välj `nav_order` som inte krockar med syskon.
7. Skriv sidan på svenska med rätt terminologi.
8. Lägg till länk på föräldrasidan.
9. Uppdatera `.cursor/knowledge/site-map.md`.
10. Kör skillen `verify-docs`.

## Frontmatter-mall

```yaml
---
layout: default
title: "Sidtitel"
parent: "Förälder"
nav_order: 1
permalink: /sektion/sidtitel/
description: "En mening."
category: "guide"
tags: ["ämne"]
audience: "user"
---
```

Tredje nivån:

```yaml
parent: "Kalkyl"
grand_parent: "Användarguide"
```

Avsnittssida: `has_children: true` och ingen `parent` om det är en toppsektion.

## Länkar

```markdown
[Materialpriser]({{ "/anvandarguide/kalkyl/materialpriser/" | relative_url }})
```

## Inte göra

- Lägg inte sidan utanför `docs/`.
- Återanvänd inte en befintlig permalink.
- Hitta inte på UI-namn eller produktbeteende.
