---
titel: Samen bouwen op dezelfde data
project: CEDA
publiek: integratiespecialisten mbo/hbo, 15 minuten plus gesprek; Bert Kremer (Artez) spreekt na ons
kernboodschap: Wie breder toepasbare oplossingen wil, heeft datastandaarden nodig; wij bouwen open en samen, de Uitnodigingsregel laat zien hoe
vorm: html
fancy: B
duur: 15
spreker: Corneel den Hartogh
datum: 2026-12-02
vaste-slides: ja
bronnen: cedanl/uitnodigingsregel-overzicht (README, assets/datastroom.svg, assets/aanbod.svg), cedanl/Uitnodigingsregel_datapreparatie, community-pagina CEDA (edu.nl/7b4yg), aankondiging bijeenkomst, clidev-presentaties/260908_ceda.md, cedanl/staat-van-onderwijsinstelling (README, man/figures/demo.gif), cedanl/onderwijsdata-chat (README, demovideo)
---

## Slide 1 — Samen bouwen op dezelfde data
type: titel
Hoe we werken, en hoe we standaarden daarin een grotere plek willen geven.
Integratiespecialisten · 2 december 2026
Notes: OPENING. Ik neem jullie mee in één concreet voorbeeld: de Uitnodigingsregel, om uitval vroeg te signaleren. Daarna een niveau hoger: wat betekent zo'n voorbeeld voor datamodellen en integraties, als we oplossingen willen bouwen die breder toepasbaar zijn? Ik eindig met een vraag aan jullie. Daarna volgt de vaste slide Wie is CEDA (op verzoek direct na de titel); Wie zijn wij vervalt in dit deck.

## Slide 2 — Elke instelling probeert **dezelfde vragen** te beantwoorden met dezelfde data
type: split
label: DE UITDAGING
- Een beperkt aantal bronsystemen, **dezelfde type exports**
- Elke instelling bouwt in **eigen tooling**, parallel en achter gesloten deuren
- Of **dubbele vendor lock-in**: Nederlandse beheerpartij met Amerikaanse cloud
Kaart: Ons antwoord — bouw het één keer goed, deel het, onderhoud het samen.
Kaart: Een gedeelde, **autonome voorziening**.
Notes: Elke instelling probeert dezelfde vragen te beantwoorden met dezelfde data. Een beperkt aantal bronsystemen, dezelfde type exports. Elke instelling bouwt in eigen tooling, parallel en achter gesloten deuren. Wie het niet zelf bouwt, koopt het in: een Nederlandse beheerpartij die zelf weer op een Amerikaanse cloud draait. Ons antwoord: één keer goed bouwen, delen, samen onderhouden, als autonome voorziening. Bron: 260908_ceda.md en community-pagina CEDA.

## Slide 3 — Van één voorbeeld **naar een gezamenlijke standaard**
type: steps
label: PROGRAMMA
1. Eén voorbeeld: de Uitnodigingsregel
2. Van use case naar standaard: hoe we werken, HORA/MORA, datamodellen, simulatiedata
3. Gesprek: hoe sluit dit aan bij jullie?
Afbeelding: img/dair-foto.png, groepsfoto bij DAIR (lokaal, niet in git)
Notes: Programma in drie stappen. Foto: DAIR, aangeleverd door Corneel; staat in .gitignore. Patroon ref-a-agenda (vereenvoudigd als stappen).

## Slide 4 — De Uitnodigingsregel
type: sectie
deel: Voorbeeld
Deel 1 · Eén voorbeeld
Notes: Deel 1. Eén voorbeeld, van data tot gesprek.

## Slide 5 — Wat de Uitnodigingsregel **doet**
type: afbeelding
deel: Voorbeeld
label: UITNODIGINGSREGEL
Afbeelding: img/ur-datastroom.svg, "Van data tot gesprek" (uit de README van uitnodigingsregel-overzicht): eigen gegevens → signaleren → ranglijst → gesprek
Notes: Hiermee leg ik uit wat het is. Gegevens die de instelling al heeft (aanmelding, vooropleiding, verzuim, demografie; eerdere en huidig cohort) gaan de app in. De app leert van eerdere jaren en schat het risico in. Daaruit komt een ranglijst met een rapport over de kwaliteit. Een SLB'er of mentor nodigt eerst de bovenkant van de lijst uit voor een gesprek. Bron: README uitnodigingsregel-overzicht, assets/datastroom.svg.

