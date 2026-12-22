# Werkinstructies — Inno Setup Studio

## Project en bronnen

Projectroot: C:\Devops\hnsoftwaredevelopment\Inno Setup Studio.
Product: afzonderlijke add-on voor Inno Setup 7.1.
Het oude InnoSetupStudio is een ander project.

Lees bij werkzaamheden de relevante delen van [Productspecificatie](docs/Productspecificatie.md), [ondersteuningsmatrix](docs/InnoSetup-ondersteuning.md), [Milestones](docs/Milestones.md), [Werkwijze](docs/Werkwijze.md) en de actieve slice in [todo](tasks/todo.md).

Een conceptplanning is geen toestemming om alle functies te bouwen. De gebruiker kiest de volgende milestone/slice.

## Productgrens

Inno Setup is the limit. Gebruik reguliere instellingen en gedocumenteerde native API's voor de doelversie. Bied geen onbewezen previeweigenschappen of kunstgrepen aan om Inno Setup-beperkingen te omzeilen.

Behoud de huidige werkplek als basis. Studio-taal, installertalen, previewtaal en tijdelijke uitprobeerwaarden blijven afzonderlijk. Bestaande projectgegevens worden behouden met gecontroleerde migraties.

## Acceptatie en Git

- Gebruik een branch met exact de technische milestonenaam, bijvoorbeeld m02-installertalen.
- Werk één slice af en rapporteer wijzigingen, build-/testresultaat en concrete testpunten.
- Laat visuele kliktests en echte installatieproeven aan de gebruiker over, tenzij expliciet anders gevraagd.
- Commit en push een slice pas na expliciet gebruikersakkoord op de beoordeelde stand.
- Merge en push main pas als alle slices zijn geaccepteerd/gepusht en de gebruiker de milestone als afgerond accepteert.
- Neem geen andere wijzigingen of bestaande lokale commits ongemerkt mee.
- Geen force-push, automatische reset/rebase of verlies van gebruikerswerk.
- Bestaande gebruikersinstructies en later gegeven correcties hebben voorrang.

## Documentatie spiegelen

Bij elk nieuw of gewijzigd Markdown-bestand kopieer de bijgewerkte versie naar:

C:\Devops\Obsidian\markdown\Development\HNSoftwareDevelopment\Inno Setup Studio

Behoud de relatieve paden. Controleer de kopie; meld expliciet als de doelmap onbereikbaar is of kopiëren niet lukt.

Markdown in de repository is de bron. Applicatiecode en buildoutput hoeven niet naar Obsidian.

## Verificatie

Bij code: voer een Release-build en relevante automatische tests uit. Bij uitsluitend documentatie: controleer inhoud, lokale links, diff en spiegeling; een applicatiebuild is dan niet nodig.

Controleer vóór nieuwe branches, commits, pushes en merges de actuele Git-status en de daadwerkelijke scope van de handeling. De remote heet origin; het bekende adres is https://github.com/hnsoftwaredevelopment/Inno-Setup-Studio.git, maar verifieer dit vóór publiceren.

## Releasenotes en website

Deze app heeft een pagina op de website van HN Software Development. Releasenotes en website horen bij het werk aan de app. Een release is pas klaar als beide zijn bijgewerkt.

- Projectcode op de website: `inno-setup-studio`
- Websiterepository: `hnsoftwaredevelopment/HNSoftwareDevelopmentWebsite` (privé). Meestal staat die naast de map van deze app. Kun je hem niet vinden, vraag dan om het pad.
- Lees daar eerst `Releasenotes/README.md` en `Website/README.md`. Bij verschillen gelden die bestanden.

### Bij elke wijziging

- Merkt een gebruiker iets van de wijziging, zet dan een regel onder `Unreleased` in `CHANGELOG.md` van deze repository. Bestaat het bestand niet, maak het dan aan.
- Ga na of de projectpagina nog klopt: `Website/Content/projecten/inno-setup-studio.json`, met de vertalingen in de mappen `en/` en `de/`. Meld wat er moet veranderen.
- Tests, refactoring en updates van pakketten horen niet in de releasenotes en niet op de website.

### Bij een release

1. Haal in de websiterepository de nieuwste `main` op en maak een branch.
2. Schrijf `nl.md`, `en.md` en `de.md` in `Releasenotes/bronnen/inno-setup-studio/<versie>/`. De versie is de GitHub-tag zonder de `v`. Groepeer per onderdeel, schrijf voor gebruikers en verzin niets.
3. Laat de gebruiker de teksten goedkeuren.
4. Maak de PDF's in PowerShell 7, op een computer met Word:
   `.\Releasenotes\Maak-Releasenotes.ps1 -Project inno-setup-studio -Versie <versie>`
5. Maak na akkoord de release op GitHub. Een tussenversie voor testers markeer je als pre-release.
6. Zet na akkoord de PDF's bij de release, met dezelfde opdracht en `-Publiceer`.

Versies en downloads komen niet in de JSON. De website haalt ze zelf uit GitHub Releases.

### Altijd

- Vraag toestemming voor elke commit, push, pull request, release en upload.
- Zet nooit wachtwoorden, tokens, licentiesleutels of databasedumps in een repository.
- Schermafbeeldingen bevatten geen persoonsgegevens en geen paden met een gebruikersnaam.
- Sluit af met de melding of releasenotes en website zijn bijgewerkt, of waarom dat niet nodig was.
