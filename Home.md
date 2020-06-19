Uitleg van het algoritme dat wij hebben gebruikt om te bepalen wanneer het spel afgelopen is.

1. je hebt een for-loop (zodat alle vijanden worden meegeteld). Daarin staat spelStatus, zodat de speler bij een bepaald level door bepaalde vijanden (van dat level) geraakt kan worden.
2. Om te detecteren dat de speler is geraakt door een vijand of het water/ijs, gebruikten wij collideRectRect van p5.collide2D.js. 
3. Erin staan de coördinaten, breedten en hoogtes van de vijand en de speler. Dat zorgt ervoor dat er iets gaat gebeuren, als die twee elkaar raken ---> de speler is geraakt door de vijand.
4. Voor de obstakels waarbij de speler af moet gaan (dus water of ijs) hebben we hetzelfde gedaan. Hierbij is spelStatus echter niet belangrijk, want voor elk level (behalve level 2) geldt dat obstakel 9 niet geraakt mag worden door de speler. 
6. In de if-statement staat "return true;". Waardoor je, als je geraakt wordt, ook afgaat.
7. In draw wordt een if-statement gebruikt waarin checkSpelerGeraakt wordt aangeroepen, als de speler is geraakt door een vijand. 
8. In die if-statement staat dat de spelstatus dan GAME OVER wordt. Dus als de speler een vijand of water raakt krijg je dit scherm te zien. Je kan, als je op replay klikt, opnieuw het level spelen,
9. Bij elk level is dit gedaan, omdat in elk level de vijanden en objecten anders staan.
10. Het spel kan ook nog voorbij zijn door het level te halen. Hiervoor hebben wij ook collideRectRect gebruikt, alleen bots je nu met een vlag en ga je naar het 'gewonnen' scherm. Als je nog niet alle schapen hebt opgepakt, ga je niet naar dit scherm.
