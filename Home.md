Uitleg van het algoritme dat wij hebben gebruikt om te bepalen wanneer het spel afgelopen is.

1. je hebt een for-loop met daarin een if(spelStatus === LEVEL1). En daarin staat nog een if-statement waar het algoritme instaat waarmee een speler af kan gaan.
2. Het algoritme wat wij hebben gebruikt is collideRectRect.
3. Erin staan de coördinaten, breedten en hoogtes van de vijand en de speler. Dat zorgt ervoor dat als die twee elkaar dus raken dat er iets gaat gebeuren.
4. Je kan bij onze game ook af gaan door water, daarvoor hebben wij ook een collideRectRect algoritme voor gebruikt.Dit algoritme staat hetzelfde if-statement me daartussen ||.
5. Ook bij dat algoritme staan de coördinaten, breedten en hoogtes van het object en speler erin. 
6. In de if-statement staat "return true;". Waardoor als je geraakt wordt ook afgaat.
7. In draw wordt een if-statement gebruikt die checkSpelerGeraakt oproept, en in die functie stond ons algoritme. 
8. In die if-statement staat dat de spelstatus dan GAME OVER wordt. Dus als de speler een vijand of water raakt krijg je het game over scherm te zien.
9. Elk level heeft een andere for-loop met al dat erin, omdat in elk level staan de vijanden en objecten anders.
10. Het spel kan ook nog voorbij zijn door het level te halen. Hiervoor hebben wij ook collideRectRect gebruikt, alleen  bost je nu met een vlag en ga je naar het 'gewonnen' scherm(daar hebben we geen constante van gemaakt want dat werkte onhandig. We hebben er een gewone functie van gemaakt. En i.p.v return true; staat er de functie volgende.). In de functie volgende staat het 'gewonnen' scherm.

