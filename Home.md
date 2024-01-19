# Software Design Project Wiki
## Project Overzicht
Dit software ontwerpproject was een gezamenlijke inspanning tussen Willem-Arie en Ricardo. Het project omvat de ontwikkeling van een systeem met behulp van microservices-architectuur, met de nadruk op het implementeren van ontwerppatronen om modulariteit, flexibiliteit en onderhoudbaarheid te verbeteren.

## Microservices Verdeling
De microservices in ons project zijn als volgt georganiseerd:

## Bijdragen van Willem-Arie:
### Builder Pattern
Verantwoordelijk voor het stapsgewijs construeren van complexe objecten.
### Strategy Pattern
Implementeert een familie van algoritmes en maakt ze onderling verwisselbaar.
### Proxy Pattern
Treedt op als een vervanger voor een ander object om toegang te controleren, aanvullende functionaliteit te bieden of als een tijdelijke aanduiding te dienen.
## Bijdragen van Ricardo:
### Singleton Pattern
Zorgt ervoor dat een klasse slechts één instantie heeft en biedt een wereldwijd toegangspunt ernaar.
### Observer Pattern 
Definieert een één-op-veel afhankelijkheid tussen objecten, zodat wanneer één object van toestand verandert, al zijn afhankelijken automatisch worden genotificeerd en bijgewerkt.
### Decorator Pattern 
Maakt het mogelijk gedrag aan een individueel object toe te voegen, statisch of dynamisch, zonder het gedrag van andere objecten van dezelfde klasse te beïnvloeden.
## Implementatie van Ontwerppatronen
### 1. Builder Pattern
Beschrijving:
Het Builder Pattern wordt geïmplementeerd in de "Builder Pattern Microservice", waar complexe objecten stap voor stap worden geconstrueerd. Dit patroon zorgt voor een duidelijke scheiding tussen de constructie van een object en de representatie ervan.

### 2. Strategy Pattern
Beschrijving:
De "Strategy Pattern Microservice" implementeert het Strategy Pattern, dat een familie van algoritmes definieert, elk algoritme inkapselt en ze onderling verwisselbaar maakt. Het stelt de client in staat het geschikte algoritme op runtime te kiezen.

### 3. Proxy Pattern
Beschrijving:
De "Proxy Pattern Microservice" fungeert als een vervanger voor een ander object en controleert de toegang ertoe. Dit patroon wordt gebruikt om een extra laag controle toe te voegen over de toegang tot het echte object.

### 4. Singleton Pattern
Beschrijving:
De "Singleton Pattern Microservice" zorgt ervoor dat een klasse slechts één instantie heeft en biedt een wereldwijd toegangspunt ernaar. Dit patroon wordt toegepast om de instantiatie van een klasse te controleren en te beperken tot één enkele instantie.

### 5. Observer Pattern
Beschrijving:
De "Observer Pattern Microservice" definieert een één-op-veel afhankelijkheid tussen objecten. Wanneer de toestand van één object verandert, worden al zijn afhankelijken automatisch genotificeerd en bijgewerkt. Dit patroon wordt toegepast om een robuust mechanisme voor gebeurtenishandling tot stand te brengen.

### 6. Decorator Pattern
Beschrijving:
De "Decorator Pattern Microservice" maakt het mogelijk gedrag aan een individueel object toe te voegen, statisch of dynamisch, zonder het gedrag van andere objecten van dezelfde klasse te beïnvloeden. Dit patroon wordt gebruikt om de functionaliteit van objecten op een flexibele en herbruikbare manier uit te breiden.

## Conclusie
De integratie van deze ontwerppatronen in onze microservices-architectuur verbetert de algehele structuur van het systeem, waarbij codeherbruik, onderhoudbaarheid en flexibiliteit worden bevorderd. De samenwerking tussen Willem-Arie en Ricardo heeft geresulteerd in een goed ontworpen en modulair systeem dat gebruikmaakt van de kracht van verschillende ontwerppatronen.