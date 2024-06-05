# wat is CMS
CMS (Content Management Systeem) is een softwaretoepassing waarmee gebruikers digitale inhoud kunnen maken, bewerken, beheren en publiceren vaak zonder uitgebreide technische kennis of vaardigheden te vereisen. 
### Functies van een CMS
* Content Creatie: CMS'en bieden gebruikers tools om verschillende soorten inhoud te maken, zoals tekst, afbeeldingen, video's, enzovoort.
* Content Bewerking: Gebruikers kunnen bestaande inhoud bewerken en aanpassen binnen het CMS-platform. Dit kan het bijwerken van tekst, het vervangen van afbeeldingen, het toevoegen van nieuwe pagina's, enzovoort omvatten.
* Content Publicatie: Zodra inhoud is gemaakt en bewerkt, kan het CMS worden gebruikt om het te publiceren op een website, blog, of een ander digitaal platform.
* Themabeheer en Aanpassing: CMS'en bieden vaak flexibiliteit voor het aanpassen van het uiterlijk en de functionaliteit van een website via thema's, sjablonen en plug-ins
### bekende CMS voorbeelden 
* **Wordpress**: is een van de meest populaire en veelgebruikte content management systemen (CMS) ter wereld. Het werd oorspronkelijk gelanceerd in 2003 door Matt Mullenweg en Mike Little als een platform voor het bloggen, maar is sindsdien geëvolueerd tot een veelzijdig CMS dat wordt gebruikt voor het bouwen van allerlei soorten websites.
* **Drupal**: onderscheidt zich als een robuust en flexibel CMS, populair bij grote bedrijven, overheidsinstellingen en non-profitorganisaties. Het werd in 2001 gelanceerd door Dries Buytaert en biedt krachtige mogelijkheden voor het bouwen van complexe websites.
* **Joomla**: is een flexibel en veelzijdig CMS, gelanceerd in 2005. Het is geschikt voor een breed scala aan websites, van eenvoudige blogs tot uitgebreide bedrijfsportalen.
* **Magento**: is een krachtig en veelzijdig e-commerce platform dat bekend staat om zijn robuustheid en uitgebreide functionaliteiten. Het werd oorspronkelijk gelanceerd in 2008 en is sindsdien een van de meest populaire keuzes geworden voor het bouwen van online winkels.
* **Wix**: is een populaire website builder die bekend staat om zijn gebruiksvriendelijkheid en flexibiliteit. Het werd opgericht in 2006 en is sindsdien uitgegroeid tot een van de meest gebruikte platforms voor het maken van websites zonder dat technische kennis vereist is

Elk platform heeft zijn eigen sterke punten en is geschikt voor verschillende soorten projecten, afhankelijk van de behoeften van de gebruiker.

Ik heb wordpress gekozen voor mijn CMS omdat dit een zeer gemakkelijke tool is om te gebruiken waar je ook niet veel van programming moet kennen om een mooie simpele pagina te maken. je kan er themas op kiezen die je layout van de site al voor je maken wat tijd besparend is.
# Instellen van een CMS
Hier ga ik jullie stap voor stap tonen hoe dat je de CMS **Wordpress** kan opstellen om te gebruiken via docker.
### Stap 1
In de eerste stap gaan we via de applicatie **Visual Studio Code** de nodige code maken in een docker-composse.yml file.Als je geen visual studio hebt kan je deze downloaden via deze link: 
* https://code.visualstudio.com/
Eens dat je de applicatie hebt gedownload kunnen we aan de slag gaan. Open je Visual studio code en maak je een folder aan met de naam: **Wordpress**

In deze folder maak je vervolgens een nieuwe file aan met de naam: **docker-compose.yml**

