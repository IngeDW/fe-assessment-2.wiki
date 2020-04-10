### Uitleg
Context is gerelateerd aan objecten. Het refereert naar een object waar een functie bijhoort. In JavaScript kun je met het keyword this refereren naar het object waar de functie bijhoort. In het volgende voorbeeld leg ik het concept context uit.

### Voorbeeld
In dit voorbeeld heb ik een object `profile` aangemaakt met een aantal properties, maar ook met een functie in zich. Deze functie laat een bericht zien waarbij ik de context van het object gebruik. Dit doe ik door `this.name` te gebruiken om de property van `name` te gebruiken. This kijkt in zijn eigen object naar `name` en ziet `Inge`. 

```js
const profile = {
    name: 'Inge',
    age: 22,
    place: 'Egmond',
    message: function(){
        return `${this.name} is ${this.age} years old and lives in ${this.place}!`;
    },
};

console.log(profile.message()); // logs 'Inge is 22 years old and lives in Egmond.'
```
In dit voorbeeld gebruik ik ook Template literals, dat zijn strings met daar binnengesloten een expressie `${this.place}`. In vergelijk met `return this.name + ' is ' + this.age + ' years old and lives in ' + this.place + '.';` scheelt het veel tekens en voorkom je mogelijke syntax en spatie fouten.

## Bronvermelding

* What is the difference between scope and context in JavaScript. (2018, 28 februari). Geraadpleegd op 1 april 2020, van https://blog.kevinchisholm.com/javascript/difference-between-scope-and-context/
* Ahmed , H. (2017, 15 februari). Understanding Scope in JavaScript. Geraadpleegd op 10 april 2020, van https://scotch.io/tutorials/understanding-scope-in-javascript

