
![mongoDB](https://github.com/r1001280/WikiLandscape/assets/163847706/48e1b891-5087-470c-b1bf-cb2d891590c3)
# Wat is MongoDB
MongoDB, uitgebracht in 2009, is een databasesysteem dat regelmatig wordt bijgewerkt. Het gebruikt een documentmodel om gegevens op te slaan in documenten en verzamelingen. Deze gegevens worden in een structuur zoals JSON, BSON, of YAML bewaard.
## voordelen van het gebruik van een MongoDB
* Flexibiliteit en Schaalbaarheid
 Een belangrijk voordeel van MongoDB is de flexibiliteit en schaalbaarheid van de database. In tegenstelling tot relationele databases blijft het wijzigen van gegevens in een documentdatabase beperkt tot het betreffende document, waardoor de flexibiliteit wordt vergroot. Daarnaast biedt MongoDB verschillende gebruiksvriendelijke opties om de database te schalen naarmate de applicaties groeien.

* Gebruiksvriendelijkheid
 MongoDB is zeer gebruiksvriendelijk met ondersteuning voor verschillende gebruikssituaties en een grote gemeenschap waardoor er veel bronnen te vinden zijn op het internet met een hele grote en uitgebreide documentaties over het onderwerp.
* Cloudhulpmiddelen:
 Een ander voordeel van MongoDB is de beschikbaarheid van diverse cloudhulpmiddelen, zoals MongoDB Atlas en MongoDB Realm
  * MongoDB Atlas: Dit is een multi-cloud databaseservice waarmee eenvoudig MongoDB-databases kunnen worden gemaakt, beheerd en geïmplementeerd.
  * MongoDB Realm: Dit platform biedt ontwikkelaars de mogelijkheid om snel verschillende toepassingen te bouwen die naadloos zijn geïntegreerd met MongoDB dit zorgt ervoor dat je complexere taken kunt uitvoeren. 

### Opstellen van MongoDB
Hier staan alle stappen stap voor stap uitgelegd om een MongoDB op te stellen.
### Stap 1:
bij de eerste stap gaan we even controleren of we al een MongoDB image hebben dit doen we door het uit te voeren van het volgende commando:
* docker images
![stap 1 mongodb](https://github.com/r1001280/WikiLandscape/assets/163847706/ed495582-d111-4262-a6ba-24c73c1ca57e)
Zoals je kunt zien hebben we nog geen MongoDB image.
### Stap 2:
Omdat we nog geen MongoDB image hebben moeten we die aanmaken. We kunnen online op het internet opzoeken naar images maar wat wij gaan doen is in onze Commandprompt zoeken naar images dit kunnen we doen door het uitvoeren van het volgende commando: 
* docker search mongodb

het comando hier is docker search en dan vullen we mongodb in als zoekwoord.
![stap 2 mongodb](https://github.com/r1001280/WikiLandscape/assets/163847706/ae759238-77ce-4e73-bf2d-659355519e85)
Na het uitvoeren van het commando zien we een lijst met allemaal verschillende images met het het zoekwoord mongodb. Wij gaan het eerste zoekresultaat gebruiken.
### Stap 3:
In de volgende stap gaan we de mongoDB image aanmaken op ons apparaat. Dit gaan we opnieuw weer doen door het uitvoeren van het volgende commando: 
* docker pull mongo

Na het uitvoeren van dit commando gaan we de image downloaden.
![stap 3 mongodb](https://github.com/r1001280/WikiLandscape/assets/163847706/3e88e298-2bfe-4280-9856-18f65114d7b9)
Eens dat je klaar bent met het downloaden van de image kunnen we het commando van de eerste stap nog is uitvoeren om te kijken of we de image op ons apparaat hebben staan.
het commando om te kijken naar jouw images:
* docker images
![stap 3 mongodb deel 2](https://github.com/r1001280/WikiLandscape/assets/163847706/f7f2f74a-4f3e-4286-b19a-365c7700281e)
Zoals je kan zien zou er nu een mongo image in de lijst moeten staan.
### Stap 4:
In deze stap gaan we onze container aan maken met behulp van de mongo image. Dit gaan we doen door het uitvoeren van het volgende commando:
* docker create mongo
![stap 4 mongodb](https://github.com/r1001280/WikiLandscape/assets/163847706/6a8887db-43ab-4de7-8a99-a40fab693878)
We zien dat de container word aangemaakt. Maar dit is een container die niet word uitgevoerd dus gaan we het volgende doen.
Als we het volgende commando uitvoeren 
* docker run --name mongoDB -d -p 27023:27017 mongo
![stap 4 mongodb deel 2](https://github.com/r1001280/WikiLandscape/assets/163847706/b03d1552-4d29-4e05-b1cb-d2300b454343)
Wat we hier nu eigenkijk gedaan hebben is een nieuwe container aangemaakt maar deze container wordt wel uitgevoerd. Dit kunnen we cecken dooer het uitvoeren van het volgende commando:
* docker ps
![stap 4 mongodb deel 3](https://github.com/r1001280/WikiLandscape/assets/163847706/12d3dbfe-6b97-4064-ab0e-0d7e76e60672)
Zoals we kunnen zien is de container aangemaakt en word deze uitgevoerd.
