---
name: verify-docs
description: Builds the Kalkyldata Jekyll docs site and checks internal links and duplicate permalinks. Use after editing docs, data files, config, or navigation, and before considering a documentation change complete.
---

# Verifiera dokumentationen

Kör från repots rot.

## Kommandon

```bash
bundle install
bundle exec jekyll build
python .github/scripts/check-doc-links.py
```

Om `python` saknas, prova `python3`. Länkskriptet kräver `_site/`.

Lokal visning vid behov:

```bash
bundle exec jekyll serve
```

Öppna `http://localhost:4000/docs-kalkyldata/`.

## Om kollen failar

| Fel | Åtgärd |
| --- | --- |
| `root-absolute link` | Byt `](/path/)` till `relative_url` |
| `missing link target` | Rätta permalink eller skapa saknad sida |
| `Duplicate permalink` | Ge en av sidorna en ny unik permalink |
| `_site directory is missing` | Kör `bundle exec jekyll build` först |
| Jekyll-fel | Läs byggloggen; ofta YAML-frontmatter |

## Klart när

- Jekyll-bygget lyckas
- Länkskriptet skriver `Documentation link targets and permalinks are valid.`
- Nya sidor syns i navigationen med rätt förälder
