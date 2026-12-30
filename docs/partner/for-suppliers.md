---
layout: default
title: "För leverantörer och partners"
parent: "Partner och B2B"
nav_order: 1
permalink: /partner/for-leverantorer/
description: "Gör det enklare för kunderna att räkna på installationer med era produkter. En länk på produktsidan räcker. Länken fungerar utan partner-id."
category: "partner"
tags: ["leverantör", "partner", "E-nummer", "kalkylartikel", "leverantörslänk"]
audience: "user"
---

# För leverantörer och partners

Gör det enklare för era kunder att räkna på installationer med era produkter. Med en länk eller knapp på produktsidan kan kunden gå direkt till Kalkyldata, välja en passande kalkylartikel som innehåller er produkt och lägga till den i sin kalkyl.

Det räcker med en vanlig länk. Ni behöver inget API och inga prisfiler.

## Så fungerar det för kunden

1. Kunden klickar på länken eller knappen på er produktsida.
2. Kalkyldata visar kalkylartiklar som innehåller produkten.
3. Kunden väljer en passande kalkylartikel.
4. Kunden loggar in om det behövs och väljer kalkyl och del.
5. Kunden klickar på **Lägg till**.

En kalkylartikel kan innehålla produkten, kompletterande material och arbetstid.

Kunden kan se produkten utan att logga in. För att lägga till en kalkylartikel eller använda AI-agenten behöver kunden logga in. Vald kalkylartikel och antal finns kvar efter inloggningen.

### Om det saknas en färdig kalkylartikel

Om produkten saknar en passande kalkylartikel kan kunden välja **Skapa med AI**.

Kalkyldata öppnar då chatten med en förberedd fråga om produkten. Kunden kan ändra frågan innan den skickas. AI-agenten kan vid behov fråga hur produkten ska installeras. Kunden granskar förslaget innan något läggs till i kalkylen.

## Materialpriser och rabattbrev

Kalkyldata använder kundens egna rabattbrev för att beräkna materialpriser. Priserna skickas inte via länken. Kundens befintliga prisavtal påverkas inte.

- Om kunden har rabattbrev används dessa vid prisberäkningen.
- Om kunden saknar rabattbrev används tillgängliga listpriser.
- Om prisuppgifter saknas visas detta i Kalkyldata.

Läs mer om [materialpriser]({{ "/anvandarguide/kalkyl/materialpriser/" | relative_url }}).

## Lägg till länken på er webbplats

Grundlänken fungerar utan partner-id. Partner-id behövs bara om ni vill följa upp användningen efter överenskommelse med Kalkyldata.

Ni kan använda en vanlig textlänk eller en knapp. Texten väljer ni själva. Ett tydligt förslag är **Lägg till i Kalkyldata**.

Länken ska innehålla produktens E-nummer.

### Exempel med en produkt

```text
https://kalkyldata.se/lagg-till?v=1&art=1817161
```

### HTML för en textlänk

```html
<a href="https://kalkyldata.se/lagg-till?v=1&art=1817161">
  Lägg till i Kalkyldata
</a>
```

### HTML för en knapp

```html
<a href="https://kalkyldata.se/lagg-till?v=1&art=1817161" class="button">
  Lägg till i Kalkyldata
</a>
```

Byt texten mot den formulering som passar er webbplats, till exempel `Räkna på installationen`. Klassen `button` är bara ett exempel. Använd den stil som redan finns på er webbplats.

Fler förslag på länkar, knappar och antal finns på [CodePen](https://codepen.io/editor/trep-kalkyl/pen/01a2c6c4-2305-7a54-9e6a-7cf6c07534ab). Där kan ni prova exemplen och kopiera HTML.

### Parametrar

| Parameter | Beskrivning |
| --- | --- |
| `v=1` | Obligatorisk. Anger version av länkformatet. |
| `art` | Obligatorisk. Produktens E-nummer, till exempel `1817161`. Använd produktens E-nummer, inte ett id för en kalkylartikel. |
| `:antal` | Valfritt. Antal produkter, från `1` till `999`. Om antalet utelämnas används `1`. |
| `partner` | Valfritt. Används om ni har fått ett partner-id från Kalkyldata. |

### Antal i länken

På en vanlig produktsida behövs oftast inget antal. Då räcker E-numret, och Kalkyldata utgår från `1` produkt.

Skicka med antal bara om kunden redan har valt ett antal på er webbplats, till exempel i en varukorg för samma produkt. Ange antalet efter E-numret, separerat med kolon:

```text
https://kalkyldata.se/lagg-till?v=1&art=1817161:4
```

```html
<a href="https://kalkyldata.se/lagg-till?v=1&art=1817161:4">
  Lägg till i Kalkyldata
</a>
```

Antalet i länken avser produkter, inte kalkylartiklar. Om en kalkylartikel innehåller flera exemplar av produkten räknar Kalkyldata om antalet kalkylartiklar uppåt och visar resultatet för kunden.

### Vilken information ska skickas?

Länken behöver bara innehålla:

- E-nummer
- antal, om kunden redan har valt ett antal
- partner-id, om ni har fått ett sådant

Skicka inte produktnamn, priser, bilder eller personuppgifter via länken.

Den första versionen stöder en produkt per länk.

## Partner-id och uppföljning

Ni kan använda länken utan partner-id.

Med ett partner-id kan Kalkyldata följa upp hur länken används, till exempel:

- hur ofta länken öppnas
- hur ofta kunden lägger till en kalkylartikel i en kalkyl

Partner-id tilldelas efter överenskommelse med Kalkyldata.

Uppföljningen är ungefärlig. Om kunden blockerar analysmätning kan registrerad aktivitet vara lägre än den faktiska användningen.

Det finns ingen partnerportal. Informationen används inte som underlag för fakturering eller ersättning.

## Bra att veta

- Samma E-nummer kan förekomma i flera kalkylartiklar. Kunden väljer vilken som passar.
- Om produkten har en ersättare i katalogen visas en väg till ersättaren. Produkten byts inte automatiskt.
- Kunden väljer själv vilken kalkylartikel som ska läggas till.
- Länken skapar ingen beställning och genomför inget köp på er webbplats.

## Kom igång

Börja gärna med ett mindre urval produkter.

1. Välj några produkter med E-nummer.
2. Bestäm var länken eller knappen ska placeras på produktsidorna.
3. Testa länkarna innan de publiceras.

Välj gärna både produkter som redan har kalkylartiklar och produkter där kunden behöver hjälp av AI-agenten.

Om ni vill ha ett partner-id mejlar ni [info@kalkyldata.se](mailto:info@kalkyldata.se?subject=Partnersamarbete) och anger företagsnamn, webbplats och länkar till några exempelprodukter.

## Relaterade sidor

- [Partner och B2B]({{ "/partner/" | relative_url }}) — översikt över samarbeten med Kalkyldata.
- [Datatjänster, API och MCP]({{ "/partner/datatjanster/" | relative_url }}) — för bolag som vill ansluta API, MCP eller datatjänster.
- [Grundbegrepp]({{ "/kom-igang/grundbegrepp/" | relative_url }}) — hur kalkyl, del, kalkylartikel och uppgift hänger ihop.
- [Materialpriser]({{ "/anvandarguide/kalkyl/materialpriser/" | relative_url }}) — hur prislistor och rabattbrev används i kalkylen.
- [Kontakta support]({{ "/hjalp/kontakt/" | relative_url }}) — kontaktvägar till Kalkyldata.
