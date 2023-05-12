
# ℂ𝕙𝕖𝕒𝕡𝕥𝕚𝕔𝕜𝕖𝕥𝕤

Ik heb de website van [Cheaptickets](https://www.cheaptickets.nl/) getest.

Vind goedkope vluchten en bespaar geld op vliegtickets naar elke bestemming in de wereld op Cheaptickets.nl . Of je nu al weet waar en wanneer je wilt reizen...


***

#### DESKTOP
<img width="800" alt="Screenshot 2023-05-12 at 15 35 59" src="https://github.com/Marwaxhello/performance-matters-performance-audit/assets/112861555/1350b4a2-0441-4db0-9ba8-1751d678a042">

#### MOBILE
<img width="800" alt="Screenshot 2023-05-12 at 15 37 03" src="https://github.com/Marwaxhello/performance-matters-performance-audit/assets/112861555/eb241a28-9d2f-425d-8b4b-0ab45cb241fe">


LINK NAAR RESULTAAT PAGESPEED:
https://pagespeed.web.dev/analysis/https-www-cheaptickets-nl/aiopm3t9az?form_factor=desktop

***

####  METRICS MOBILE
<img width="800" alt="Screenshot 2023-05-12 at 15 44 03" src="https://github.com/Marwaxhello/performance-matters-performance-audit/assets/112861555/f35725f5-7a12-470b-8b32-29f3926bfaa7">

####  OPPORTUNITIES MOBILE

<img width="800" alt="Screenshot 2023-05-12 at 15 47 09" src="https://github.com/Marwaxhello/performance-matters-performance-audit/assets/112861555/4847387b-7e44-43a6-9563-5a6d60504208">

####  DIAGNOSTIC MOBILE

<img width="800" alt="Screenshot 2023-05-12 at 15 47 33" src="https://github.com/Marwaxhello/performance-matters-performance-audit/assets/112861555/0a1afcbd-6020-44a7-bf82-3d06ac3191b7">

####  METRICS DESKTOP
<img width="800" alt="Screenshot 2023-05-12 at 15 45 11" src="https://github.com/Marwaxhello/performance-matters-performance-audit/assets/112861555/dcfaf46c-43a7-49e7-bfaa-84292cb152bf">

####  DIAGNOSTIC DESKTOP

<img width="1091" alt="Screenshot 2023-05-12 at 15 52 07" src="https://github.com/Marwaxhello/performance-matters-performance-audit/assets/112861555/be2c5c7c-fc8d-4099-953c-f0e6019f9755">


***

### Largest Contentful Paint (LCP)

Largest Contentful Paint (LCP) meet de laadsnelheid. Het markeert het punt in de tijdlijn van het laden van de pagina wanneer de hoofdinhoud van de pagina waarschijnlijk is geladen. Een snelle LCP helpt de gebruiker gerust te stellen dat de pagina nuttig is.

De statistiek Largest Contentful Paint (LCP) rapporteert de weergavetijd van de grootste afbeelding of het grootste tekstblok dat zichtbaar is in de viewport, ten opzichte van het moment waarop de pagina voor het eerst werd geladen.

De LCP scoort op mobiel 2,2s (groen). Dit is dus goed. De desktop scoort 1,8s (groen). Ook goed.

Als er niet aan de serverzijde wordt gerenderd, kun je je [JavaScript-bundels splitsen](https://web.dev/code-splitting-suspense/?utm_source=lighthouse&utm_medium=lr) met React.lazy(). In andere gevallen kun je de code splitsen via een externe bibliotheek, zoals [loadable-components](https://www.smooth-code.com/open-source/loadable-components/docs/getting-started/). (Hier heb ik me nog niet in verdiept)

Als het LCP-element dynamisch wordt toegevoegd aan de pagina, moet je de afbeelding vooraf laden om LCP te optimaliseren.

### Cumulative Layout Shift (CLS)

De Cumulative Layout Shift is een metric die Google gebruikt om in te zien hoe visueel stabiel de pagina's op jouw website zijn. Er wordt hierbij gekeken naar onverwacht verschuivende elementen die de layout van de pagina veranderen. 

De CLS scoort op de desktop 0,04. Dit valt binnen het groene vak, en is dus goed genoeg om het zo te laten. Op de mobiel scoort de CLS 0,13. Dit valt binnen de oranje categorie en is daarbij nog niet goed op orde.

Animaties die niet samengesteld zijn, kunnen langzaam zijn en ertoe leiden dat de CLS toeneemt. Het is ook belangrijk om grote indelingsverschuivingen te vermijden. Deze DOM-elementen dragen het meeste bij aan de CLS van de pagina.

### First Contentful Paint (FCP)

De First Contentful Paint (FCP) meet de tijd vanaf het moment dat de pagina begint te laden tot het moment waarop een deel van de inhoud van de pagina op het scherm wordt weergegeven.

De FCP scoort op desktop 1,5s (groen) en op de mobiel 1,7 (groen). Dit kan zo blijven. Als dit niet voldoende was zou je dit kunnnen verbeteren door ervoor te zorgen dat tekst zichtbaar blijft tijdens het laden van weblettertypen.


* Met de css-functie [font-display](https://developer.chrome.com/docs/lighthouse/performance/font-display/?utm_source=lighthouse&utm_medium=lr) kun je ervoor zorgen dat tekst zichtbaar is voor gebruikers terwijl weblettertypen worden geladen.

* Je kunt het ook verbeteren door het doorlinken van kritieke [verzoeken te voorkomen](https://developer.chrome.com/docs/lighthouse/performance/critical-request-chains/?utm_source=lighthouse&utm_medium=lr). Overweeg de lengte van ketens te verkleinen, de downloadgrootte van bronnen te beperken of het downloaden van onnodige bronnen uit te stellen om de laadtijd van de pagina te verbeteren.

***

### Speed Index (SI)

#### MOBILE
<img width="351" alt="Screenshot 2023-05-12 at 16 15 12" src="https://github.com/Marwaxhello/performance-matters-performance-audit/assets/112861555/9b6c7a3c-a391-4fca-bb1c-f33b8034b9af">

#### DESKTOP
<img width="351" alt="Screenshot 2023-05-12 at 16 15 34" src="https://github.com/Marwaxhello/performance-matters-performance-audit/assets/112861555/2f6d0556-d4f1-4079-b61e-fac05859d542">

Dit meet hoe lang het duurt voordat de gebruiker inhoud te zien krijgt op de website. Speed Index is afhankelijk van de grootte van de viewport en wordt vaak uitgedrukt in milliseconden: hoe minder tijd, hoe beter de score. De speed index is op de desktop 3,3s (rood). Op de mobiel is dat 5,8s (rood). Dit is slecht!

Met de css-functie [font-display](https://developer.chrome.com/docs/lighthouse/performance/font-display/?utm_source=lighthouse&utm_medium=lr) kun je ervoor zorgen dat tekst zichtbaar is voor gebruikers terwijl weblettertypen worden geladen. Dit kan zorgen voor een betere laadsnelheid voor het laden van de content.

### Total Blocking Time (TBT)

#### MOBILE
<img width="351" alt="Screenshot 2023-05-12 at 16 15 12" src="https://github.com/Marwaxhello/performance-matters-performance-audit/assets/112861555/9b6c7a3c-a391-4fca-bb1c-f33b8034b9af">

#### DESKTOP
<img width="351" alt="Screenshot 2023-05-12 at 16 15 34" src="https://github.com/Marwaxhello/performance-matters-performance-audit/assets/112861555/2f6d0556-d4f1-4079-b61e-fac05859d542">

De Total Blocking Time is op de desktop 1,450ms (rood), en op mobiel 4.940ms (rood). Dit is erg hoog. Deze score kan verbeterd worden door:

* Javascript efficiënter te schrijven en onnodige Javascript weg te laten of te verwijderen.
* De impact van code van derden beperken. [Code van derden](https://web.dev/optimizing-content-efficiency-loading-third-party-javascript/) kan van grote invloed zijn op de laadprestaties. Beperk het aantal overbodige externe providers en probeer code van derden te laden nadat je primaire pagina is geladen.
* [Primaire threadbewerkingen](https://developer.chrome.com/docs/lighthouse/performance/mainthread-work-breakdown/?utm_source=lighthouse&utm_medium=lr) te minimaliseren. Overweeg de tijd te verminderen die aan het parseren, compileren en uitvoeren van JS wordt besteed. Het leveren van kleinere JS-payloads kan hierbij helpen.

