# Logimax – Warehouse Data Visualization

## Projectbeschrijving

Logimax is een full-stack webapplicatie die werd ontwikkeld als groepsproject door een team van vier studenten. De applicatie biedt gebruikers inzicht in magazijngegevens via interactieve dashboards, grafieken en dynamische tabellen.

Het project werd gebouwd met **Express.js** en **MongoDB**, met een sterke focus op datavisualisatie en gebruiksvriendelijkheid. De magazijngegevens worden opgehaald via een API die door de docent ter beschikking werd gesteld.

Tijdens de ontwikkeling werd gewerkt volgens de principes van **Agile en Scrum**. Elk teamlid heeft gedurende het project zowel de rol van Scrum Master als Product Owner opgenomen.

## Functionaliteiten

- **Gebruikersauthenticatie:** gebruikers moeten inloggen voordat ze toegang krijgen tot de applicatie.
- **Rolgebaseerde toegangscontrole:** CEO's kunnen gegevens van alle magazijnen raadplegen, terwijl teamleaders uitsluitend toegang hebben tot hun eigen magazijn.
- **Datavisualisatie:** interactieve grafieken en dashboards met [Vega-Lite](https://vega.github.io/vega-lite/).
- **Dynamische tabellen:** magazijngegevens sorteren en filteren met [Grid.js](https://gridjs.io/).
- **API-integratie:** magazijngegevens importeren via een API die door de docent werd opgezet.
- **Historische testdata:** vooraf bepaalde datumbereiken waarvoor testgegevens beschikbaar zijn.

## Technologieën

- **Backend:** Node.js, Express.js
- **Database:** MongoDB
- **Datavisualisatie:** Vega-Lite
- **Dynamische tabellen:** Grid.js
- **Hosting:** Render
- **Methodologie:** Agile & Scrum

## Online demo

De applicatie is beschikbaar via Render:

**[Open Logimax](https://logimax.onrender.com/)**

> **Opmerking:** het kan even duren voordat de applicatie beschikbaar is wanneer de gehoste service opnieuw moet opstarten.

## Demoaccounts

De onderstaande accounts zijn bedoeld om de applicatie te demonstreren.

### CEO

Een CEO kan de gegevens van alle magazijnen raadplegen.

- **Gebruikersnaam:** `admin@logimax.com`
- **Wachtwoord:** `admin`

### Teamleader

Een teamleader kan uitsluitend de gegevens bekijken van het magazijn waaraan die is toegewezen.

- **Gebruikersnaam:** `teamleader@logimax.com`
- **Wachtwoord:** `teamleader`

> **Beveiligingswaarschuwing:** deze inloggegevens zijn uitsluitend bedoeld voor demonstratiedoeleinden. Gebruik ze niet voor productieomgevingen of accounts die toegang geven tot gevoelige gegevens. Controleer vóór publicatie of de demoaccounts actief zijn op de live applicatie. Gebruik bij voorkeur afzonderlijke demoaccounts met beperkte rechten en wijzig of deactiveer standaardwachtwoorden wanneer dat nodig is.

## Beschikbare testgegevens

De applicatie ondersteunt vooraf bepaalde datumbereiken waarvoor historische testgegevens beschikbaar zijn, waaronder:

- **24 november 2024 – 30 november 2024**
- **1 december 2024 – 3 december 2024**

Selecteer een ondersteund datumbereik om de bijbehorende magazijngegevens te raadplegen en te visualiseren.

## Projectdoel

Het doel van Logimax is om magazijngegevens op een overzichtelijke en toegankelijke manier te presenteren. Met interactieve visualisaties, dynamische tabellen en rolgebaseerde toegang krijgen gebruikers inzicht in de gegevens die relevant zijn voor hun verantwoordelijkheden.

Het project bood daarnaast de mogelijkheid om praktische ervaring op te doen met:

- Full-stack webontwikkeling
- Database-integratie met MongoDB
- API-integratie en gegevensverwerking
- Datavisualisatie met Vega-Lite
- Dynamische tabellen met Grid.js
- Agile samenwerking en Scrum

## Opmerking over beveiliging

Deze applicatie werd ontwikkeld in het kader van een studentenproject. De online demo is bedoeld om de functionaliteiten te demonstreren en mag niet zonder aanvullende beveiligingsmaatregelen als productieapplicatie worden beschouwd.