## Slide 6 — Simpel model, maar **zonder koppelingen geen lijst**
type: split
deel: Voorbeeld
label: UITNODIGINGSREGEL
- Model **leert van eerdere jaren** wie uitviel
- Draait **bij de instelling**, gegevens blijven binnen
- Een **signaal, geen oordeel**: de begeleider gaat het gesprek aan
- Gerepliceerd bij **zes instellingen**
Tabel: aanmelding, vooropleiding, verzuim week 1-10, leeftijd en geslacht uit het SIS; eigen gegevens zoals reistijd extra.
Notes: De Uitnodigingsregel maakt een ranglijst op volgorde van uitvalrisico. SLB'ers en mentoren nodigen vanaf de bovenkant uit en gaan het gesprek aan. Methode uit het promotieonderzoek van Irene Eegdeman, gerepliceerd bij zes instellingen. Voor jullie relevant: de gegevens komen uit het studentinformatiesysteem. Het model is niet het moeilijke deel; de data eruit krijgen met dezelfde definities, elk jaar opnieuw, wel. Bron: README uitnodigingsregel-overzicht, docs/data-en-bronnen.md.

## Slide 7 — Eén plek met **alles over de Uitnodigingsregel**
type: split
deel: Voorbeeld
label: OVERZICHT
Afbeelding: img/ur-aanbod.svg (uit de README van uitnodigingsregel-overzicht)
- Projectrepo **uitnodigingsregel-overzicht**: methode, pilots, toolkit, juridisch, app en ondersteuning
- Met **verwijzingen** naar alle onderdelen
- Eén daarvan: de **preparatie**. SQL-scripts per studentinformatiesysteem, aangeleverd door instellingen
- Ander systeem? Instellingen voegen **eigen scripts** toe, via issue of pull request
Link: https://github.com/cedanl/uitnodigingsregel-overzicht (tekst en afbeelding klikbaar)
Notes: De projectrepo uitnodigingsregel-overzicht is de plek voor het overzicht: alles van de Uitnodigingsregel, met verwijzingen. Het plaatje uit de README laat zien wat er inmiddels ligt. Eén van die onderdelen is de preparatie: Uitnodigingsregel_datapreparatie, met SQL-scripts per studentinformatiesysteem (nu EduArte en algemene scripts zoals afstand). Instellingen met een ander systeem voegen hun eigen script toe via een pull request of melden het als issue; issues staan sinds 1 december aan op de preparatie-repo. De preparatie-repo staat sinds PR #9 (issue #8) als eigen onderdeel in het overzicht.

## Slide 8 — Zelfde werkwijze, **andere vragen**
type: cards
deel: Voorbeeld
label: MEER VOORBEELDEN
Kaart: Staat van de Onderwijsinstelling — 1cijferHO-levering wordt analysebestand en dashboard. Demo: video/staat-demo.gif. Link: https://github.com/cedanl/staat-van-onderwijsinstelling
Kaart: Onderwijsdata-chat — vragen aan open data van CBS, RIO en DUO, elk getal herleidbaar. Demo: video/onderwijsdata-chat.mp4 (muted, start bij slide). Link: https://github.com/cedanl/onderwijsdata-chat
Notes: Nog twee voorbeelden van dezelfde werkwijze, kort. Staat van de Onderwijsinstelling: de 1cijferHO-levering van DUO wordt een analysebestand over studiesucces plus dashboard en benchmarkrapport; ontwikkeld bij Avans (Veerle van Son en Damiëtte Bakx-van den Brink), doorontwikkeld door CEDA. Onderwijsdata-chat (openEDUdata+): vragen stellen over open CBS-, RIO- en DUO-data; de AI rekent nooit zelf, elk getal komt uit een tool en elke analyse exporteert als Python-code. Video staat op mute; klik voor geluid. Demobestanden lokaal in video/, niet in git. Bron: READMEs cedanl/staat-van-onderwijsinstelling en cedanl/onderwijsdata-chat.

