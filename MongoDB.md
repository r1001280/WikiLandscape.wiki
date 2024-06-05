
![mongoDB](https://github.com/r1001280/WikiLandscape/assets/163847706/48e1b891-5087-470c-b1bf-cb2d891590c3)
# Wat is MongoDB
MongoDB, uitgebracht in 2009, is een databasesysteem dat regelmatig wordt bijgewerkt. Het gebruikt een documentmodel om gegevens op te slaan in documenten en verzamelingen. Deze gegevens worden in een structuur zoals JSON, BSON, of YAML bewaard.
### voordelen van het gebruik van een MongoDB
* Flexibiliteit en Schaalbaarheid
 Een belangrijk voordeel van MongoDB is de flexibiliteit en schaalbaarheid van de database. In tegenstelling tot relationele databases blijft het wijzigen van gegevens in een documentdatabase beperkt tot het betreffende document, waardoor de flexibiliteit wordt vergroot. Daarnaast biedt MongoDB verschillende gebruiksvriendelijke opties om de database te schalen naarmate de applicaties groeien.

* Gebruiksvriendelijkheid
 MongoDB is zeer gebruiksvriendelijk met ondersteuning voor verschillende gebruikssituaties en een grote gemeenschap waardoor er veel bronnen te vinden zijn op het internet met een hele grote en uitgebreide documentaties over het onderwerp.
* Cloudhulpmiddelen:
 Een ander voordeel van MongoDB is de beschikbaarheid van diverse cloudhulpmiddelen, zoals MongoDB Atlas en MongoDB Realm
  * MongoDB Atlas: Dit is een multi-cloud databaseservice waarmee eenvoudig MongoDB-databases kunnen worden gemaakt, beheerd en geïmplementeerd.
  * MongoDB Realm: Dit platform biedt ontwikkelaars de mogelijkheid om snel verschillende toepassingen te bouwen die naadloos zijn geïntegreerd met MongoDB dit zorgt ervoor dat je complexere taken kunt uitvoeren. 

# Opstellen van MongoDB
Hier staan alle stappen stap voor stap uitgelegd om een MongoDB op te stellen. Zoals Eerder vermeld bij de CMS pagina gaan we hiervoor ook Visual Studio code voor nodig hebben en een docker-compose.yml file aan maken
Stap 1
* maak een folder aan met de naam Mongodb en open deze in visual studio code.
* Maak een file docker-compose.yml aan in deze folder.

![mongo vsc file](https://github.com/r1001280/WikiLandscape/assets/163847706/e222d6aa-a865-438f-9a51-6022b8340416)
### Stap 2
In de volgende stap geef ik jullie de code mee dat jullie in deze file gaan moeten schrijven. ik ga jullie ook een stukje uitleg geven over wat alle delen van de code precies in moet houden en of wat ze moeten doen.

![stap 2 mongodb volledige code](https://github.com/r1001280/WikiLandscape/assets/163847706/7d32c2ba-2c79-4d7a-b72e-12f6098c16ca)
### Version
![mongo version](https://github.com/r1001280/WikiLandscape/assets/163847706/b7e79f59-b277-4491-99c4-2d5d88da5d4f)

* Dit geeft de versie van de Docker Compose file aan. Versie 3.8 is een gangbare versie die veel features ondersteunt.
### services
![mongo services](https://github.com/r1001280/WikiLandscape/assets/163847706/5702b2ea-7e60-4b0a-8324-cc187cc38307)

* Dit gedeelte definieert de verschillende services die worden uitgevoerd als containers.
### MongoDB Service (mongo)
![mongo mongo](https://github.com/r1001280/WikiLandscape/assets/163847706/557fcae2-384b-47a5-abc5-cc4757ed9f82)

* image: De `mongo:latest` image wordt gebruikt voor de MongoDB database.
* ports: De containerpoort 27017 wordt naar hostpoort 27018 gemapt.
* volumes: `my-data` wordt gemount op `/var/lib/mongodb/data` om de databasegegevens persistent te maken.
### Mongo Express Service (mongo-express)
![mongo express](https://github.com/r1001280/WikiLandscape/assets/163847706/1f87e47e-ff42-4ff0-a68a-ba9ab3c47ebc)

* image: De `mongo-express:latest` image wordt gebruikt voor Mongo Express.
* ports: De containerpoort 8081 wordt naar hostpoort 8082 gemapt.
* environment: Omgevingsvariabelen om Mongo Express te configureren:
  * `ME_CONFIG_BASICAUTH_USERNAME`: gebruikersnaam voor basisverificatie.
  * `ME_CONFIG_BASICAUTH_PASSWORD`: wachtwoord voor basisverificatie.
### Volumes
![mongo volume](https://github.com/r1001280/WikiLandscape/assets/163847706/70501e85-c132-4080-a297-e84ae13d9cef)

* Dit definieert het volume `my-data` dat wordt gebruikt voor opslag van de MongoDB databasegegevens.
### Stap 3
Eens dat we alle code hebben kunnen we onze container eindelijk maken. Dit doen we door de terminal te openen op Visual studio code. Dit doe je door boven aan op terminal te klikken en dan new terminal.
![terminal openen](https://github.com/r1001280/WikiLandscape/assets/163847706/adf91093-a20f-47da-a913-bb1fc086732e)
![terminal foto](https://github.com/r1001280/WikiLandscape/assets/163847706/cd2e92d9-5587-466b-8388-e4027b0ed327)

Eens in de terminal voor je het commando `docker-compose up -d` uit dit zou de container moeten maken.
![mongo composed](https://github.com/r1001280/WikiLandscape/assets/163847706/441c81af-5ae3-44cc-af08-3e06e90d23e8)

Als je nu de docker desktop applicatie opent kan je zien dat er een nieuwe container is aangemaakt die kan uitgevoerd worden. De naam van deze caonteiner is mongodb.

om jouw database te openen klik je op de pijl naast jouw container om hem pen te vouwen. en dan klik je op poort van de onderstaande mongo-express-1.
![docker mongo conteiner](https://github.com/r1001280/WikiLandscape/assets/163847706/3916282d-352c-46f9-8c83-8f0cc6faaa71)
![Schermafbeelding 2024-06-05 140450](https://github.com/r1001280/WikiLandscape/assets/163847706/d8c2cf59-e0ca-4a8e-a860-d3934a2ba9c3)

Dit brengt je naar je browser waar je gevraagd word een username en password in te geven deze hebben we ingesteld in onze code. Als je deze hebt aangepast gaat deze anders zijn voor jouw. Maar als je de code volledig mee over genomen hebt gaan jouw gegevens het volgende zijn.
* Username: username
* Password: password

Dit logt je in in jouw mongodb omgeving nu kan je eindelijk aan de slag gaan met jouw database gefeliciteerd!

## beheren van een mongodb 
### aanmaak db
om een database te maken moet je een naam meegeven voor je database en op de blauwe knop create database klikken. Zoals getoond wordt op de foto.

![create db](https://github.com/r1001280/WikiLandscape/assets/163847706/d4487a46-8ceb-457a-8a39-a63759b58b10)

### aanpasen database
voor het bekijken van je files en of files toetevoegen moet je bij jouw dtabase op de grote groene knop view drukken zoals in de foto getoond word.
![view db](https://github.com/r1001280/WikiLandscape/assets/163847706/cf8345d4-c08f-433c-ab7a-8eb00279dbb3)
### file toevoegen aan je database
Dit doe je door op de groene knop new document te klikken.

![new document](https://github.com/r1001280/WikiLandscape/assets/163847706/f4e406d5-2918-48e1-b19a-a5276f06a756)
![new document 2](https://github.com/r1001280/WikiLandscape/assets/163847706/5d9e5f27-f29f-4bb9-8410-96c03cb9d617)







