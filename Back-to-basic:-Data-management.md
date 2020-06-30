Gedurende vakken viel het mij op dat ik soms nog een beetje moeite had met de basis dingen. Dit zijn eigenlijk struikelblokken die heel vervelend en eigenlijk onnodig zijn. Daarom heb ik besloten om een oefeningen te volgen via freeCodeCamp, ik heb me voornamelijk gefocust op data management. Hoe kan je data creeëren / updateten / filteren? 

Ik heb de opdrachten onder het kopje "Basic Data Structures" van "JavaScript Algorithms and Data Structure Certification" gevolgd.


<details>
<summary>1. Introduction to the Basic Data Structure Challenges
</summary>
<br>
Data kan opgeslagen worden in JavaScript. Dit kan in een array of in een object. Je hebt toegang tot deze data en deze data kan gemanipuleerd worden. Daarnaast kan je ook data kopiëren hierbinnen. Hierbij gaan we verder in de verschillen tussen arrays en objecten, en in welke situaties je deze het beste kan toepassen.</details>


<details>
<summary> 2. Use an Array to Store a Collection of Data</summary>
<br>

Een array kan booleans, strings of nummers bevatten. 
Dit is een "one-dimensional array". Het heeft dus maar één level, oftwel: er zijn geen arrays binnen deze array genest. 
``` 
let simpleArray = ['one', 2, 'three', true, false, undefined, null];
console.log(simpleArray.length);
// logs 7
```

Met de property `array.length()` kan je de grootte van de array bekijken die uitgedrukt is in een getal. Je hebt ook "multi-dimensional arrays". Deze is complexer en bestaat uit een array waarbinnen meerdere arrays zitten. Deze array bevat ook objecten: 
```
let complexArray = [
  [
    {
      one: 1,
      two: 2
    },
    {
      three: 3,
      four: 4
    }
  ],
  [
    {
      a: "a",
      b: "b"
    },
    {
      c: "c",
      d: "d"
    }
  ]
];
```

Kortom: binnen arrays kunnen object opgeslagen worden. 
</details>


<details>
<summary>3. Access an Array's Contents Using Bracket Notation</summary>
<br>

Een kenmerk van elke data structuur is niet alleen om data op te slaan, maar ook om data op te halen. Op deze manier kan je toegang hebben tot een array: je kan items "selecteren en ophalen" door de index te gebruiken. Dit is het nummer van het item binnen een array. Je bent met tellen vanaf 0. Dus het eerste item heeft een index van 0. Deze index kan je binnen de brackets zetten achter de naam van de array: 
```
let ourVariable = simpleArray[0];
// ourVariable is nu gelijk aan "one"
```

Dit principe kan je ook andersom doen. Je kan een index gelijkstellen aan een bepaalde waarde, waardoor de item met deze index aangepast kan worden: 
```
simpleArray[1] = "two";

simpleArray is nu: 
simpleArray = ['one', "two", 'three', true, false, undefined, null];
```
</details>

<details>
<summary>4. Add Items to an Array with push() and unshift()</summary>
<br>

Arrays kan je veranderen. Zo kan je dingen aanpassen, verwijderen of toevoegen. Met `Array.push()` en `Array.unshift()` kan je een array aanpassen. Beide methoden nemen één of meer elementen als parameters voegen deze elementen toe aan de array. Dit gebeurt als je `array.push()` gebruikt. Er worden dan elementen aan het einde van de array toegevoegd. Met `array.unshift()` worden er elementen aan het begin van de array toegevoegd. 
Bijvoorbeeld:
```
let twentyThree = 'XXIII';
let romanNumerals = ['XXI', 'XXII'];

romanNumerals.unshift('XIX', 'XX');
// now equals ['XIX', 'XX', 'XXI', 'XXII']

romanNumerals.push(twentyThree);
// now equals ['XIX', 'XX', 'XXI', 'XXII', 'XXIII']
// Je kan dus ook variabele gebruiken om elementen toe te voegen.

```
</details>

<details>
<summary> 5. Remove Items from an Array with pop() and shift()</summary>
<br>

Ook met `array.pop()` en `array.shift()` kan je de array aanpassen. Met `array.pop()` kan je een element aan het einde van een array verwijderen. En met `array.shift()` kan je een element aan het begin van de array verwijderen. Het verschil tussen deze twee t.o.v `push()` en `unshift()` is dat deze methoden geen parameters bevatten. Tenslotte halen ze een enkel element weg. Bijvoorbeeld: 
```
let greetings = ['whats up?', 'hello', 'see ya!'];

greetings.pop();
// now equals ['whats up?', 'hello']

greetings.shift();
// now equals ['hello']
```
Je kan ook de waarde van het verwijderde element returnen met deze methodes:
```
let popped = greetings.pop();
// returns 'hello'
// greetings now equals []
``` 
</details>