## Slide 9 — Van use case naar standaard
type: sectie
deel: Standaard
Deel 2 · Breder toepasbaar, en toch concreet
Notes: Deel 2. Van use case naar standaard.

## Slide 10 — Een gezamenlijke GitHub **bestaat al**
type: cards
deel: Standaard
label: HOE WE WERKEN
github.com/cedanl: open, publiek, en iedereen kan meedoen.
Kaart: Code en kennis open — tools, scripts en documentatie, publiek.
Kaart: Issues voor iedereen — instellingen melden zelf wensen en fouten.
Kaart: In co-creatie — dummy- en simulatiedata; echte data blijft bij de instelling.
Balk: Zie ook de schets van Bert: er is al een plek om te delen, en een community-pagina.
Notes: Bert Kremer vertelt straks over dashboards zelf bouwen met AI en delen tussen instellingen in een GitHub-achtige constructie. Die bestaat al: github.com/cedanl, open repo's, iedereen kan een issue aanmaken. Bij de Uitnodigingsregel zag je hoe dat werkt met de preparatie. Werkwijze: elke activiteit een pitch, altijd in co-creatie, open source, ontwikkelen op dummy- en simulatiedata, echte data blijft bij de instelling; AI-agents vast onderdeel, afspraken vastgelegd in skills.

## Slide 11 — Generiek worden, **concreet blijven**
type: cards
deel: Standaard
label: DE SPANNING
Elke use case brengt nu zijn eigen datamodel mee.
Kaart: Vanuit use case: snel en concreet — werkt nu, maar het volgende project vraagt net weer andere data.
Kaart: Vanuit standaard: breed herbruikbaar — één keer goed beschreven, maar abstract: er komt niets af.
Balk: De kunst: use cases kiezen binnen een kader, en per project correct afronden.
Notes: Vanuit een use case bouw je snel iets concreets, maar elk project neemt zijn eigen datamodel mee. Vanuit een standaard ben je breed herbruikbaar, maar het wordt abstract en projectmatig lastig af te ronden. Wij willen allebei.

## Slide 12 — Ons plan: use cases **kaderen met HORA/MORA**
type: chain
deel: Standaard
label: HET PLAN
Use case (bv. uitval signaleren) → functiemodel (welke bedrijfsfunctie?) → informatiemodel (welke informatieobjecten?) → datamodel (hoe staat het bij jullie?)
Uitkomst: kader voor use cases · gestructureerd ontsluiten · zelfde taal over instellingen heen
Notes: Dit is het plan. We gaan meer kijken naar HORA en MORA: het functiemodel en het informatiemodel. Met het functiemodel zie je welke bedrijfsfunctie een use case raakt, met het informatiemodel welke informatieobjecten erbij horen. Dan pas kijken we hoe dat in jullie datamodellen staat. Zo wordt het kader van use cases helder en kunnen instellingen informatie gestructureerd ontsluiten.

## Slide 13 — Bouwen **zonder echte data**
type: steps
deel: Standaard
label: SIMULATIEDATA
1. Jullie datamodel: tabellen, velden en relaties, geen studentgegevens
2. Simulatiedata: zelfde structuur en relaties, geen echte persoonsgegevens
3. Tools die passen: gezamenlijk ontwikkeld en gedeeld, zonder echte data te delen
Notes: We willen kijken naar de datamodellen die instellingen nu hebben: alleen de structuur. Daarmee maken we simulatiedata. De datamodellen die we nu hebben zijn nog vanuit use cases gedacht; dat kan breder.

## Slide 14 — Hoe sluit dit aan **bij jullie**?
type: statement
deel: Gesprek
label: GESPREK
Datamodellen, koppelingen, HORA/MORA: waar staan jullie, en waar zien jullie kansen?
Notes: Open gesprek. Hoe sluit dit aan bij jullie: welke datamodellen hebben jullie, hoe kijken jullie naar HORA/MORA, en werkt samen bouwen op deze manier voor jullie?
