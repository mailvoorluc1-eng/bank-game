# De Centrale Bankier

Browserspel: jij bent de baas van de centrale bank. Kies elk kwartaal de rente
en houd inflatie en werkloosheid in bedwang, anders word je ontslagen.

Spelen: open `index.html` in je browser.

## Economische regels (vereenvoudigd)

- Reële rente = rente − verwachte inflatie. Neutraal is 1%.
- Rente-effect: 30% direct, 70% een kwartaal later.
- Werkloosheid = 4 + 0,6 × (vorige − 4) + 0,3 × rente-effect + vraagschok.
- Phillipscurve: inflatie = verwachte inflatie − 0,5 × (werkloosheid − 4) + aanbodschok.
- Verwachtingen: mix van oude verwachting en huidige inflatie; bij meer
  vertrouwen dichter bij het doel van 2%.
- Vertrouwen daalt bij inflatie buiten 1–3% of werkloosheid boven 5%.
- Na kwartaal 1: 30% kans per kwartaal op een schok.

## Dagspel (proefversie)

`dagspel.html` is een kort potje van acht kwartalen in één tijdperk: de oliecrisis
van 1973. Iedereen krijgt dezelfde gebeurtenissen. Je leest het nieuws, kiest wat
de rente doet en ziet daarna waardoor de cijfers veranderden.

- Alles wat bij het tijdperk hoort staat in `TIJDPERK` bovenin het modelblok.
- Het model gebruikt dezelfde formules als hierboven, met eigen startcijfers,
  doelen en gebeurtenissen.
- Score: het gemiddelde vertrouwen over alle acht kwartalen, keer 10. Kwartalen na
  ontslag tellen als 0. `hoogste` is de beste score die mogelijk is; reken die
  opnieuw uit als je iets aan het tijdperk verandert.
- De echte jaarcijfers komen van Parlement.com. De rente en de kwartaaleffecten in
  het spel zijn bedacht.
- Het beeld hoort bij het tijdperk: hier een benzinepomp uit 1973, met het vertrouwen
  als tankmeter en een benzinebon als eindscherm. De lucht volgt de seizoenen.
- De lettertypes (Barlow en Bowlby One) komen van Google Fonts. Zonder internet
  gebruikt het spel gewone lettertypes.
