# Produktfakta — Kalkyldata

Sammanfattning för agenter. Vid konflikt gäller den publicerade sidan under `docs/`.

## Vad tjänsten är

Kalkyldata ([kalkyldata.se](https://kalkyldata.se/)) är ett webbaserat kalkyl- och offertverktyg för elinstallationer. Användaren beskriver arbetet i chatten. **AI-agenten** föreslår kalkylartiklar med material och arbetstid. Användaren granskar, justerar och skapar rapport eller offert.

Dokumentationen ska också kunna användas som kunskapsunderlag av AI-agenten i appen.

## Kalkylens nivåer

```text
Kalkyl
└── Del
    └── Kalkylartikel
        └── Uppgift
```

- **Kalkyl** — hela jobbet. Varje kalkyl har en egen chatt.
- **Del** — gruppering, till exempel `Källare` eller `Plan 2`.
- **Kalkylartikel** — återanvändbar mall med en eller flera uppgifter. I kalkylen används en kopia; originalet ändras inte.
- **Uppgift** — minsta arbetsmoment. Kan ha arbetstid, material eller båda.

JSON-prefix: `prj_*` kalkyl, `prt_*` del, `itm_*` kalkylartikel, `tsk_*` uppgift.

## Arbetsyta

- **Sidopanel** till vänster: kalkyler, profilmeny (**Mina kalkylartiklar**, **Rundturer**, **Rabattbrev**, **Min profil**).
- **Chatt** i mitten: snabbsök (minst tre tecken) eller fråga till AI-agenten.
- **Kalkylpanel** till höger: tabell med delar, kalkylartiklar och uppgifter.

AI-agenten föreslår. Användaren bekräftar innan något läggs till. Agenten ändrar inte befintliga priser, tider eller antal, tar inte bort rader, publicerar inte kalkylartiklar och skickar inget till kund. Se `docs/reference/ai-actions.md`.

## Kalkylartiklar

| Typ | Vem ser den | Redigerbar |
| --- | --- | --- |
| Standardartikel | Alla | Nej, men kan forkas |
| Egen privat | Bara ägaren | Ja |
| Egen publik | Inloggade användare | Ja |

Publicerade artiklar syns i snabbsök. Favoriter (stjärna) prioriteras av AI-agenten. Artikelbiblioteket på GitHub: [kalkyldata/items](https://github.com/kalkyldata/items).

## Material och tid

- **SV-ENR**: material med E-nummer. Pris slås upp i grossistlistor.
- **Övrigt material**: användaren sätter pris själv.
- **SV-ATL**: arbetstid från Elektrikernas ackordstidslista via arbetskod.
- **Övrig tid**: användaren sätter tiden själv.
- Grossister i kalkylen: Ahlsell, Solar, Rexel, Sonepar.
- Nettopris = listpris × (1 − rabatt / 100). Saknas rabattbrev används listpris i jämförelsen.
- Kalkylen väljer lägsta nettopris. Rapportens **prisstrategi** kan styra listpris/nettopris och grossistordning.
- Efter nya rabattbrev eller prislistor: kör **prisuppdatering**.

## Rapporter

Mallar: **Kundoffert**, **Kundoffert (material/arbete uppdelat)**, **Materiallista**.  
**Prisprofil** styr timpris, påslag, moms och ROT. Sparad rapport är en ögonblicksbild.

## Terminologi att använda

Följ `docs/reference/terminology.md`.

| Undvik | Använd |
| --- | --- |
| artikel, item | **kalkylartikel** |
| task | **uppgift** |
| part | **del** |
| berika, enrichment | **AI går igenom** / **AI fyller i** |

Användaren kan säga "projekt" om en kalkyl. I produkten heter det **kalkyl**.

## Relaterade repon och format

- Docs: det här repot.
- Artikel-JSON: `kalkyldata/items`.
- Artikelfil: `itm_*` + `itm_tasks` med `tsk_*`.
- Utbyte: `kdx/1` med `_kdx.format = kdx`, `version = 1`, `kind` = `task` \| `item` \| `part` \| `project`.
- Ersättningsregler: `replacement_rules` med `search`/`replace` och `material_type: SV-ENR`.
