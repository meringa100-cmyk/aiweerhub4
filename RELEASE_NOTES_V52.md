# AI WeerHub V52 — release notes

## Status
- Candidate release: V52
- Werkbranch: `aiweerhub-v52-stabilisatie`
- Productiebasis: `main`
- Testomgeving: https://aiweerhub-v52-test-paald89em-meringa100-cmyk.vercel.app
- Productie is niet gewijzigd door deze releasekandidaat.

## Wijzigingen
1. Versie- en cachebeheer gelijkgetrokken op V52. De app laadt de V52-fragmenten en gebruikt een nieuwe service-worker-cache om oude clientbestanden minder snel vast te houden.
2. Tijdselectie afgestemd op de lokale API-tijd van de gekozen locatie. De actuele tijd uit Open-Meteo wordt gebruikt om het juiste uur in de modelverwachting en 15-minuten-neerslagverwachting te selecteren.
3. Live ensembleberekening vereenvoudigd naar gelijke weging van alle beschikbare weermodellen. Historische vergelijkingsscores beïnvloeden de live verwachting niet meer.
4. Historische modelvergelijking eerlijker benoemd. De vergelijking gebruikt ECMWF IFS als referentie en is geen vergelijking met onafhankelijke waarnemingen of bewezen nauwkeurigheidsscore.
5. Terminologie in de interface aangepast van AI-vertrouwen/modelzekerheid naar modelconsistentie of modelovereenkomst. De score beschrijft de mate waarin de beschikbare modellen overeenkomen; het is geen kans dat de voorspelling juist is.
6. KNMI-modeldata blijft geleverd via Open-Meteo; er is geen rechtstreekse KNMI API-koppeling.

## Controle
- JavaScript-syntaxis van de inline scripts in de app-fragmenten is eerder gecontroleerd en gaf geen syntaxfouten.
- Vercel-testdeployment voor de V52-branch is succesvol gebouwd en heeft status READY.
- De gebruiker heeft de testomgeving geopend en gemeld dat de onderdelen naar zijn beoordeling werken.
- Er is geen geautomatiseerde GitHub Actions-testworkflow voor deze wijziging gerapporteerd.
- De testomgeving is een afzonderlijk Vercel-project; de bestaande productieomgeving en `main` zijn niet aangepast.

## Voor vrijgave
- Laatste controle uitvoeren op telefoon en desktop, bij voorkeur ook met een tweede plaats buiten Emmen.
- Controleer bij live gebruik of de gewenste weermodellen beschikbaar blijven en of foutmeldingen bij tijdelijke API-uitval begrijpelijk zijn.
- Pas na expliciete vrijgavebeslissing de pull request samenvoegen naar `main` en de productieomgeving bijwerken.
