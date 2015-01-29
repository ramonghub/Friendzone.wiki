# Design Document
Friendzone is een app die de gebruiker in staat stelt om met een bepaalde (groep) andere gebruiker(s) een activiteit te plannen. De gebruiker kan voor een activiteit zijn/haar voorkeur van activiteit aangeven. Uiteindelijk wordt activiteit met de meeste stemmen bekend.

## Functionaliteiten
### Minimum viable product
* Gebruiker kan inloggen met eigen account
* Er kan een overzicht van activiteiten waar gebruiker aan deel neemt worden weergegeven
* Per groep kan worden gezien welke activiteiten er zijn gepland
* De gebruiker kan aanwezig en afwezig zetten.
* De gebruiker kan zijn/haar voorkeur aangeven per activiteit
* De gebruiker kan een groep aanmaken.
* De gebruiker kan een groep joinen.
* De gebruiker kan een activiteit aanmaken.
* De gebruiker kan een mogelijkheid toevoegen in het activiteiten scherm.

### Optional functions
* De gebruiker kan zich registreren
* De locatie van de activiteit is in te stellen met Google Maps.
* Er is een kalenderweergave aanwezig waarin de activiteiten geselecteerd kunnen worden.
* Bij een activiteit die heeft plaats gevonden kunnen foto’s worden toegevoegd.

## Visualisatie
### Activities / Methods
* **Activity: Login scherm**
In dit scherm kan de gebruiker inloggen. Gebruikersnaam en wachtwoord dienen hierbij te worden opgegeven.

![](https://raw.githubusercontent.com/ramonghub/Friendzone/master/pics/ActivityLogin.png)

* **Activity: Registreren (optioneel)**
De gebruiker kan zich registreren door middel van een registratiescherm. Gebruikersnaam, wachtwoord en controle wachtwoord dienen hier te worden ingevoerd. Wegens tijdnood kan het zijn dat deze functionaliteit achter wegen wordt gelaten.

* **Activity: Me**
Deze pagina wordt geopend wanneer de gebruiker is ingelogd. Op deze pagina wordt een weergave getoond van de activiteiten waaraan de gebruiker deelneemt. De activiteiten worden als lijst weergegeven, echter zou het mooier zijn dat het als kalender wordt weergegeven. Op dit moment is het echter nog niet duidelijk of dit haalbaar is.

![](https://raw.githubusercontent.com/ramonghub/Friendzone/master/pics/ActivityMe.png)

* **Activity: Group**
De gebruiker kan hier een overzicht zien van de activiteiten per groep. Door middel van een (dropdown)menu kan de groep geselecteerd worden. De activiteiten van de groep worden dan weergegeven, met bijbehorende informatie. Het betreft hier de informatie: hoogst scorende activiteit, datum. Er kan hier worden aangegeven of je aanwezig bent of niet.

![](https://raw.githubusercontent.com/ramonghub/Friendzone/master/pics/ActivityGroup.png)

* **Activity: Add group**
De gebruiker is hier in staat om een groep toe te voegen, met benaming en leden. Mogelijk wordt dit gedeelte afgehandeld door parse.com. 

* **Activity: Add activity**
De gebruiker kan een activiteit toevoegen. Mogelijk wordt dit gedeelte afgehandeld door parse.com. 

* **Activity: Activity**
Wanneer een activiteit wordt aangeklikt worden de details getoond. In dit scherm kan er worden aangegeven welke activiteit de gebruiker wel of niet wil doen. De activiteit met de meeste stemmen komt bovenaan te staan. Dit is dan de activiteit die de groep gaat doen.

![](https://raw.githubusercontent.com/ramonghub/Friendzone/master/pics/ActivityActivity.png)

## Code
### Classes
Om de applicatie volledig werkend te krijgen zijn er meerdere classes benodigd. De volgende classes worden hoogstwaarschijnlijk geïmplementeerd. Per class staat beschreven wat de class afhandelt en waarvoor de class in het leven is geroepen. 

* **ParseData:**  De data van de database wordt hier opgehaald.
* **SingleList:**  De opmaak van de listview wordt hier bepaald.
* **..**

### Data sets & API’s
Voor deze app zij geen externe data sets benodigd. Om het gebruik van een online database mogelijk te maken wordt gebruik gemaakt van parse.com. Deze API wordt gebruikt voor het afhandelen van de gebruikersaccounts en de gegevens van de activiteiten. Een mogelijke andere implementatie van een API is de API van Google Maps. Google Maps kan worden gebruikt om de locatie van de activiteit aan te geven.

### Database
In de parse database zijn er verschillende gegevens aanwezig. De structuur van de database is nog niet helemaal duidelijk. De volgende gegevens zijn in ieder geval aanwezig in de database:
- Aanwezig (String: Ja/Nee)
- Tijd (Time)
- Datum (Date)
- Option (String)
- Groep (String)
- Groepsleden (String)
- Stemmen (Int)
- Favorite (Int)
- Best (String)

## Overige
### Planning
De applicatie zal gebouwd worden in chronologische volgorde. Dat wil zegge dat ik zal beginnen met het inlogscherm. Vervolgens word de activity die de persoonlijke activiteiten weergeeft gemaakt. Daarna de activity die de groepen weergeeft. En als laatste de geselecteerde activiteit-pagina met de geselecteerde activiteit en de bijbehorende mogelijkheden. Aan de hand van de kennis die ik heb opgedaan tijdens het traject word er, wanneer er nog tijd over is, bekeken welke functionaliteiten er nog geïmplementeerd kunnen worden. 

### Verwachte problemen
Omdat ik geen kennis heb over het toepassen van de plugins van parse.com zou ik hier obstakels kunnen tegen komen. Eventuele problemen zou ik kunnen oplossen door kennis in te winnen bij de website of hulp kunnen vragen aan een van de begeleiders. 

### Vergelijkbare apps
Er zijn verschillende vergelijkbare apps beschikbaar in de Play Store. De applicatie van datumprikker is echter de meest gedownloade. datumprikker.nl is een populaire website die veel wordt gebruikt om met anderen een geschikte datum te vinden. De applicatie van datumprikker.nl doet nagenoeg het zelfde als de website. De datumprikker.nl app is uitgebreider dan de applicatie die gemaakt gaat worden. Veel van de functionaliteiten van datumprikker.nl worden weg gelaten.