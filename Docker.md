![Docker-Logo](https://github.com/r1001280/WikiLandscape/assets/163847706/4652db3f-19c3-4f82-80a7-86321c85c032)
# Wat is Docker 
om het implementeren, schaalbaarheid en het beheer van applicaties te automatiseren met behulp van containers waardoor alle nodige services in steken om jouw applicatie te doen werken zoals een webserver en database en alle nodige informatie om deze tools samen te laten erken en beheren.
## hoe wekt het
![container](https://github.com/r1001280/WikiLandscape/assets/163847706/d6a1165c-4552-4e23-9dcf-3284196e0a2c)
* Containers:
 Containers zijn uitvoerbare pakketten die alles bevatten wat nodig is om een stukje software uit te voeren, zoals de code, runtime, bibliotheken en systeemhulpprogramma's.
* Images:
 Docker-images zijn alleen-lezen sjablonen die de instructies bevatten voor het maken van een Docker-container. Ze kunnen worden gezien als blauwdrukken voor containers.
* Dockerfile:
 Een Dockerfile is een script dat een reeks instructies bevat over hoe een Docker-image moet worden gebouwd. Elke instructie in een Dockerfile creëert een nieuwe laag in de image.
## Voordelen van het gebruik van Docker
* Portabiliteit:
 Containers kunnen consistent draaien in verschillende omgevingen, of het nu op de ontwikkelmachine van een ontwikkelaar, on-premises datacenters of cloudomgevingen is. Dit zorgt ervoor dat applicaties hetzelfde gedrag vertonen, ongeacht waar ze worden geïmplementeerd.
* Isolatie:
 Containers bieden een 
mate van isolatie, wat betekent dat elke container onafhankelijk van de andere draait. Dit helpt bij het handhaven van een schone en veilige omgeving door applicaties van elkaar te isoleren.
* Schaalbaarheid:
 Docker maakt het gemakkelijk om applicaties horizontaal te schalen door meer containerinstanties toe te voegen wanneer dat nodig is.
## Voorbeelden van gebruik met Docker
* Microservices:
 Docker is zeer geschikt voor microservices, waarbij applicaties worden opgesplitst in kleinere, onafhankelijke services die onafhankelijk kunnen worden ontwikkeld, geïmplementeerd en geschaald.
* Ontwikkelomgevingen:
 Docker kan gebruikt om consistente ontwikkelomgevingen te creëren die de productie nabootsen, waardoor het probleem van "het werkt op de gebruikte machine" wordt verminderd.*
* Testen en Automatisering:
 Containers zijn ideaal voor geautomatiseerd testen en continue integratiepijplijnen, omdat ze een betrouwbare en reproduceerbare omgeving bieden voor het uitvoeren van tests.
***
Dit toont aan dat Docker een cruciaal hulpmiddel is geworden bij het ontwerpen en moderniseren van applicaties.
# Installatie-instructies
* Om docker te instaleren gaan we naar de officiële website van docker (https://www.docker.com/products/docker-desktop/)
* Afhankelijk van jouw besturings systeem ga je een andere versie van docker moeten installeren:
  * Windows: Download voor windows
  * Linux: Download voor Linux
  * macOS: Downlood voor macOS
* Wanneer je installatie bestand gedownload is open je deze en volg je de instructies die meegegeven worden.
* je docker is nu geïnstalleerd en klaar voor gebruik.
### Basiscommando's
Hier ga ik jullie een paar van de basis commando's tonen en een beetje meer info over wat ze precies moeten doen of betekenen.
### Docker run
* voorbeeld: `docker run -d -p 80:80 hallo`
* Dit commando wordt gebruikt om een container te starten op basis van een Docker-image.
### Docker build
* voorbeeld: `docker build -t mijn-image:latest .`
* Dit commando wordt gebruikt om een Docker-image te bouwen vanuit een Dockerfile.
### Docker ps
* voorbeeld: `docker ps`
* dit toont een lijst van alle containers die worden uitgevoerd
### docker image
* voorbeeld: `docker image`
* dit commando toont een lijst van alle images die lokaal beschikbaar zijn met alle gegevens zoals wanneer deze zijn aangemaakt enzovoort.
# Dockerfile
### Wat is een dockerfile
* Een dockerfile is een bestand die de stappen en instructies bevat om een docker-image op te bouwen.
* Een dockerfile kan je meerdere keren gebruiken om deze image steeds te kunnen opbouwen.
### voorbeeld dockerfile
hier is een voorbeeld van een dockerfile met uitleg wat alles doet of betekent.

![voorbeeld docker file](https://github.com/r1001280/WikiLandscape/assets/163847706/e16a701b-4ede-4418-b917-1a77c9a6e8eb)

* `FROM`: Bepaalt de basisimage waar je image op gebouwd zal worden.
* `WORKDIR`: Stelt de werkdirectory in waar de commando’s zullen worden uitgevoerd.
* `COPY`: Kopieert bestanden van je lokale bestandssysteem naar de image.
* `RUN`: Voert een commando uit in de image tijdens het bouwen. Dit kan bijvoorbeeld zijn om dependencies te installeren.
* `CMD`: Geeft het commando aan dat moet worden uitgevoerd wanneer een container van de image wordt gestart.
# Docker Compose
### Wat is docker compose
Docker Compose is een tool die wordt gebruikt om het proces van het definiëren, uitvoeren en beheren van multi-container Docker-applicaties te vereenvoudigen.
### Voorbeeld docker-compose
![stap 2 mongodb volledige code](https://github.com/r1001280/WikiLandscape/assets/163847706/55b4463f-d9d2-485c-a640-9cc68349580a)

Meer uitleg over wat de inhoud van deze file betekent kan je terug vinden in de CMS en mongoDB pagina. Dit voorbeeld is van de mongoDB pagina voor als je er meer uitleg over wilt weten kan je daar alvast een kijkje gaan nemen.











