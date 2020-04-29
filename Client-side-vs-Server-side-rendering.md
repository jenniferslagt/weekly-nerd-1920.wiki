### Client-side vs Server-side rendering
Aangezien we tijdens deze minor veel bezig zijn geweest met Node.js, leek het mij interessant om meer informatie te weten te komen over server-side rendering en client-side rendering. Wat is dit? Wat zijn de verschillen? 

### Server-side rendering
Server-side rendering (SSR) is een manier om pagina's te renderen op de browser. Deze (meestgebruikte) manier om dynamische content te renderen, gaat alsvolgt:
1. De gebruiker stuur een request naar de website. Dit gaat meestal via de browser.
2. De server checkt de bron, compileert en bereid de HTML content voor.
3. Deze "gecompileerde" HTML wordt verzonden naar de browser van de client, zodat het gerenderd kan worden.
4. De browser download de HTML maakt de website zichtbaar voor de gebruiker.
5. De browser download tenslotte nog de JavaScript en voert deze uit, waardoor de pagina interactief wordt.

In dit proces wordt dus de dynamische content uitgevoerd in HTML, dit wordt vervolgens verstuurd naar de browser die op de server draait. Het nadeel is wel dat het langer kan duren voordat de pagina's is geladen (aangezien er dynamische content is). 


### Client-side rendering
Client-side rendering (CSR) benadert het laden van een pagina op de browser op een andere manier. Het wordt namelijk uitgevoerd via de client browser. Dit wordt voornamelijk uitgevoerd met JavaScript Frameworks en libraries (denk aan Node.js). Dit is het proces bij CSR:
1. De user verzendt een request naar een website. Dit gebeurt meestal via de browser.
2. In plaats van de server, wordt er een CDN (Content Delivery Network) gebruikt om statische (HTML / CSS) bestanden te versturen naar de user.
3. De browser download eerst de HTML, daarna de JavaScript.
4. Nadat de JavaScript is opgehaald, kan er een API request gedaan wordt om dynamische content op te halen en om dit vervolgens te renderen. 
5. Nadat de server een respond heeft gegeven, wordt de laatste content gerenderd door de DOM te gebruiken op de client browser.

Dit proces haalt dus data op en verwerkt dit op de client-side.

### CSR en SSR vergelijken
* Web page loading time: dit is de tijd tussen de request die verzonden is naar de server totdat het daadwerkelijk gerenderd wordt op de pagina. Als de pagina als eerst (first page load time) wordt geladen, is SSR sneller. Dit komt doordat bij CSR eerst all HTML, CSS en scripts geladen moet worden en vervolgens verwerkt moet worden naar content op de browser. Bij SSR krijgt de browser "pre-compiled HTML" met de gelinkte scripts. Bij de tweede keer (of vaker) is CSR sneller, aangezien alle bestanden al geladen zijn! 

* Caching: dit is een manier om data op te slaan, zodat de loading time korter wordt. SSR en CSR apps kunnen hier allebei gebruik van maken. Een voordeel bij CSR is dat deze altijd werken zonder het internet! Tenzij er natuurlijk gebruikt wordt gemaakt van een API. Zodra deze geladen is, hoeft er namelijk geen request meer gedaan worden! Bij SSR wordt er altijd een request gedaan. Hierdoor is de loading time ook langer bij de tweede keer dat je de pagina bezoekt vergeleken met CSR. Je kan wel data opslaan in een memory of disk cache waardoor de loading time korter wordt.

* SEO: het optimaliseren van je website voor een zoekmachine kan essentieel zijn. Denk bijvoorbeeld aan de metadata. Met CSR wordt de pagina content dynamisch gegenereerd door JavaScript te gebruiken. Dit betekent dat de metadata van de ene pagina tot de anderen afhankelijk is van de uitgevoerde JavaScript. Vroeger werd dit niet zo goed ondersteund, maar Google runt tegenwoordig wel JavaScript. Kortom: het kost extra inspanning om te metadata per pagina werkend te maken. Met SSR wordt de gehele pagina verwerkt met de juiste metadata, ongeacht er gebruikgemaakt wordt van JavaScript. SSR is dus beter als je je website geoptimaliseerd wilt hebben voor zoekmachines.

Welke je dus kiest, is afhankelijk van jouw website die je wilt maken. Wat is het doel van je website? 

### De plus- en minpunten
Kortom, hier zijn de plus- en minpunten van SSR en CSR apps.

<b>Server-side</b>
Pluspunten:
* SSR zorgt voor een betere vindbaarheid voor zoekmachines (SEO).  
* De first page load is sneller.
* Het is goed voor static sites.

Minpunten:
* Er worden regelmatige requests uitgevoerd.
* Het kan langer duren om te pagina's te renderen (m.u.v first time load)
* De volledige pagina wordt hergeladen als je deze bezoekt.
* Er zijn minder "rijke" interacties.

<b>Client-side</b>
Pluspunten: 
* Er zijn "rijkere" interacties.
* De website rendert sneller na de first page load.
* Je kan gebruik maken van bepaalde JavaScript libraries.

Minpunten: 
* De SEO is minder goed, als het niet juist geïmplementeerd is. Daarnaast kan dit extra inspanning kosten.
* De first page load kan langer duren. 
* Maakt gebruik van een externe library.


### Bron
* [Client-side vs Server-side rendering: what to choose when](https://dev.to/solutelabs/client-side-vs-server-side-rendering-what-to-choose-when-20od)<br>
* [Client-side vs. server-side rendering: why it’s not all black and white](https://www.freecodecamp.org/news/what-exactly-is-client-side-rendering-and-hows-it-different-from-server-side-rendering-bd5c786b340d/)
