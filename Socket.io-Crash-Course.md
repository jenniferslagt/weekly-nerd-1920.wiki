# Wat is Socket.io?
Socket.io is een library voor real time applicaties (bijvoorbeeld chatten). Hiermee is het mogelijk om te communiceren tussen de server en de web clients. Zo kan de server berichten sturen naar de clients, die uitgevoerd worden met events. Het werkt in principe op elke browser en apparaat. Het is in 2011 uitgevonden.

# HTTP & Socket.io 

Voordat ik uitleg hoe Socket.io werkt, is het handig om kort te begrijpen hoe HTTP werkt en hoe dit in relatie staat met WebSockets.

HTTP was de eerste technologie die uitgevonden was. Dit is in het kort hoe het werkt: 
Het is gebouwd op een "TCP protocol". Bij de eerste versie (1.0) ging het over een systeem die een request en response moet geven. Dus de client doet altijd een request en de server geeft altijd een response. Dit is hoe het altijd gaat. De server zal nooit random data sturen naar de client. Door TCP was er geheugen en zorgde het voor meerdere belangrijke dingen. 

Hoe dan ook, wanneer de client de TCP connectie opent is er een request waarbij de server een response op geeft met de data (index.html). Bij elke TCP connectie werd er dus een request en een response gegeven.  

Socket.io werkt op de tweede versie (1.1). Als de gebruiker hierbij een request doet (dus een TCP connectie maakt), blijft de request open! Dit betekent dat alle requests en responses onder dezelfde connectie blijven. 

Bij real-time applicaties ontvangt de client informatie (de response) zonder dat er eigenlijk een request gedaan wordt. 

# Hoe werkt Socket.io?
Socket.io gebruikt dus HTTP versie 1.1 waarbij de TCP connectie als een soort voertuig werkt: het verstuurd data van de client naar de server en van de server naar de client. Op deze manier ontstaat er een webSocket connectie waarbij clients data kunnen sturen naar andere clients. Er is hierbij geen specifieke volgorde van request en responses, dus kan de server kan data sturen zonder een request!

De eerste request die gemaakt wordt, is een HTTP GET request (die de gebruiker leidt naar index.html). 

Om gebruik te maken van Socket.io heb je node.js nodig. Als je dit hebt kun je het vervolgens installeren via npm.

### Installatie
Via de Command Line kan je de module van Socket.io installeren met: 
```npm install socket.io```   
Deze dependency wordt dan toegevoegd aan `package.json`. 

Om dit vervolgens te importeren, zet je in de server-side JavaScript:
```const io = require('socket.io')(http);```

Onthoudt dat Socket.io eigenlijk uit twee delen bestaat:
1. Het werkt op de Node.js server (met HTTP).
2. Het werkt op de client side dat geladen wordt op de browser.

# Code
Hoe "praat" de server tegen de client en de client tegen de server door webSockets te gebruiken?
Dit is het hoe werkt:

## Server 
Nadat je Node.js en Socket.io geïnstalleerd hebt en geïmporteerd hebt in de (server-side) JavaScript file, moet je ervoor zorgen dat de applicatie draait op je localhost. 

### events
Door de variabele `io` te gebruiken, heb je de mogelijkheid om events uit te voeren. Denk aan het ontvangen van connecties of berichten. Wat gebeurt er dan?

Met `.on` kan je een event creëren die vervolgens een functie uitvoerd. Bijvoorbeeld:

``` io.on("connection", socket => {
console.log("A user connected")
}) ```
<br>

Hierbij is het event de `"connection"`, en de socket (parameter) een client. Als een client connect, wordt er een bericht weergegeven in de console binnen de terminal. 



## Client 
Ook hier moet Socket.io geïmporteerd worden. Ik heb dat gedaan door een variabele aan te maken waarbij de `io` van de server geïmporteerd wordt: 

```const socket = io('http://localhost:3000')```

Als je data gebruikt, is dit meestal afkomstig van de server. 



# Bron