# Eindwerk Data Engineer: stroomnet, weer en eigen verbruik

Ik wil weten hoeveel stroom ik verbruik en welke invloed mijn thuisinstallatie daarop heeft. Daarvoor bouw ik een dataplatform dat het Belgische stroomnet, het weer en mijn eigen meter samenbrengt.

## Vijf vragen
1. Hoe verlopen verbruik en opwek, en hoeveel is zon?
2. Hoe hangt het weer samen met verbruik en opwek?
3. Wanneer zijn onbalansprijzen extreem?
4. Hoe goed zijn de voorspellingen van Elia?
5. Hoe verhoudt mijn verbruik zich tot het net?

## Bronnen
- Elia Open Data: belasting, onbalans, opwek en voorspellingen
- Open-Meteo: weer in Antwerpen, Brussel, Gent, Luik en Oostende
- Eigen meter: HomeWizard P1-meter, uitgelezen op mijn NAS

## Aanpak
De data gaat door drie lagen: bronze (ruwe data), silver (Data Vault) en gold (sterschema). De planning volgt de lagen en niet de tool, want ik werk gelijk met de lessen.

## Planning
- Fundering: 11 januari tot 21 februari 2027
- Bronze: 22 februari tot 11 april
- Silver: 12 april tot 9 mei
- Gold: 10 mei tot 6 juni
- Businessvragen: 7 tot 23 juni
- Eindpresentatie: 30 juni

## Zo lees je dit project
- Een milestone is een deadline
- Een hoofdissue is een fase
- Een sub-issue is een deliverable, met de voorwaarde "Klaar als"

## Buiten scope
Realtime verwerking en een Power BI dashboard.
