# Konventioner

## Kataloger

| Sökväg | Roll |
| --- | --- |
| `docs/` | Publicerade Markdown-sidor |
| `_data/changelog/` | Poster till `/nyheter/changelog/` |
| `_data/news/` | Poster till `/nyheter/vad-ar-nytt/` |
| `_data/pricelists/` | Poster till `/administration/prislistor/` |
| `assets/images/` | Skärmdumpar |
| `_sass/`, `_includes/`, `assets/css/` | Tema |
| `.github/scripts/check-doc-links.py` | CI-koll av länkar och permalänkar |

Filnamn under `docs/` är engelska kebab-case (`material-prices.md`). Permalänkar är svenska utan å/ä/ö (`/anvandarguide/kalkyl/materialpriser/`).

## Frontmatter

Standard för en ny sida:

```yaml
---
layout: default
title: "Materialpriser"
parent: "Kalkyl"
grand_parent: "Användarguide"
nav_order: 6
permalink: /anvandarguide/kalkyl/materialpriser/
description: "En mening som beskriver sidan."
category: "guide"
tags: ["materialpriser", "rabattbrev"]
audience: "user"
---
```

- Toppsektioner har ingen `parent`. De har `has_children: true`.
- `parent` = förälderns `title`, inte mappnamnet. Exempel: `"Chat och AI-agenten"`, `"Hjälp och felsökning"`, `"För avancerade användare"`, `"Villkor och integritet"`.
- `grand_parent` krävs av Just the Docs för tredje nivån. Sidor under Kalkyl, Chat, Rapporter och Kalkylartiklar har `grand_parent: "Användarguide"`.
- `nav_order` ska vara unikt bland syskon. Decimaler används, till exempel `2.5`.
- Citera strängar i YAML. Äldre sidor (nyheter, vissa referenser) saknar citattecken; nya sidor ska citera.

`category`: `guide` | `reference` | `help` | `news` | `legal` | `partner`  
`audience`: `user` | `advanced` | `admin`

## Länkar

Rätt:

```markdown
[Materialpriser]({{ "/anvandarguide/kalkyl/materialpriser/" | relative_url }})
```

Fel (CI failar):

```markdown
[Materialpriser](/anvandarguide/kalkyl/materialpriser/)
```

Externa länkar skrivs som vanliga Markdown-URL:er.

Länkskriptet matchar bara `relative_url` på formen `]({{ "/path/" | relative_url }})`. Andra Liquid-varianter kan missas av kollen men ska ändå använda `relative_url`.

## Bilder

Befintliga klasser: `kalkyl-overview`, `kalkyl-rabattbrev`, `kalkyl-snabbsok`. Ny bildklass kräver CSS i `_sass/custom/custom.scss`.

```html
<figure class="kalkyl-overview">
  <a href="{{ '/assets/images/kalkyl-overview.png' | relative_url }}" target="_blank" rel="noopener">
    <img src="{{ '/assets/images/kalkyl-overview.png' | relative_url }}" alt="Beskrivande alt-text">
  </a>
</figure>
```

## Callouts

```markdown
{: .note }
> Text.

{: .warning }
> Text.
```

Just the Docs-markören ska stå **före** citatet.

## AI-metadata i dokumentationen

Dokumentationen används som kunskapsunderlag för AI-agenten.

- `<!-- AI_KEYWORDS: synonym, synonym -->` finns i `docs/get-started/core-concepts.md`.
- `<!-- AI_METADATA ... -->` finns i `docs/help/faq.md` för minst en fråga. Behåll blocket om du redigerar den frågan. Lägg till nya block bara när uppdraget gäller AI-sökbarhet.

## Skrivsätt

- Svenska, du-tilltal, korta meningar.
- UI-etiketter i **fetstil**: **Lägg till**, **Mina kalkylartiklar**.
- Kod, fält och sökexempel i `kod`.
- Guider börjar ofta med numrerade steg.
- Avsluta gärna med **Bra att veta** eller **Relaterade guider**.

## Ny sida — checklista

1. Välj sektion och unik `permalink`.
2. Skapa filen med komplett frontmatter.
3. Lägg till länk på föräldrasidans lista **Sidor i den här delen** (eller motsvarande).
4. Länka från närliggande sidor där det hjälper.
5. Uppdatera `.cursor/knowledge/site-map.md`.
6. Bygg och kör länkskriptet.

## Datafiler

Ny changelog, nyhet eller prislista = ny JSON-fil i `_data/`. Redigera inte Liquid-looparna i `changelog.md`, `whats-new.md` eller `price-lists.md` för en vanlig post.

## Verifiering

```bash
bundle exec jekyll build
python .github/scripts/check-doc-links.py
```

Skriptet kräver `_site/`. Det stoppar duplicerade permalänkar, rotabsoluta länkar och `relative_url`-mål som saknas i bygget.

## Publicering

Användaren pushar från **GitHub Desktop**. Agenten committar bara på begäran och pushar inte.

En push till `main` startar `.github/workflows/pages.yml`. Sajten byggs om och publiceras till GitHub Pages. Det tar några minuter. Den gamla versionen ligger kvar tills bygget är klart.
