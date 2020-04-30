Aangezien ik gedurende de minor veel gehoord heb over Sass en nog geen tijd heb gehad om dit toe te passen, leek het mij daarom interessant om te kijken wat dit precies is en hoe het werkt!

### Wat is Sass?
Sass is een tool die ervoor zorgt dat we toffe dingen kunnen doen met CSS die we normaal gesproken niet kunnen doen. Denk aan code opsplitsen of variabelen aanmaken..
![](https://cdn-media-1.freecodecamp.org/images/1*HFYKWq92BcXJIdata7d-JQ.png)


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

Dan zou je dat kunnen opslaan in een mixin, dat doe je op deze manier:

```
@mixin flexCenter {
 display: flex;
 justify-content: center;
 align-items: center;
}
```

Nu zijn de regels code opgeslagen binnen de mixin "flexCenter". "flexCenter" is hierbij dus de naam van de mixin en kan aangepast worden. Deze mixin kan vervolgens aangeroepen worden binnen de header element met `@include flexCenter();`.  Dit wordt dan de code:

```
header {
 @include flexCenter();
}
``` 

### Mixins met parameters

Stel je wilt de properties binnen een mixin aanpassen, dan kan je gebruikmaken van parameters. Deze parameters kunnen bijvoorbeeld variabelen zijn. Wat de waarde hiervan is, kan je zelf aanpassen via de property.

Als je bijvoorbeeld de waarde van flex-direction wilt aanpassen, moet je een variabele aanmaken met het $ teken. Dit kan je dan als parameter neerzetten. Vervolgens zet je deze waarde achter de gewenste property (flex-direction):

```
@mixin flexCenter($direction) {
 display: flex;
 justify-content: center;
 align-items: center;
 flex-direction: $direction;
}
```

De waarde van flex-direction kan nu aangepast worden door de gewenste waarde neer te zetten in de parameter als de mixin wordt aangeroepen: 

```
header {
  @include flexCenter(column);
}
```
In dit geval wordt de waarde dus "column". Je kan natuurlijk ook meerdere parameters toevoegen, deze kan je dan scheiden door het komma teken te gebruiken.


### @extend 
Als je wilt dat elementen dezelfde stijl krijgen als andere elementen, dan kan dat door `@extend` te gebruiken! 

Dit werkt bijvoorbeeld in de main file wanneer je een andere file importeert. De geïmporteerde code kan je dan toepassen op een element binnen de main file: 

```
@import "./header.scss"
div {
 @extend header;
 background: white;
}
```

Achter @extend komt dan de naam van de file waarvan de code wordt toegepast. Mocht je bepaalde properties willen aanpassen, dan kan je dat eronder zetten! (De laatste toegepaste waarde van een property wordt altijd toegepast bij CSS).

### Berekeningen
Mocht je willen experimenteren met bepaalde berekeningen, dan kan je altijd nog operators gebruiken binnen Sass. (Dit kan wel eens van pas komen als je 3D ontwerpt)

### Bron
[Learn Sass In 20 Minutes | Sass Crash Course](https://www.youtube.com/watch?v=Zz6eOVaaelI)




