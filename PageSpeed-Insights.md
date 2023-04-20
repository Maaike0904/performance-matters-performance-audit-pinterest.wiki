## Pinterest
Ik heb de website van [Pinterest](https://www.pinterest.ca/) getest.

Pinterest is een visuele zoekmachine voor het vinden van ideeën zoals recepten, huis en stijl inspiratie en meer.

Met miljarden pins op Pinterest is er altijd wel iets waarmee je inspiratie kunt opdoen. Pins die je leuk vindt, kun je op je verschillende borden bewaren zodat je alles gemakkelijk kunt terugvinden. Je kunt ook zelf pins maken om je ideeën met andere mensen op Pinterest te delen.

## Algemene bevindingen
Bekijk _[hier](https://pagespeed.web.dev/analysis/https-www-pinterest-ca/hhy52z1s0v?form_factor=mobile)_ zelf alle testresultaten van PageSpeed Insights van de mobiele website.

<img width="1036" alt="Scherm­afbeelding 2023-04-19 om 13 27 39" src="https://user-images.githubusercontent.com/112861144/233061496-fe585393-9554-40c0-87fd-b3b49bf1edba.png">
<img width="950" alt="Scherm­afbeelding 2023-04-19 om 13 28 04" src="https://user-images.githubusercontent.com/112861144/233061515-18814794-14ef-4b55-bd9a-aac9073c2abb.png">

Bekijk _[hier](https://pagespeed.web.dev/analysis/https-www-pinterest-ca/hhy52z1s0v?form_factor=desktop)_ zelf alle testresultaten van PageSpeed Insights van de desktop.

<img width="1025" alt="Scherm­afbeelding 2023-04-19 om 13 35 42" src="https://user-images.githubusercontent.com/112861144/233063285-6418ac80-572f-4d28-990e-db6fa0c2a0a1.png">
<img width="953" alt="Scherm­afbeelding 2023-04-19 om 13 35 51" src="https://user-images.githubusercontent.com/112861144/233063293-95f2104f-c4b1-45fc-8dbd-cbdc9d946c32.png">

## Statistieken
**Mobiel**
<img width="954" alt="Scherm­afbeelding 2023-04-19 om 13 40 35" src="https://user-images.githubusercontent.com/112861144/233064138-12850227-3ffd-4379-8547-90301b340e61.png">
**Desktop**
<img width="954" alt="Scherm­afbeelding 2023-04-19 om 13 36 45" src="https://user-images.githubusercontent.com/112861144/233063298-b6e71664-41ec-42ec-b207-e82ee98c5235.png">

## Aanbevelingen
**Mobiel**
<img width="955" alt="Scherm­afbeelding 2023-04-19 om 13 40 46" src="https://user-images.githubusercontent.com/112861144/233064144-28e6c19d-d190-4118-849c-4eeb9473c4a9.png">
**Desktop**
<img width="952" alt="Scherm­afbeelding 2023-04-19 om 13 37 04" src="https://user-images.githubusercontent.com/112861144/233063302-97f3dc86-686c-44b2-8ae1-c50f27048b07.png">

## Diagnostische gegevens
**Mobiel**
<img width="956" alt="Scherm­afbeelding 2023-04-19 om 13 41 00" src="https://user-images.githubusercontent.com/112861144/233064147-c36df9f7-6794-4f6d-b314-8cd6984841db.png">
**Desktop**
<img width="956" alt="Scherm­afbeelding 2023-04-19 om 13 37 14" src="https://user-images.githubusercontent.com/112861144/233063307-779553c4-7aef-413b-8e1d-434361e7aa2f.png">

***

### Largest Contentful Paint (LCP)
**Mobiel**
<br><img width="324" alt="Scherm­afbeelding 2023-04-20 om 22 14 52" src="https://user-images.githubusercontent.com/112861144/233478082-e7d7eb30-340c-4da0-8ff8-44ef0b8e49f8.png">
<br>**Desktop**
<br><img width="324" alt="Scherm­afbeelding 2023-04-20 om 22 15 05" src="https://user-images.githubusercontent.com/112861144/233478104-19e20cfe-7f02-4d29-a693-a2aeeb30ce75.png">

Largest Contentful Paint (LCP) meet de laadsnelheid. Het markeert het punt in de tijdlijn van het laden van de pagina wanneer de hoofdinhoud van de pagina waarschijnlijk is geladen. Een snel LCP helpt de gebruiker gerust te stellen dat de pagina nuttig is.

De statistiek _**Largest Contentful Paint (LCP)**_ rapporteert de weergavetijd van de grootste afbeelding of het grootste tekstblok dat zichtbaar is in de viewport, ten opzichte van het moment waarop de pagina voor het eerst werd geladen.

De LCP scoort op mobiel 5,7s (rood). Dit moet dus echt worden verbeterd. De desktop scoort 3,6s (oranje). Het zou mooi zijn als dit ook verbeterd word. Dit kan worden verbeterd door niet gebruikte Javascript te beperken. Het laden van scripts moeten ook worden uitgesteld totdat ze nodig zijn, zodat er minder bytes worden verbruikt door netwerkactiviteit. 

Als er niet aan de serverzijde wordt gerenderd, kun je je [JavaScript-bundels splitsen](https://web.dev/code-splitting-suspense/?utm_source=lighthouse&utm_medium=lr) met React.lazy(). In andere gevallen kun je de code splitsen via een externe bibliotheek, zoals [loadable-components](https://www.smooth-code.com/open-source/loadable-components/docs/getting-started/).
(Hier heb ik me nog niet in verdiept)

Als het LCP-element dynamisch wordt toegevoegd aan de pagina, moet je de afbeelding vooraf laden om LCP te optimaliseren.

***

### Cumulative Layout Shift (CLS)
**Mobiel**
<br><img width="314" alt="Scherm­afbeelding 2023-04-20 om 22 16 22" src="https://user-images.githubusercontent.com/112861144/233478288-37353bd3-1c40-4ab0-b7c5-1ef3111e6309.png">
<br>**Desktop**
<br><img width="312" alt="Scherm­afbeelding 2023-04-20 om 22 16 31" src="https://user-images.githubusercontent.com/112861144/233478312-caa2c03d-512c-4292-814b-6fb0b790da2b.png">

De Cumulative Layout Shift is een metric die Google gebruikt om in te zien hoe visueel stabiel de pagina's op jouw website zijn. Er wordt hierbij gekeken naar onverwacht verschuivende elementen die de layout van de pagina veranderen. De CLS scoort op de desktop 0,08. Dit valt binnen het groene vak, en is dus goed genoeg om het zo te laten. Op de mobiel scoort de CLS 0,11. Dit valt binnen de oranje categorie en is daarbij nog niet goed op orde. 
* Animaties die niet samengesteld zijn, kunnen langzaam zijn en ertoe leiden dat de CLS toeneemt. Het is ook belangrijk om grote indelingsverschuivingen te vermijden. Deze DOM-elementen dragen het meeste bij aan de CLS van de pagina. Op deze pagina zijn er 2 elementen gevonden die daar voor zorgen.

***

### First Contentful Paint (FCP)
**Mobiel**
<br><img width="321" alt="Scherm­afbeelding 2023-04-20 om 22 17 27" src="https://user-images.githubusercontent.com/112861144/233478542-74d89601-9c36-4658-a7dd-1fb5d08797d6.png">
<br>**Desktop**
<br><img width="323" alt="Scherm­afbeelding 2023-04-20 om 22 17 34" src="https://user-images.githubusercontent.com/112861144/233478590-ad01bf5f-dfc3-473b-b890-3b22de39d964.png">

De First Contentful Paint (FCP) meet de tijd vanaf het moment dat de pagina begint te laden tot het moment waarop een deel van de inhoud van de pagina op het scherm wordt weergegeven. De FCP scoort op desktop 2,2s (oranje) en op de mobiel 3,5 (rood). Er moet hier dus duidelijk veel verbeteren. Dit kun je verbeteren door ervoor te zorgen dat tekst zichtbaar blijft tijdens het laden van weblettertypen. 
* Met de css-functie [`font-display`](https://developer.chrome.com/docs/lighthouse/performance/font-display/?utm_source=lighthouse&utm_medium=lr) kun je ervoor zorgen dat tekst zichtbaar is voor gebruikers terwijl weblettertypen worden geladen. 
* Je kunt het ook verbeteren door het doorlinken van kritieke [verzoeken te voorkomen](https://developer.chrome.com/docs/lighthouse/performance/critical-request-chains/?utm_source=lighthouse&utm_medium=lr). Overweeg de lengte van ketens te verkleinen, de downloadgrootte van bronnen te beperken of het downloaden van onnodige bronnen uit te stellen om de laadtijd van de pagina te verbeteren.

***

### Speed Index (SI)
**Mobiel**
<br><img width="136" alt="Scherm­afbeelding 2023-04-20 om 22 19 06" src="https://user-images.githubusercontent.com/112861144/233478793-1e507573-f1ec-4b02-8732-539f0eab3905.png">
<br>**Desktop**
<br><img width="133" alt="Scherm­afbeelding 2023-04-20 om 22 19 14" src="https://user-images.githubusercontent.com/112861144/233478806-38b73459-6722-41bf-8a0a-c2d7c328965f.png">

Dit meet hoe lang het duurt voordat de gebruiker content te zien krijgt op de website. Speed Index is afhankelijk van de grootte van de viewport en wordt vaak uitgedrukt in milliseconden: hoe minder tijd, hoe beter de score. De speed index is op de desktop 3,4 s (rood). Op de mobiel is dat 12,2 s (rood). Dit is erg slecht! 
* Met de css-functie `[font-display](https://developer.chrome.com/docs/lighthouse/performance/font-display/?utm_source=lighthouse&utm_medium=lr)` kun je ervoor zorgen dat tekst zichtbaar is voor gebruikers terwijl weblettertypen worden geladen. Dit kan zorgen voor een betere laadsnelheid voor het laden van de content.

***

### Total Blocking Time (TBT)
**Mobiel**
<br><img width="181" alt="Scherm­afbeelding 2023-04-20 om 22 20 04" src="https://user-images.githubusercontent.com/112861144/233478981-346b5d8d-b328-4fb7-90ef-ef5326126caa.png">
<br>**Desktop**
<br><img width="182" alt="Scherm­afbeelding 2023-04-20 om 22 20 10" src="https://user-images.githubusercontent.com/112861144/233478999-3c163c52-e280-4f94-bcf4-dad957359ffe.png">

De Total Blocking Time is op de desktop 620 ms (rood), en op mobiel 2.540 ms (rood). Dit is erg hoog. Deze score kan verbeterd worden door:
* Javascript efficiënter te schrijven en onnodige Javascript weg te laten of te verwijderen.
* De impact van code van derden beperken. [Code van derden](https://web.dev/optimizing-content-efficiency-loading-third-party-javascript/) kan van grote invloed zijn op de laadprestaties. Beperk het aantal overbodige externe providers en probeer code van derden te laden nadat je primaire pagina is geladen.
* [Primaire threadbewerkingen](https://developer.chrome.com/docs/lighthouse/performance/mainthread-work-breakdown/?utm_source=lighthouse&utm_medium=lr) te minimaliseren. Overweeg de tijd te verminderen die aan het parseren, compileren en uitvoeren van JS wordt besteed. Het leveren van kleinere JS-payloads kan hierbij helpen. 

