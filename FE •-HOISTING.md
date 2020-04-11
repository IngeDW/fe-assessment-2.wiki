## Uitleg
Hoisting (takelen of hijsen) in JavaScript betekend dat functies en variabelen in de code naar boven worden gehesen. Deze declaraties worden aan het begin van de globale scope geplaatst of van hun huidige functie. Wat betekend dit? Dit betekend dat we functies en variabelen al kunnen gebruiken voordat ze überhaupt gedeclareerd zijn. Dit kan risicovol zijn en verwarring opleveren. Ik vind het sowieso verstandig om altijd je variabelen bovenin de code op te slaan, dan zie je gelijk welke je kan gebruiken en welke er missen. Zo zul je ook niet snel een variabele overschrijven! Ook is het handig om const en les te gebruiken daarom. Const kan niet worden veranderd en wanneer je dus ergens anders in de code dat wil doen, zal hij altijd de eerste kiezen.

Hoisting gebeurd niet bij function expressions!! Dit is fijn omdat er dan geen chaos ontstaat.

## Voorbeeld 1
```js
profile = 'Inge';
const profile;

// betekend door hoisting:

const profile;
profile = 'Inge';
```
## Voorbeeld 2
```js
hoisted(); // logt 'Inge'

function hoisted() {
  console.log('Inge');
}
```
## Voorbeeld 3
```js
const profile = {
    name: 'Inge',
    age: 22,
    place: 'Egmond',
    message: function(){
        return `${this.name} is ${this.age} years old and lives in ${this.place}!`;
    },
};

console.log(profile.message());
```
In dit derde voorbeeld is mijn code te zien van mijn project. Hoe leest JavaScript dit? Ten eerste ziet hij de variabele `profile` die aangemaakt word, dan ziet hij de console log die die variabele wilt aanspreken, dan pas gaat JavaScript kijken in de variabele `profile` en ziet de code staan die de console log nodig heeft. 

Wanneer je `console.log(profile.message());` eerst doet, dan zal het undefined opleveren. Waarom? Dat zie je in de code hieronder. JavaScript ziet als eerst de variabele declaratie, dan de console.log die het wilt aanroepen. Op dat moment is de variabele nog niet gedefinieerd en zal de console.log dus een reference error geven.
```js
var profile;

console.log(profile.message());

profile = {
    name: 'Inge',
    age: 22,
    place: 'Egmond',
    message: function(){
        return `${this.name} is ${this.age} years old and lives in ${this.place}!`;
    },
};
```
## Var, let en const
In het vorige voorbeeld gebruik ik var, omdat je die later in je code nog kan aanpassen. Om fouten te voorkomen zou het handiger zijn als je die niet meer kan aanpassen! Daarom gebruik je in ES6 in plaats van het keyword `var`, de keywords `const` en `let`. Const is een constante en kan je niet meer herschrijven. Let is wel nog aan te passen. Gebruik deze twee keywords om je code netjes, duidelijk en vooral logisch te houden voor iedereen.

## Bronvermelding
* Hoisting. (2019, 23 maart). Geraadpleegd op 11 april 2020, van https://developer.mozilla.org/nl/docs/Glossary/Hoisting
* Wakio, M. (2017, 18 januari). Understanding Hoisting in JavaScript. Geraadpleegd op 11 april 2020, van https://scotch.io/tutorials/understanding-hoisting-in-javascript
* Steele, C. (2018). WTF Is JavaScript Variable Hoisting [Videobestand]. YouTube. Geraadpleegd op 11 april 2020, van https://www.youtube.com/watch?v=j-9_15QBW2s