<details>
<summary>6. Remove Items Using splice()</summary>
<br>
Met `.splice()` kan je één of meerdere elementen verwijderen uit een array, ongeacht de plek hiervan. `.splice()` kan 3 parameters meenemen. De eerste twee ronde getallen zijn kunnen indexen of posities zijn. Het eerste getal geeft aan vanaf welk element (gebaseerd op de index) er verwijderd moet worden. Het tweede getal / parameter geeft aan hoeveel elementen er verwijderd moeten worden. Bijvoorbeeld:

```
let array = ['today', 'was', 'not', 'so', 'great'];

array.splice(2, 2);
// remove 2 elements beginning with the 3rd element
// array now equals ['today', 'was', 'great']
```

`.splice()` kan elementen weghalen, maar kan ook een nieuwe array returnen:

```
let array = ['I', 'am', 'feeling', 'really', 'happy'];

let newArray = array.splice(3,2)
// newArray equals ['really', 'happy']
```
</details>

<details>
<summary>7. Add Items Using `splice()`</summary>
<br>
Bij de vorige opdracht hebben we `.splice()` gebruikt met twee parameters, terwijl je er drie kan toevoegen. Deze derde parameter geeft aan hoeveel elementen er moeten worden toegevoegd. Hierdoor kan je makkelijk elementen switchen of meerdere elementen toevoegen. Bijvoorbeeld:

```
const numbers = [10, 11, 12, 12, 15];
const startIndex = 3;
const amountToDelete = 1;

numbers.splice(startIndex, amountToDelete, 13, 14);
// the second entry of 12 is removed, and we add 13 and 14 at the same index
console.log(numbers);
// returns [ 10, 11, 12, 13, 14, 15 ]
``` 

Op dezelfde plek van de index waar elementen verwijderd worden, worden er dus ook elementen toegevoegd.
</details>

<details>
<summary>8. Copy Array Items Using `slice()`</summary>
<br>
`.slice()` past geen array aan, maar kopieert een aantal elementen uit een array naar een nieuwe array. `.slice()` heeft twee parameters, waarbij de eerste parameter aangeeft op welke index de array wordt gekopieerd. De tweede parameters geeft aan waar het kopiëren stopt. Let er hierbij op dat het kopiëren hierbij stopt, dus het element met deze index wordt niet gekopiëerd. Bijvoorbeeld: 

```
let weatherConditions = ['rain', 'snow', 'sleet', 'hail', 'clear'];

let todaysWeather = weatherConditions.slice(1, 3);
// todaysWeather equals ['snow', 'sleet'];
// weatherConditions still equals ['rain', 'snow', 'sleet', 'hail', 'clear']

```
Een voorbeeld in functie is:

```
function forecast(arr) {
  // Only change code below this line
  return arr.slice(2,4);
}

// Only change code above this line
console.log(forecast(['cold', 'rainy', 'warm', 'sunny', 'cool', 'thunderstorms']));
// returns ['warm', 'sunny'] in the console
```

</details>

<details>
<summary>9. Copy an Array with the Spread Operator </summary>
<br>
Met `.splice()` kan je selectief elementen kopiëren. Maar met ES6 nieuwe spread operator kan je alle elementen kopiëren met een simpele syntax: `...`. Bijvoorbeeld: 

```
let thisArray = [true, true, undefined, false, null];
let thatArray = [...thisArray];
// thatArray equals [true, true, undefined, false, null]
// thisArray remains unchanged, and is identical to thatArray
```
</details>

<details>
<summary>10. Combine Arrays with the Spread Operator </summary>
<br>
Een ander groot voordeel van de spread operator, is dat je arrays makkelijk kan combineren. Oftewel: je kan een array toevoegen aan een andere array op elke index. Bijvoorbeeld:

```
let thisArray = ['sage', 'rosemary', 'parsley', 'thyme'];

let thatArray = ['basil', 'cilantro', ...thisArray, 'coriander'];
// thatArray now equals ['basil', 'cilantro', 'sage', 'rosemary', 'parsley', 'thyme', 'coriander']
```
</details>


<details>
<summary>11. Check For The Presence of an Element With indexOf() </summary>
<br>
Aangezien arrays aangepast of gemuteerd kunnen worden, kan je niet direct zien waar een stukje data zit of dat dat stukje data wel bestaat. Hiervoor kan je `indexOf()` gebruiken, die nagaat in de array of het aangegeven element bestaat. `indexOf()` krijgt namelijk het element mee als parameter en returnt de positie (index) van dit element. Als het element niet bestaat, wordt er `-1` gereturnt. Bijvoorbeeld:

