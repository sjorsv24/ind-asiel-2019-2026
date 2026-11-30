# Asielaanvragen en -beslissingen in Nederland (2019–2026)

Analyse van open data van de IND: hoe ontwikkelen de asielaanvragen zich, en wie krijgt een inwilliging?
Van ruwe CSV-bestanden tot een Power BI-dashboard, gebouwd in Databricks met Python en SQL.

![Dashboard: overzicht](images/Dashboard_overzicht.png)

![Dashboard: beslissingen](images/Dashboard_beslissingen.png)

## Belangrijkste bevindingen

**Het aantal aanvragen piekte in 2023 en daalt sindsdien.** · *uit het dashboard*
Van 2020 tot en met 2023 nam het aantal asielaanvragen elk jaar toe. Daarna daalde het geleidelijk;
in oktober 2026 lag het maandaantal ongeveer op het niveau van januari 2019.
Syrisch is sinds 2019 de grootste nationaliteit. In 2026 is 'Onbekend' de grootste groep:
bij veel aanvragen is de nationaliteit (nog) niet geregistreerd.

**Het inwilligingspercentage is sinds 2022 bijna gehalveerd.** · *uit het dashboard en SQL*
In 2022 werd 79,5% van de asielbeslissingen ingewilligd. Daarna daalde dat naar 62% in 2023 en 2024,
57% in 2025 en 43% in 2026 (tot en met 10 november). Daarmee is 2026 samen met 2019 (40%)
het enige jaar waarin minder dan de helft van de beslissingen een inwilliging was.

**De kans op een inwilliging hangt sterk af van de nationaliteit.** · *uit SQL*
Tussen 2019 en 10 november 2026 kreeg 86% van de Syrische aanvragers een inwilliging.
Syriërs vormen ook verreweg de grootste groep: ruim de helft van alle inwilligingen ging naar Syrische aanvragers.
Daartegenover staan grote groepen die vrijwel nooit een inwilliging krijgen: Algerijnse, Nigeriaanse
en Marokkaanse aanvragers kregen samen ruim 32.000 beslissingen, waarvan nog geen 1.100 een inwilliging (3,3%).
*Alleen nationaliteiten met minstens 1.000 beslissingen; percentages afgerond.*

**Nareis wordt vrijwel altijd ingewilligd, een eerste aanvraag in minder dan de helft van de gevallen.** · *uit SQL*
Tussen 2019 en 10 november 2026 werd 99,9% van de nareisaanvragen ingewilligd, tegen 46,5% van de
eerste asielaanvragen en 18,6% van de herhaalde aanvragen. Nareis is goed voor 37,5% van alle inwilligingen.
*Berekening: 67.290 inwilligingen bij nareis ÷ 179.670 inwilligingen in totaal (alle typen) = 37,5%.*

**In de tweede helft van het jaar worden veel meer asielaanvragen gedaan.** · *uit SQL*
Over 2019 tot en met 2025 lag het aantal aanvragen in de tweede helft van het jaar 44,6% hoger
dan in de eerste helft: ruim 36.000 aanvragen meer.
*2026 is niet meegenomen, omdat dat jaar nog niet compleet is.*

## Aanpak

1. **Ophalen (brons):** een Python-script haalt alle CSV-bestanden van 2019 tot en met 2026 automatisch op van
   data.overheid.nl ([aanvragen](https://data.overheid.nl/dataset/immigratie-ind-asiel-eerste-en-volgende-aanvragen),
   [beslissingen](https://data.overheid.nl/dataset/asiel-ind-asiel-beslissingen)) en zet ze ongewijzigd in Databricks.
   *Dit Python-script is door AI geschreven.*
2. **Opschonen (zilver):** met SQL het juiste detailniveau gekozen, overbodige kolommen weggelaten en de juiste datatypes gezet.
   Daarnaast twee aparte tabellen met alleen de officiële totalen (`zilver_asiel_aanvragen_1` en `zilver_asiel_beslissingen_1`,
   met `nummer = 1`), omdat de detailregels door afronding niet optellen tot die totalen. Deze tabellen voeden de totaalkaarten in het dashboard.
3. **Overzicht in Power BI:** het dashboard toont de hoofdlijnen, zoals de ontwikkeling per maand en de grootste nationaliteiten.
   Power BI is rechtstreeks verbonden met Databricks, met een datumtabel en measures in DAX.
4. **Verdieping in SQL:** de vragen die verder gaan dan het dashboard, zoals inwilligingspercentages per jaar,
   nationaliteit en type aanvraag, en het seizoenspatroon, heb ik met SQL in Databricks uitgewerkt.

## Kanttekeningen bij de data

- **Beslissingen en aanvragen zijn niet één op één te vergelijken.** Er zijn meer beslissingen (±321K) dan aanvragen (±225K),
  omdat de beslissingen ook nareis, zij-instroom, hervestiging, relocatie en uitgenodigde vluchtelingen bevatten.
  Ook kan een beslissing gaan over een aanvraag uit een eerder jaar.
- **Detailcijfers wijken iets af van de officiële totalen** (in 2024 bijvoorbeeld 2,6%), omdat de IND aantallen afrondt
  op tientallen en aantallen kleiner dan 5 niet toont. De kaarten in het dashboard tonen de officiële totalen, de grafieken de detailcijfers.
- **2026 is nog niet compleet:** de data loopt tot en met 10 november 2026.

## Tools

Python (requests, pandas) · Databricks · SQL · Power BI · DAX · Git

---
*Persoonlijk portfolioproject op basis van open data van de IND. Geen officiële publicatie van de IND.*
