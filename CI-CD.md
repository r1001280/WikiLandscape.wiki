# Wat is CI/CD
CI/CD pipeline is een workflow die geautomatiseerd is om continue integratie van software mogelijk te maken.
### Continuous Integration (CI)
* Frequent Integratie: Ontwikkelaars voegen hun codewijzigingen meerdere keren per dag samen in een centrale repository.
* Geautomatiseerde Tests: Elke integratie wordt automatisch getest om snel fouten te detecteren. Geautomatiseerde tests worden uitgevoerd telkens wanneer nieuwe code wordt toegevoegd.
* Bouwautomatisering: De applicatie wordt automatisch opgebouwd na elke wijziging om ervoor te zorgen dat nieuwe code de bestaande build niet breekt.
### Continuous Deployment (CD)
* Geautomatiseerde Uitrol: Elke wijziging die de geautomatiseerde tests doorstaat, wordt automatisch naar productie uitgerold, zodat de applicatie altijd in een uitrolbare staat is.
* Handmatige Goedkeuring: Wijzigingen worden uitgerold naar een staging-omgeving en kunnen met handmatige goedkeuring naar productie worden gepusht. 
* Snelle Feedback: Ontwikkelaars krijgen onmiddellijke feedback van gebruikers en belanghebbenden. Wat helpt bij het snel identificeren en oplossen van problemen.
### Tools
hier zijn een aantal voorbeelden van CI/CD tools:
* Jenkins
* Travis CI
* Gitlab
* Teamcity
* Azure devops

Er zijn nog veel meer tools Voor CI/CD gebruik maar ze allemaal op sommen zou een hele lijst maken dus als je nog meer info wilt over welke tools er nog bestaan raad ik je aan om deze op te zoeken.

# Instellen van een pipeline met github
* Voor het instellen van de pipeline heb je een docker file nodig hier is een klein voorbeeld
![voorbeeld docker file](https://github.com/r1001280/WikiLandscape/assets/163847706/eb155143-c421-490a-bd21-b674b5f11dcf)

De volgende stap is een nieuwe directory aan te maken doe dit door naar je code paginna te gaan in je github repository en een nieuwe file aan te maken.
Waar je de naam van je file moet invoeren voor je het volgende in:
* .github/workflows/docker-build-push.yml

dit gaat automatisch de nodige pathway maken en de naam van je bastand waar we de volgende code invoeren:
![vroom1](https://github.com/r1001280/WikiLandscape/assets/163847706/82bb1146-2ad8-47e3-9678-3182bd9ef373)
![vroom2](https://github.com/r1001280/WikiLandscape/assets/163847706/94982eaa-c58c-4e48-9dbc-c6299ab0a851)

Nn je github repository moet je in de setings bij **Secrets and variables** dan **Actions**  2 nieuwe repository secrets aan maken. Dit doe je door:
* op new repository secret te klikken
* geef deze secrets de naam DOCKER_USERNAME en DOCKER_PASSWORD
* in deze secrets zet je jouw docker hub username en password.
![secrets](https://github.com/r1001280/WikiLandscape/assets/163847706/24b7754c-56e2-42c0-be29-fa45bef818f0)

voor dat je jouw code pusht en commit moet je eerst nog de volgende commandos uitvoeren.
* `docker build -t jaysonvd/getting-started:latest .`
* `docker run -p 3000:3000 jaysonvd/getting-started:latest`

Als je nu je nu commit op github krijg je het volgende te zien
![commit landscape](https://github.com/r1001280/WikiLandscape/assets/163847706/112d6ca3-fef2-4046-8dd3-2f959c1e31e8)

Normaal gezien als je alle stappen juist hebt gedaan heb je geen error. Als je nu een aan passing doet aan jouw code word deze nu automatisch gepusht naar jouw github.

(Ik heb hier een error die ik niet opgelost krijg daarom dat ik het laatste deel niet kan tonen via fotos)

