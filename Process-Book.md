_Name: Ramon Geessink_
_Student-number: 10794913_
_Date: 29-1-2015_

## Process Book: Friendzone

### Kort samengevat:
Friendzone is een app die de gebruiker in staat stelt om met een bepaalde (groep) lid te worden. Samen met de andere leden van de groep kan er een bepaalde activiteit worden gekozen. Iemand maakt een bepaalde activiteit aan en binnen deze activiteit zijn een aantal opties te kiezen. Op deze opties kan men stemmen. Er kan bijvoorbeeld worden gestemd naar welke film de groep gaat.

### Look
Hieronder worden alle activities besproken..

##### LoginActivity
Deze activity laat de user inloggen. Dit kan doormiddel van het invoeren van zijn/haar username en bijbehorende wachtwoord. Ook kan de user op de button ‘registreren klikken en wordt verwezen naar SignUpActivity.

![](https://github.com/ramonghub/Friendzone/blob/master/doc/2015-01-29%2020.46.24.png)

##### SignUpActivity

De gebruiker kan zich registreren door middel van een registratiescherm. Gebruikersnaam, wachtwoord en controle wachtwoord dienen hier te worden ingevoerd.

##### GroupActivity

In dit scherm worden groepen van waarvan de user lid is weergegeven in een listview. Verder gebeurt er in dit scherm niks. Wel is er in de ActionBar de mogelijkheid om naar NewAddGroupActivity te gaan.

![](https://github.com/ramonghub/Friendzone/blob/master/doc/2015-01-29%2020.39.25.png)

##### MainActivity
Deze pagina wordt geopend wanneer de gebruiker is ingelogd. Op deze pagina wordt een weergave getoond van de activiteiten waaraan de gebruiker deelneemt. De activiteiten worden als lijst weergegeven.

![](https://github.com/ramonghub/Friendzone/blob/master/doc/2015-01-29%2020.39.36.png)

##### SelectedActivity

Wanneer een activiteit wordt aangeklikt worden de details getoond. In dit scherm kan er worden aangegeven welke activiteit de gebruiker wel of niet wil doen. De activiteit met de meeste stemmen komt bovenaan te staan. Dit is dan de activiteit die de groep gaat doen.

![](https://github.com/ramonghub/Friendzone/blob/master/doc/2015-01-29%2020.39.55.png)

##### AddGroupActivity

In dit scherm kan de gebruiker een groep joinen, oftewel lid worden van een reeds aangemaakte groep. Ook kan de gebruiker middels de ActionBar naar NewAddGroupActivity worden verwezen.

##### NewAddGroupActivity

In dit scherm kan de gebruiker een nieuwe groep aanmaken. Tegelijkertijd kan hij/zij dan gebruikers toevoegen door deze te selecteren. 

![](https://github.com/ramonghub/Friendzone/blob/master/doc/2015-01-29%2020.40.15.png)

##### AddActivity
De gebruiker kan hier een activiteit toevoegen. Hij/zij dient een naam in te voeren en een groep te selecteren.

![](https://github.com/ramonghub/Friendzone/blob/master/doc/2015-01-29%2020.39.48.png)

### MVP & NTH
##### Minimum Viable Product
* Gebruiker kan inloggen met eigen account
* Per groep kan worden gezien welke activiteiten er zijn gepland
* De gebruiker kan aanwezig en afwezig zetten.
* De gebruiker kan zijn/haar voorkeur aangeven per activiteit
* De gebruiker kan een groep aanmaken.
* De gebruiker kan een groep joinen.
* De gebruiker kan een activiteit aanmaken.
* De gebruiker kan een mogelijkheid toevoegen in het activiteiten scherm.

##### Nice To Have Features
* De gebruiker kan zich registreren
* De locatie van de activiteit is in te stellen met Google Maps.
* Er is een kalenderweergave aanwezig waarin de activiteiten geselecteerd kunnen worden.
* Bij een activiteit die heeft plaats gevonden kunnen foto’s worden toegevoegd.

### Keuzes, keuzes, keuzes
Het koste mij veel tijd om tot het Minimum Viable Product te komen. Tot op de laatste dag (donderdag) ben ik nog bezig geweest met het implementeren van de functionaliteiten. Gelukkig heb ik mijn MVP wel af kunnen krijgen. Ik heb in het proces weinig bijzondere keuzes moeten maken, mede doordat ik niet de tijd overhad om ‘Nice to Have’ features in te bouwen. Echter heb ik wel een verandering doorgevoerd, namelijk het wijzigen van het scherm GroupActivity. Het was in eerste instantie de bedoeling dat de groep hier geselecteerd kon worden d.m.v. een dropdown menu. Echter is dit uiteindelijk een listview geworden. De activiteiten kunnen nu per groep worden weergegeven.

### Waar lagen de uitdagingen?
De grootste uitdaging dat het voornamelijk in het gebruik maken van Parse. In eerste instantie leek dit heel er makkelijk. Dat was het in het begin ook. Data ophalen was vrij makkelijk en ook het inlogscherm maken was niet heel erg moeilijk. Echter wanneer je data wou ophalen die te maken had met relaties dan was het een stuk moeilijker. Ik ben heel veel tijd kwijt geraakt met het uitzoeken hoe ik bepaalde informatie kon ophalen en hoe ik de database het beste in kon delen. In eerste instantie heb ik dit met Parse Relations gedaan, maar het bleek uiteindelijk makkelijker te zijn om met Arrays te werken. De documentatie van Parse bood in de meeste gevallen geen uitkomst en was vrij beperkt. Makkelijke dingen werden heel uitgebreid beschreven en moeilijke dingen heel beknopt.

### Database
In de parse database zijn er verschillende gegevens aanwezig. De structuur van de database is alsvolgt.
- **User**
- ID
- Username
- Password
- **Group**
- ID
- group_name
- members [array]
- **Activity**
- ID
- activity_name
- date
- group [array]
- **Option**
- ID
- option_name
- attending [array]