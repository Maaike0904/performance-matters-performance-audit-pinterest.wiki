# Mobiel
## Algemene bevindingen
Bekijk _[hier](https://pagespeed.web.dev/analysis/https-www-pinterest-ca/hhy52z1s0v?form_factor=mobile)_ zelf alle testresultaten van PageSpeed Insights van de mobiele website.

<img width="1036" alt="Scherm­afbeelding 2023-04-19 om 13 27 39" src="https://user-images.githubusercontent.com/112861144/233061496-fe585393-9554-40c0-87fd-b3b49bf1edba.png">
<img width="950" alt="Scherm­afbeelding 2023-04-19 om 13 28 04" src="https://user-images.githubusercontent.com/112861144/233061515-18814794-14ef-4b55-bd9a-aac9073c2abb.png">

## Statistieken
<img width="954" alt="Scherm­afbeelding 2023-04-19 om 13 40 35" src="https://user-images.githubusercontent.com/112861144/233064138-12850227-3ffd-4379-8547-90301b340e61.png">

## Aanbevelingen
<img width="955" alt="Scherm­afbeelding 2023-04-19 om 13 40 46" src="https://user-images.githubusercontent.com/112861144/233064144-28e6c19d-d190-4118-849c-4eeb9473c4a9.png">

## Diagnostische gegevens
<img width="956" alt="Scherm­afbeelding 2023-04-19 om 13 41 00" src="https://user-images.githubusercontent.com/112861144/233064147-c36df9f7-6794-4f6d-b314-8cd6984841db.png">

### Largest Contentful Paint (LCP)
Largest Contentful Paint (LCP) meet de laadsnelheid. Het markeert het punt in de tijdlijn van het laden van de pagina wanneer de hoofdinhoud van de pagina waarschijnlijk is geladen. Een snel LCP helpt de gebruiker gerust te stellen dat de pagina nuttig is.

De statistiek Largest Contentful Paint (LCP) rapporteert de weergavetijd van de grootste afbeelding of het grootste tekstblok dat zichtbaar is in de viewport, ten opzichte van het moment waarop de pagina voor het eerst werd geladen.

De LCP scoort 5,7s (rood). Dit moet dus echt worden verbeterd. Dit kan worden verbeterd door niet gebruikte Javascript te beperken. Het laden van scripts moeten ook worden uitgesteld totdat ze nodig zijn, zodat er minder bytes worden verbruikt door netwerkactiviteit. 

Als er niet aan de serverzijde wordt gerenderd, kun je je [JavaScript-bundels splitsen](https://web.dev/code-splitting-suspense/?utm_source=lighthouse&utm_medium=lr) met React.lazy(). In andere gevallen kun je de code splitsen via een externe bibliotheek, zoals [loadable-components](https://www.smooth-code.com/open-source/loadable-components/docs/getting-started/).
(Hier heb ik me nog niet in verdiept)

Als het LCP-element dynamisch wordt toegevoegd aan de pagina, moet je de afbeelding vooraf laden om LCP te optimaliseren.

***