```
let fruits = ['apples', 'pears', 'oranges', 'peaches', 'pears'];

fruits.indexOf('dates'); // returns -1
fruits.indexOf('oranges'); // returns 2
fruits.indexOf('pears'); // returns 1, the first index at which the element exists
```
</details>

<details>
<summary>12. Iterate Through All an Array's Items Using For Loops</summary>
<br>
Soms is het handig om te itereren door elk item van een array om één of meerdere items te vinden, of om data te manipuleren gebaseerd op een bepaalde criteria. JavaScript heeft verschillende methodes om te itereren door een array, waarbij je verschillende resultaten kan krijgen. Denk bijvoorbeeld aan `every()`, `forEach()`, `map()`. Maar de meest flexibele technique met veel controle is de `for` loop. Bijvoorbeeld:

```
function greaterThanTen(arr) {
  let newArr = [];
  for (let i = 0; i < arr.length; i++) {
    if (arr[i] > 10) {
      newArr.push(arr[i]);
    }
  }
  return newArr;
}

greaterThanTen([2, 12, 8, 14, 80, 0, 1]);
// returns [12, 14, 80]
```

Maar wat gebeurt er eigenlijk? Als je een `for` loop gebruikt, wordt er 'geloopt' door de array die tot elk element toegang heeft. Elk element gaat door een simpele creëerde 'test', namelijk: `let i = 0; i < arr.length; i++)` binnen de `for` loop en `(arr[i] > 10)` bij de if state. Op deze manier worden alle elementen die groter dan 10 zijn gereturnt. 

De `for` loop heeft deze syntax:

```
for (statement 1; statement 2; statement 3) {
  // code block to be executed
}
```

Statement 1 is executed (one time) before the execution of the code block.

Statement 2 defines the condition for executing the code block.

Statement 3 is executed (every time) after the code block has been executed.
</details>

<details>
<summary>13. Create complex multi-dimensional arrays </summary>
<br>
Arrays kunnen heel complex worden. Een complexe datastructuur van arrays is bijvoorbeeld dat het uit meerdere geneste arrays gemaakt kan worden of al bestaat waarbinnen weer verschillende levels ontstaan. Dit is een multi-dimensionale array, oftewel een geneste array. Bijvoorbeeld:

```
let nestedArray = [ // top, or first level - the outer most array
  ['deep'], // an array within an array, 2 levels of depth
  [
    ['deeper'], ['deeper'] // 2 arrays nested 3 levels deep
  ],
  [
    [
      ['deepest'], ['deepest'] // 2 arrays nested 4 levels deep
    ],
    [
      [
        ['deepest-est?'] // an array nested 5 levels deep
      ]
    ]
  ]
];

```

Je komt dit wel eens tegen als je met veel data aan de slag gaat. Met een complexe bracket notatie, heb je toegang tot verschillende levels binnen een array:

```
console.log(nestedArray[2][1][0][0][0]);
// logs: deepest-est?
``` 

Je kan een stukje data ook aanpassen op een bepaalde plek door de waarde van de bracket notatie hiervan gelijk te stellen:

```
nestedArray[2][1][0][0][0] = 'deeper still';

console.log(nestedArray[2][1][0][0][0]);
// now logs: deeper still
```
</details>

<details>
<summary>14. Add Key-Value Pairs to JavaScript Objects </summary>
<br>
Objects zijn eigenlijk collecties van key-waarde paren. Het zijn stukjes data (waardes) die verbonden zijn aan unieke identiefers: namelijk properties (keys). Bijvoorbeeld het object tekkenCharacter:

```
const tekkenCharacter = {
  player: 'Hwoarang',
  fightingStyle: 'Tae Kwon Doe',
  human: true
};
```

Je kan ook een property met een waarde toevoegen:
```
tekkenCharacter.origin = 'South Korea'; // The property is origin and the value of this is 'South Korea'

```

Je kan ook een key-value paar toevoegen met een bracket notatie. Dit kan handig zijn als er een space in de key zit of als je een variabele gebruikt om de property een naam de geven. Bijvoorbeeld met de string:
```
tekkenCharacter['hair color'] = 'dyed orange';

```

Dit is het voorbeeld met de variabele: 
```
const eyes = 'eye color';
tekkenCharacter[eyes] = 'brown';
```

De array zal er dan zo uit zien:
```
{
  player: 'Hwoarang',
  fightingStyle: 'Tae Kwon Doe',
  human: true,
  origin: 'South Korea',
  'hair color': 'dyed orange',
  'eye color': 'brown'
};
```
</details>


