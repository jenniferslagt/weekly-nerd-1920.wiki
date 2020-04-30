Aangezien ik gedurende de minor veel gehoord heb over Sass en nog geen tijd heb gehad om dit toe te passen, leek het mij daarom interessant om te kijken wat dit precies is en hoe het werkt!

### Wat is Sass?
Sass is een tool die ervoor zorgt dat we toffe dingen kunnen doen met CSS die we normaal gesproken niet kunnen doen. 

### Hoe werkt het?

Om te beginnen, moet je een extensie installeren binnen je code editor: Live Sass Compiler. Als je dit geïnstalleerd hebt, zie je aan de onderkant van je editor de optie "Watch Sass". Dit leest de "Sass code" en zet het om naar "CSS code". 

Je begint natuurlijk met het aanmaken van een file. In plaats van `style.css` maak je een file die `style.scss` heet! Hierin kan je gewoon CSS schrijven. Als je op "Watch Sass" klikt, wordt er een nieuw css bestand aangemaakt die in principe een kopie is van de "Sass code", maar dan omgezet naar CSS. Vergeet niet te linken vanuit je HTML naar dit CSS bestand. 

Bij het opslaan van je Sass bestand, wordt het gelinkte CSS bestand automatisch upgedatet! 


Maar wat kan Sass dan eigenlijk? 

### Variabelen
Bij Sass kan je, net als bij JavaScript, variabele aanmaken! Hierbij gebruik je het dollar teken: `$`. Als je bijvoorbeeld een variabele aan wilt maken die een kleur behoudt, dan kan je dat op deze manier doen:
```$primaryBtn: blue; ```

Als je dit dan toe wilt passen op een element, dan zet je de variabele achter de CSS property:

```
button {
       background: $primaryBtn;
}
 ```

Als deze manier kan je sneller de waarde van een property aanpassen! 🎉 


### Nesten 
Normaal gesproken kan je een element binnen een element selecteren door eerst de parent element te schrijven en vervolgens de gewenste child element erachter te schrijven. 

Bijvoorbeeld: 

```
header button {
   background: $primaryBtn;
}
```

Maar bij Sass kan dit op een makkelijkere manier door de button binnen de header toe te voegen: 

```
header {
 background: #F8F8F8;
button {
  background: $primaryBtn;
  }
}
```

Op deze manier kan je alles binnen de header selecteren en je code beter organiseren! 👍 


### Pseudo elementen toevoegen
Als je een pseudo element (een keyword achter de geselecteerde element) wilt toevoegen, gaat dit bij sass ook op een andere manier. Stel je wilt een hover toevoegen op de button, dan kan dat zo:
```
header {
 background: #F8F8F8;
button {
  background: $primaryBtn;
  &:hover {
     background: red;
    }
  }
}
```

Je gebruikt dus eerst het & teken, en dan voeg je het pseudo element toe zoals je normaal gesproken ook bij CSS doet! Vergeet dus niet de dubbele punt(en) toe te voegen ;)

### Code opsplitsen
Als je Sass code te lang wordt, kan je je code ook opsplitsen in meerdere files! 👏 
Stel een map op (bijvoorbeeld "styles") waarbinnen deze files toegevoegd kunnen worden. Voordat je je code daadwerkelijk gaat opsplitsen, moet je je bedenken welke file je "main file" wordt. Hierin worden namelijk je stukjes codes geïmporteerd.

Stel je voor dat je een main file hebt die `styles.scss` heet. Hierin staat code over de header die je apart wilt opslaan in een andere file. Dan maak je eerst een file aan die bijvoorbeeld `_header.scss` heet. Hierin zet je de code over de header in. 

Nu moet dit nog geïmporteerd worden in de main file. Dit doe je op deze manier: 

```
@import './header.scss'; 
```

Het valt op dat de underscore van de file inderdaad niet wordt weergegeven bij het importeren. Dit komt doordat dit een bepaalde syntax is van Sass.

Tip: let erop op welke volgorde je de files importeert. Het is handig als je de variabelen als eerste importeert!

### Mixins toevoegen
Soms gebruik je vaak dezelfde meerdere regels css code om je webpagina bijvoorbeeld responsive te maken. Bij Sass kan je deze regels opslaan binnen een functie om ze later weer aan te roepen, net als bij JavaScript! 💯 
Bij Sass noem je dit alleen geen functies, maar "mixins".

Stel je voor je hebt deze code binnen de header:

```
header {
 display: flex;
 justify-content: center;
 align-items: center;
}
``` 



### Bron




