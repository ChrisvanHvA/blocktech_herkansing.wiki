Op deze page van mijn wiki leg ik alle werkzaamheden uit die ik heb gedaan om mijn project weer nieuw leven te geven, en te zorgen dat hij dit keer voldoet aan alle eisen.

Ook heb ik extra functies toegepast om een betere ervaring te leveren. 

## Stap 1: Database opnieuw bouwen en deployen.

![image](https://github.com/ChrisvanHvA/blocktech_herkansing/assets/90341211/f95c2275-ac00-4ccb-8118-6012f8c39230)

Om te zorgen dat het project weer soepel zou werken, moet het gekoppeld zijn aan een werkende database, vorige keer hadden we er een van MongoDB gebruikt, en met dezelfde structuur ben ik deze weer gaan opzetten.

### Functionaliteiten - MongoDB

![image](https://github.com/ChrisvanHvA/blocktech_herkansing/assets/90341211/0a0c4563-bbb5-45ec-9571-da8bf038591b)

De database slaat de gegevens van een persoon op in documents, waar bepaalde gegevens in opgeslagen kunnen worden, voor veiligheid is de passsword ook hier encrypted. de interessantste gegevens die hier opgeslagen in zitten zijn: 
* Interesses
* De personen die je liked (zodat de applicatie weet wie er gematched moeten worden)
* De personen die je disliked (zodat je deze niet meer ziet)
* De personen waarme je een match hebt.

Om de database te koppelen moet je de mongoDB link hebben, deze is opgeslagen in de environment zodat niemand er zomaar bij kan.

### Functionaliteiten - Railway

![image](https://github.com/ChrisvanHvA/blocktech_herkansing/assets/90341211/ac4203fa-0934-4ddc-bf45-117917f4df56)

Het deployen op railway was eerst een beetje frusterend door een error message die ik bleef krijgen, 

![image](https://github.com/ChrisvanHvA/blocktech_herkansing/assets/90341211/dd8b6f93-53b5-4c84-b836-a6888b77cb19)

Na wat onderzoek kwam ik tot de conclusie dat er nog wat oude get requests in zaten die de railway server deden crashen.

![image](https://github.com/ChrisvanHvA/blocktech_herkansing/assets/90341211/769f41c1-a2cd-4122-8591-6e77cb990b5c)

Na het opschonen was het opgelost en stond de applicatie weer gedeployed!

## Stap 2 - Functionaliteiten fixen

Er waren nog een paar functies die niet werkte en een paar foutjes die in het project waren gebleven.

Hier is een klein lijstje:

* Op de matches pagina werkte de "remove match" knop niet, hier is een functie voor geschreven.
* Op de profile page stonden er een paar incorrecte texten, ook waren de gegevens voor leeftijd en lengte invullen een beetje raar, hier is een nieuwe input, tekst en styling toegepast.
* De achtergrond op bepaalde schermen zoals de inlog was verdwenen, die is weer toegevoegd.
* Er was niks om mensen te stoppen om de app op mobile te openen, wanneer deze niet geoptimaliseerd is voor mobiele schermen, nu komt er een error wanneer je dit probeert.

Ook zijn er extra's toegevoegd, zoals:

* Reversible profielkaarten, met leuke speelkaart achterkantjes!
* Styling voor bepaalde knoppen, extra hoverstates voor verduidelijking, en animaties op bepaalde iconen.
* Styling op de email-form wanneer je iemand wilt reporten.
* Een nieuwe pagina! de lovemeter:  [lovemeter documentatie](https://github.com/ChrisvanHvA/blocktech_herkansing/wiki/API-%E2%80%90Lovechecker)
* Browser Api: Fullscreen mode: [Fullscreen documentatie](https://github.com/ChrisvanHvA/blocktech_herkansing/wiki/Browser-API)


