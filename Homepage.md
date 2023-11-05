## Analyseren

### Vraag
Mijn opdrachtgever wil dat ik de home pagina van haar website responsive maak voor mobiele apparaten.

### Probleem
Het responsive maken van deze pagina gaat moeilijk worden omdat de pagina bestaat uit ingewikkelde vormen, namelijk hexagons of zeshoeken.

<img src= "https://github.com/kosterm14/lose-your-head-the-client-case/assets/61830362/be08f447-4c7e-4e32-9526-ed2972ec2eb2" width= 50%>

Zoals hierboven te zien zitten deze hexagons in een 3 bij 9 grid om ze zo te positioneren. Om een mobiele versie te maken zou ik een nieuw grid moeten maken met behulp van media query's en deze hexagons hier in moeten zetten op de juiste posities.

## Ontwerpen
Ik begon door een schets te maken van hoe de hexagons eruit zouden zien op een mobiel. Dit grid heb ik 4 breed gemaakt in plaats van 9.

<img src= "https://github.com/kosterm14/lose-your-head-the-client-case/assets/61830362/fe481e9f-201e-47fb-87a5-6b2d8ccfeb81" width= 30%>

## Bouwen
Ik had meteen problemen met hoe het oude hexagon is opgesteld toen ik probeerde te kijken he het er nu uitzag op een mobiel formaat.

<img src= "https://github.com/kosterm14/lose-your-head-the-client-case/assets/61830362/19d6750f-a63a-440a-a0c9-aeb568761ebc" width= 30%>

Om een of andere reden bleef alles precies hetzelfde, alleen kleiner. Ook was het niet gecentreerd op de pagina.

Ik heb het gecentreerd gekregen door `display: flex` op de body te zetten als de pagina op mobiel formaat is. Dit deed ik met media query's.

```
@media (max-width: 31em) {
    body {
       display: flex;
    }
}
```
Ik heb ervoor gekozen alle elementen 1 voor 1 te positioneren om zo niet overloaded te worden door het grid. Ik heb alles eerst op `display: none` gezet en toonde steeds 1 voor 1 een element en ging zo te werk.

Ik heb het ontwerp uiteindelijk gerealiseerd door doormiddel van media query's het grid aan te passen. Hieronder is bijvoorbeeld de code van de blauwe hexagon

``` html
// Desktop
   .blue,
   .h3-blue {
        grid-column-start: 2;
        grid-column-end: 4;
        grid-row-start: 3;
   }

// Mobiel
@media (max-width: 31em) {
   .blue,
   .h3-blue {
      grid-column-start: 1;
      grid-column-end: 3;
      grid-row-start: 2;
    }
}
```

Zoals je ziet heb ik het in gridvakje 2 tot 4 gezet in de desktop versie.

<img src= "https://github.com/kosterm14/lose-your-head-the-client-case/assets/61830362/be08f447-4c7e-4e32-9526-ed2972ec2eb2" width= 30%>

Dit veranderd dan naar 1 tot 3 in de mobiele versie

<img src= "https://github.com/kosterm14/lose-your-head-the-client-case/assets/61830362/aca584be-f191-44c7-beac-d33f025f26ff" width= 30%>

Dit doe ik voor alle hexagons om ze zo te positioneren zoals het ontwerp.