Als je dit gedaan hebt zie je het volgende resultaat zoals vertoond op de onderstaande foto.
![Wordpress stap 1 ](https://github.com/r1001280/WikiLandscape/assets/163847706/2f56f8b1-6d9c-4f42-8af1-f7d79aa95598)
### Stap 2````
In deze stap gaan we de code instellen voor het opstellen van de database en container van onze Wordpress. Gebruik hiervoor de volgende meegegeven code.Ik ga je direct ook per deel van de code een stukje uitleg geven over wat alles is of zou moeten doen.
### Version en services
![service en version](https://github.com/r1001280/WikiLandscape/assets/163847706/f77db5a4-784c-4bfa-a38d-8d5e9520c69f)
* Version: Dit geeft de versie van de Docker Compose file aan. Versie 3.9 is een moderne versie die gebruik maakt van de nieuwste features.
* Services: Dit gedeelte definieert de verschillende services die worden uitgevoerd als containers.
### Database Service (db)
![uitleg db wordpresss](https://github.com/r1001280/WikiLandscape/assets/163847706/a9adc8fd-b363-40ee-8175-f4220f5be2a4)
* image: De `mysql:latest` image wordt gebruikt voor de MySQL database.
* volumes: `db_data_volume` wordt gemount op /var/lib/mysql om de databasegegevens persistent te maken.
* restart: De container wordt altijd herstart bij falen (`always`).
* environment: Omgevingsvariabelen om de MySQL database te configureren:
  * `MYSQL_ROOT_PASSWORD`: root wachtwoord voor MySQL.
  * `MYSQL_DATABASE`: de standaard database die wordt aangemaakt.
  * `MYSQL_USER`: gebruikersnaam voor toegang tot de database.
  * `MYSQL_PASSWORD`: wachtwoord voor de gebruiker.
* networks: De container wordt aangesloten op het `dockerwp` netwerk.
### phpMyAdmin Service (phpmyadmin)
![uitleg admin wordpresss](https://github.com/r1001280/WikiLandscape/assets/163847706/afa196b0-e218-4590-8b89-ebecc1c0bede)
* depends_on: Zorgt ervoor dat de `db` service gestart is voordat `phpmyadmin` start.
* image: De `phpmyadmin` image wordt gebruikt voor phpMyAdmin.
* restart: De container wordt altijd herstart bij falen (`always`).
* ports: De containerpoort 80 wordt naar hostpoort 8080 gemapt.
* environment: Omgevingsvariabelen voor phpMyAdmin configuratie:
  * `PMA_HOST`: hostname van de database (`db`).
  * `MYSQL_ROOT_PASSWORD`: root wachtwoord voor MySQL.
* networks: De container wordt aangesloten op het `dockerwp` netwerk.
### WordPress Service (wordpress)
![uitleg wordpress wordpresss](https://github.com/r1001280/WikiLandscape/assets/163847706/4da31d0d-48d1-422d-8653-8cf0fce15556)
* depends_on: Zorgt ervoor dat de `db` service gestart is voordat `wordpress` start.
* image: De `wordpress:latest` image wordt gebruikt voor WordPress.
* volumes: Twee volumes:
  * `wordpress_data_volume` wordt gemount op `/var/www/html` voor persistente opslag van WordPress gegevens.
  * De lokale `./src` directory wordt ook gemount op `/var/www/html` voor ontwikkeling.
* ports: De containerpoort 80 wordt naar hostpoort 8000 gemapt.
* restart: De container wordt altijd herstart bij falen (`always`).
* environment: Omgevingsvariabelen voor WordPress configuratie:
  * `WORDPRESS_DB_HOST`: hostname van de database (`db`).
  * `WORDPRESS_DB_USER`: gebruikersnaam voor toegang tot de database.
  * `WORDPRESS_DB_PASSWORD`: wachtwoord voor de gebruiker.
  * `WORDPRESS_DB_NAME`: naam van de database.
* networks: De container wordt aangesloten op het `dockerwp` netwerk.
### Networks
![uitleg networks wordpresss](https://github.com/r1001280/WikiLandscape/assets/163847706/79e39772-2a30-4f1e-a836-a1da9d24d221)
* Dit definieert een netwerk genaamd `dockerwp` waar alle services op aangesloten worden om met elkaar te communiceren.
### Volumes
![uitleg volumes wordpresss](https://github.com/r1001280/WikiLandscape/assets/163847706/3eada99a-3727-4864-a008-b66a49fa2248)
* Dit definieert de volumes `db_data_volume` en `wordpress_data_volume` die worden gebruikt voor persistente opslag van respectievelijk de MySQL databasegegevens en de WordPress gegevens.

Als je alle code in deze stap hebt overgeschreven zou je dit moeten uitkomen
![Wordpress stap 2](https://github.com/r1001280/WikiLandscape/assets/163847706/d471012f-4137-4c2f-b888-30122784e62e)
![Wordpress stap 2 2](https://github.com/r1001280/WikiLandscape/assets/163847706/65fb50b3-d060-4a94-82db-ce6f10145198)
### Stap 3
Eens dat we alle code hebben kunnen we onze container eindelijk maken. Dit doen we door de terminal te openen op Visual studio code. Dit doe je door boven aan op terminal te klikken en dan new terminal.

![terminal openen](https://github.com/r1001280/WikiLandscape/assets/163847706/0e02cafc-fe9d-47bf-b070-83487046e453)
![terminal foto](https://github.com/r1001280/WikiLandscape/assets/163847706/46d26326-30ae-44ef-8162-c309d22cce01)

Eens in de terminal voor je het commando `docker-compose up -d` uit dit zou de container moeten maken.
![docker-compose](https://github.com/r1001280/WikiLandscape/assets/163847706/eab8249c-8380-49bb-aaa0-1dca66598428)

Als je uitgevoerde commando werkt krijg je het volgende te zien, hier worden alle nodige onderdelen van onze container gemaakt.
### Stap 4 
Open nu je Docker desktop applicatie en je zult dan je nieuwe aangemaakte container vinden. Door de code die we hebben geschreven 
![container](https://github.com/r1001280/WikiLandscape/assets/163847706/88c79cb2-db2b-473c-84e8-0797918933a3)

Als je nu op het pijltje links van je container drukt vouwt hij open en zie je de database en de webserver die we hebben gemaakt.
Als we onze wordpress applicatie willen gebruiken moeten we bij de wordpres-1 op de poort 8000:80 klikken zo kan je nu de webserver openen die we hebben gamaakt om wordpress te gebruiken.

![container open](https://github.com/r1001280/WikiLandscape/assets/163847706/ac33842a-1713-472c-ae9e-b6378f5de6dc)

Als je dit hebt gedaan opent je webbrowser vanaf hier moet je je wordpress gaan instellen op de manier dat jij het wilt:
* je kiest de taal die je wilt gebruiken.
* De titel van je website.
* je username, wachtwoord en email.
* En of je de optie wilt dat mensen je site kunnen op zoeken of niet.

Als je al je gegevens hebt in gevuld kan je nu op de install wordpress knop drukken. Als je alles goed gedan hebt kom je nu op het login schrerm
![log in wordpress](https://github.com/r1001280/WikiLandscape/assets/163847706/26538fb8-7824-4e98-ba21-7a8cf4da3d30)

Druk op log in en vul je gegevens in de je hebt gebruikt druk dan nog is op log in en KLAAR!!.Je kan nu begingen met het maken van jouw website met de hulp van docker en wordpress. 
## Mijn Gemaakte CV site
![cv pagina 1](https://github.com/r1001280/WikiLandscape/assets/163847706/dfcc7df9-1b25-46fd-9eed-d7afbceca70d)
![cv pagina 2](https://github.com/r1001280/WikiLandscape/assets/163847706/1447a0ef-6f20-4992-b596-ae108927e20e)
![cv pagina 3](https://github.com/r1001280/WikiLandscape/assets/163847706/854f319e-925a-4eb8-92d7-f815fc4bbaaa)