<details>
<summary> 15. Modify an Object Nested Within an Object </summary>
<br>
Ook objecten kunnen complexer worden. Zo kunnen object properties genest zijn in een bepaalde diepte, waarbij de bijbehorende waardes ook weer verschillende soorten datastructuren kunnen hebben, denk aan arrays of misschien wel andere objecten. 
In het volgende voorbeeld heeft `nestedObject` drie properties: id, date en data. Let erop hoe verschillend en complex de waardes ervan kunnen zijn:
```
let nestedObject = {
  id: 28802695164,
  date: 'December 31, 2016',
  data: {
    totalUsers: 99,
    online: 80,
    onlineStatus: {
      active: 67,
      away: 13,
      busy: 8
    }
  }
};
```

Echter kan je nog steeds dezelfde notaties gebruiken als bij de vorige opdracht om toegang te krijgen tot benodigde informatie: 
```
nestedObject.data.onlineStatus.busy = 10;
```
</details> 

<details>
<summary> 16. Access Property Names with Bracket Notation </summary>
<br>
Een bracket notatie kan erg bruikbaar zijn omdat je op deze manier toegang kan hebben tot properties op een dynamische manier. In dit voorbeeld wil je bijvoorbeeld de waarde van een gescand product hebben m.b.v een functie:

```
let foods = {
  apples: 25,
  oranges: 32,
  plums: 28,
  bananas: 13,
  grapes: 35,
  strawberries: 27
};

function checkInventory(scannedItem) {
  // Only change code below this line
return foods[scannedItem]
  // Only change code above this line
}

console.log(checkInventory("apples"));

```

Hieruit wordt dus 25 gelogd in de console.
</details> 

<details>
<summary> 17. Use the delete Keyword to Remove Object Properties </summary>
<br>
Je kan natuurlijk ook een key-value paar verwijderen uit een object. Als je bijvoorbeeld het object `foods` hebt en je wilt de 'apples' key verwijderen, kan je dat simpel weg doen met het keyword `delete`:

```
delete foods.apples;

```
</details> 

<details>
<summary> 18.  Check if an Object has a Property </summary>
<br>
Nu we objecten kunnen aanpassen, is het handig om te weten hoe je kan zoeken door een object met een specifieke property. Dit kan op twee manieren: met de `hasOwnProperty()` method of met de `in` keyword. Als we bijvoorbeeld het object `users` hebben met een property 'Alan' kan we dit op deze manier checken:

```
users.hasOwnProperty('Alan');
'Alan' in users;
// both return true
``` 
</details> 

<details>
<summary> 19. Iterate Through the Keys of an Object with a for...in Statement</summary>
<br>
Soms wil je itereren door alle keys in een object. Dit kan met de syntax genaamd de for in statement. Voor het object 'users', kan dit er zo uit zien:

```
for (let user in users) {
  console.log(user);
}

// console.log:
Alan
Jeff
Sarah
Ryan
```

Hierbij is de variabele 'user' bepaald. De variabele wordt telkens gereset waardoor dus elke naam geprint wordt. Let op, objecten hebben niet een bepaalde volgorde in het opslaan van keys (maar arrays wel). De volgorde wordt pas bepaald als je toegang gaat vragen naar de property.

</details> 


<details>
<summary> 20. Generate an Array of All Object Keys with Object.keys() </summary>
<br>

Je kan ook een array genereren die de keys van een object heeft. Dit kan door de het object als een argument mee te geven in de `Object.keys()` methode. Dit zal een array met strings returnen waarbij die eigenlijk elke property in een object representeerd. Ook hierbij is er geen specifieke volgorde tot de entries in de array. Bijvoorbeeld:


```
let users = {
  Alan: {
    age: 27,
    online: false
  },
  Jeff: {
    age: 32,
    online: true
  },
  Sarah: {
    age: 48,
    online: false
  },
  Ryan: {
    age: 19,
    online: true
  }
};

function getArrayOfUsers(obj) {
  // Only change code below this line
return Object.keys(obj)
  // Only change code above this line
}

console.log(getArrayOfUsers(users));
// returns [ 'Alan', 'Jeff', 'Sarah', 'Ryan' ]

```
</details> 

Kortom: ik heb veel tijd gestoken in het oefenen en begrijpen van deze oefeningen en heb er ook veel van geleerd. Zeer nuttig om gebruik van te maken in de toekomst!

## Bron
[JavaScript Algorithms and Data Structure Certification > Basic data structures](https://www.freecodecamp.org/learn)
