### Uitleg
Wanneer een innerlijke functie toegang probeert te krijgen tot de scope van de buitenste functie creëert hij closure. Closures hebben hun eigen scope, die van hun parent en de global scope. Alle variabelen daarin kan hij zien en gebruiken. Een closure heeft niet alleen toegang tot de variabelen die zijn gedefinieerd in functies erbuiten, maar ook de argumenten van die functie.

### Voorbeeld

Een closure heeft toegang tot de variabelen van zijn buitenste functie, zelfs nadat de functie is `returned`. Hierdoor kan de geretourneerde functie toegang houden tot alle bronnen van de externe functie.

Als de innerlijke functie retourneert van een functie, wordt die geretourneerde functie niet aangeroepen wanneer je probeert de buitenste functie aan te roepen. Je moet eerst de aanroep van de buitenste functie opslaan in een afzonderlijke variabele en vervolgens de variabele als functie aanroepen. In dit voorbeeld zichtbaar:

```js
function greet() {
    name = 'Inge';
    return function () {
        console.log('Hi ' + name);
    }
}

greet(); // nothing happens, no errors

// the returned function from greet() gets saved in greetLetter
greetLetter = greet();

 // calling greetLetter calls the returned function from the greet() function
greetLetter(); // logs 'Hi Inge'
```

Wel kan je de geretourneerde waarde van de functie zien door twee parentheses()() te gebruiken, zoals in het volgende voorbeeld:

```js
greet()(); // logs 'Hi Inge'
```

### Voorbeeld eigen code
```js
let addTo = function(outer){
  let add= function(inner){
    return outer + inner;
  };
  return add;
};

console.log(addTo(2)(3));  // logt 5
```

Kortom, closures zijn dus functions die variabelen en argumenten van buitenaf hebben bewaard.

### Bronvermelding
* Ahmed , H. (2017, 15 februari). Understanding Scope in JavaScript. Geraadpleegd op 11 april 2020, van https://scotch.io/tutorials/understanding-scope-in-javascript
* Techsith. (2015). Javascript Closure tutorial ( Closures Explained ) [Videobestand]. Geraadpleegd op 10 april, van https://www.youtube.com/watch?v=71AtaJpJHw0
* The Coding Train. (2015). 9.6: JavaScript Closure - p5.js Tutorial [Videobestand]. Geraadpleegd op 11 april, van https://www.youtube.com/watch?v=-jysK0nlz7A