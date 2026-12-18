---
title: "Rapportkonfiguration"
layout: default
parent: "Referens"
nav_order: 5
permalink: /referens/rapportkonfiguration/
description: "Uppslag över rapportmallar och de inställningar som guiderna beskriver för visning, pris och utskrift."
category: "reference"
tags: ["referens", "rapport", "offert", "materiallista", "utskrift"]
audience: "user"
---

# Rapportkonfiguration

Den här sidan är ett uppslag. Hur du skapar och ställer in en rapport står i användarguiden.

* [Rapporter]({{ "/anvandarguide/rapporter/" | relative_url }}) — mallarna och vad en sparad rapport är.
* [Skapa en offert]({{ "/anvandarguide/rapporter/skapa-offert/" | relative_url }}) — mall, prisprofil, inställningar och sparande.
* [Prisstrategier och profiler]({{ "/anvandarguide/rapporter/prisstrategier-och-profiler/" | relative_url }}) — timpris, påslag, moms, ROT och prisstrategi.
* [Utskrift och PDF]({{ "/anvandarguide/rapporter/utskrift-och-pdf/" | relative_url }}) — visning, gruppering, pappersformat och utskrift.
* [Validering och felsökning]({{ "/anvandarguide/rapporter/validering/" | relative_url }}) — fel och varningar innan rapporten används.

## Rapportmallar

| Mall | Används till |
| --- | --- |
| **Kundoffert** | Offert till kund. Kalkylen grupperas per del med totalpris och villkor. |
| **Kundoffert (material/arbete uppdelat)** | Offert där material och arbete visas i separata kolumner per rad. |
| **Materiallista** | Inköp och materialplanering. Material grupperas per grossist med E-nummer och à-pris. |

## Inställningar

I rapporten öppnar du **Inställningar**. Där finns flikarna **Pris & ROT**, **Visning** samt **Kund & villkor**.

| Inställning | Vad den gör |
| --- | --- |
| **Prisprofil** | Styr timpris, påslag, moms, ROT och vilket materialpris som används. |
| **Prisstrategi** | Avgör om rapporten använder nettopris eller listpris, och i vilken ordning grossister väljs. |
| **Gruppering** | Anger primär och eventuell sekundär gruppering, till exempel **Del** eller **Kalkylartikel**. |
| **Visa uppgifter** | Visar eller döljer uppgifterna under varje kalkylartikel. |
| **Visa interna anteckningar** | Visar anteckningar som är avsedda för internt bruk. |
| **Dölj nollrader** | Döljer rader som saknar pris eller arbetstid. |
| **Visa prisnotis** | Visar vilken prisstrategi som har använts. |
| **Kolumner** | Visar eller döljer de kolumner som mallen erbjuder, till exempel **Antal**. |
| **Sidbrytning per del** | Börjar varje del på en ny sida. Gäller **Kundoffert** och **Kundoffert (material/arbete uppdelat)**. |
| **Pappersformat** | `A4` eller `A3`. |
| **Orientering** | Stående eller liggande. |

**Skriv ut** öppnar utskriftsdialogen. Där kan du också välja **Spara som PDF**.
