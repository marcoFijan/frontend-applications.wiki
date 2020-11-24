In het college werd kort behandeld dat je je componenten kun indelen met atomic design. Ook Didier liet het zien wanneer we een svelte support gesprekje hadden. Ik vond dit een interessante manier om mijn structuur te creëren en ben ik me er meer in gaan verdiepen. 

## Gebaseerd op scheikunde
Zoals vroeger ook met scheikunde aangeleerd werd, bestaan materialen uit verschillende bouwblokken:
* **Atoms** de kleinste bouwblokken 
* **Molecules** groep van meerdere atoms 
* **Organisms** Verschillende molecules die samenwerken als 1 geheel

Componenten zou je ook op deze manier kunnen opsplitsen. 

## Atomic Design op componenten
Atomic design is dus gebaseerd op de scheikundige atomen, moleculen en organismes. Bij atomic design worden er 2 extra bouwblokken gemaakt om het 1 geheel te maken. In atomic design bestaan de verschillende bouwblokken uit:
* **Atoms** de kleinste bouwblokken, zoals headers, paragrafen en buttons
* **Molecules** groep van meerdere atoms, zoals een artikel 
* **Organisms** Verschillende molecules die samenwerken als 1 geheel, zoals een header, main en footer
* **Templates** Complete layout van de website zonder de data
* **Pages** De gegenereerde pagina's van de templates met de data.

[![afbeelding.png](https://i.postimg.cc/qBWJqS8N/afbeelding.png)](https://postimg.cc/23FRXH9Y)
[Bron afbeelding](https://atomicdesign.bradfrost.com/chapter-2/)

Het maken van atomic design componenten is iets meer werk, je moet immers veel verschillende componenten aanmaken. Maar uiteindelijk zorg je er voor dat veel van je code hergebruikt kan worden. Helemaal als je veel verschillende pagina's hebt.

## Voordelen
### Consistent 
Je componenten zijn consistent met elkaar. Het kan nooit voorkomen dat er bijvoorbeeld verschillende call-to-action buttons of artikelen zijn. Alle onderdelen, ofwel bouwblokken, van je applicatie zijn consistent

### Herbruikbaarheid
Een ander groot voordeel is dat veel van je code herbruikbaar is. Wanneer je 20 checkboxes moet aanmaken, hoef je niet 20 inputvelden en 20 labels aan te maken. Maar hoef je alleen 20 componenten aan te roepen die de labels en inputvelden al hebben. Dit zorgt uiteindelijk voor minder code en een betere herbruikbaarheid.

### Structuur
Door componenten op te delen in specifieke delen, zien je componenten er een stuk beter gestructureerd uit. Daarnaast zijn je componenten voor anderen ook beter te begrijpen.

## Nadelen
### Specifieke componenten
Specifieke componenten zijn lastiger te stylen. Zeker in svelte waar de styling al in het component zit, zorgt ervoor dat het lastig is om speciale stylingen toe te voegen. Zo kun je bijvoorbeeld een algemene h1 maken. Maar wanneer je een openingspagina hebt met een grote header, moet h1 anders gestyled worden dan bij een detailpagina. Dit zorgt ervoor dat er weer een extra specifieke component aangemaakt moet worden. Zelfs wanneer er maar 1 styling, zoals font-size, aangepast moet worden. 

### Onepagers en kleine websites
Voor onepagers en kleine websites is atomic design misschien niet heel geschikt. De herbruikbaarheid is erg verkleind doordat je veel componenten maar 1 keer gebruikt. Maar, je maakt je website wel meer 'futureproof'. Mochten er later toch nog nieuwe pagina's bij komen, is een atomic design setup erg handig om aan de slag te gaan.  