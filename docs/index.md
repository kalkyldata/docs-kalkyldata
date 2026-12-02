---

title: "Kalkyldata"
layout: default
nav_order: 0.5
permalink: /
description: "Kalkylprogram och offertverktyg för elektriker och elentreprenörer. Skapa kalkyler för elinstallationer med AI-stöd, materialpriser och arbetstid."
category: "guide"
tags: ["kalkyldata", "kalkylprogram", "elinstallation", "elektriker", "elentreprenad", "offert", "kalkyl", "ai-agenten"]
audience: "user"
---

<section class="kd-hero">
  <h1>Hjälp och guider för Kalkyldata</h1>
  <p class="kd-lead">Hitta svar om kalkyler, materialpriser, offerter och AI-agenten. Sök, bläddra i menyn eller välj ett ämne nedan.</p>
  <button type="button" class="kd-searchbtn" id="kd-search">
    <span aria-hidden="true">🔍</span> Sök i dokumentationen
  </button>
  <p class="kd-note">Du kan också fråga AI-agenten direkt i appen.</p>
</section>

<script>
document.getElementById('kd-search').addEventListener('click', function () {
  var i = document.getElementById('search-input');
  if (i) { window.scrollTo(0, 0); i.focus(); }
});
</script>

## Vanliga ämnen

<div class="kd-cards">
  <a class="kd-card" href="{{ '/kom-igang/forsta-kalkylen/' | relative_url }}"><strong>Din första kalkyl</strong><span>Från en mening i chatten till färdig offert.</span></a>
  <a class="kd-card" href="{{ '/anvandarguide/kalkyl/materialpriser/' | relative_url }}"><strong>Materialpriser</strong><span>Så sätts priserna och hur rabattbrev påverkar dem.</span></a>
  <a class="kd-card" href="{{ '/anvandarguide/rapporter/skapa-offert/' | relative_url }}"><strong>Skapa en offert</strong><span>Välj mall och prisprofil, spara eller skriv ut som PDF.</span></a>
  <a class="kd-card" href="{{ '/anvandarguide/chat/snabbsok/' | relative_url }}"><strong>Snabbsök i chatten</strong><span>Hitta och lägg till kalkylartiklar direkt.</span></a>
  <a class="kd-card" href="{{ '/anvandarguide/kalkylartiklar/skapa/' | relative_url }}"><strong>Egna kalkylartiklar</strong><span>Skapa, forka och publicera egna mallar.</span></a>
  <a class="kd-card" href="{{ '/anvandarguide/kalkyl/import-export/' | relative_url }}"><strong>Import och export</strong><span>Flytta kalkyldata som JSON.</span></a>
  <a class="kd-card" href="{{ '/hjalp/vanliga-fragor/' | relative_url }}"><strong>Vanliga frågor</strong><span>Korta svar på det folk oftast undrar.</span></a>
  <a class="kd-card" href="{{ '/hjalp/felmeddelanden/' | relative_url }}"><strong>Felmeddelanden</strong><span>Vad varningar och fel betyder och vad du gör åt dem.</span></a>
</div>

<div class="kd-band">
  <h2>Hittar du inte svaret?</h2>
  <p>AI-agenten i Kalkyldata läser samma dokumentation och kan öppna rätt vy åt dig. Du kan också kontakta supporten.</p>
  <a class="btn btn-primary" href="https://kalkyldata.se">Öppna Kalkyldata</a>
  <a class="btn" href="{{ '/hjalp/kontakt/' | relative_url }}">Kontakta support</a>
</div>

## Börja här

| Om du …                                                   | Läs                        |
| --------------------------------------------------------- | -------------------------- |
| är ny på Kalkyldata och vill förstå hur tjänsten fungerar | **Vad är Kalkyldata?**     |
| vill komma igång och göra din första kalkyl eller offert  | **Snabbstart**             |
| letar efter svar på en specifik fråga                     | **Så här hittar du hjälp** |

## Om Kalkyldata

Kalkyldata, [https://kalkyldata.se](https://kalkyldata.se/), är ett **kalkylprogram för elinstallationer** och ett **offertverktyg för elektriker och elentreprenörer**. Du beskriver arbetet i chatten och AI-agenten föreslår kalkylartiklar med material och arbetstid. Därefter granskar och justerar du kalkylen innan du skapar en offert eller materiallista.

Kalkyldata samlar **kalkylering, materialpriser, arbetstid och offertunderlag** i samma arbetsyta. Det passar både mindre elinstallationer och större elentreprenader.
<figure class="kalkyl-overview">
  <a
    href="{{ '/assets/images/kalkyl-overview.png' | relative_url }}"
    target="_blank"
    rel="noopener"
  >
    <img
      src="{{ '/assets/images/kalkyl-overview.png' | relative_url }}"
      alt="Kalkyldata – översikt av kalkylvyn"
    >
  </a>
</figure>

Materialpriser för standardartiklar hämtas från prislistor och kan beräknas utifrån dina **rabattbrev**. Kalkyldata jämför nettopriser mellan leverantörer och använder det billigaste tillgängliga nettopriset.

Normtider för standardartiklar baseras på **Elektrikernas Ackordstidslista** (ATL). Kalkyldata använder listans tidsvärden för att beräkna normerad arbetstid för olika installationsmoment.

Du kan också skapa egna **kalkylartiklar** för återkommande arbeten och använda dem som mallar i framtida kalkyler.

AI-agenten hjälper dig att bygga kalkylen, men **du bestämmer alltid vad som läggs till**.
