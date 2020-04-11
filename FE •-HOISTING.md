## Uitleg
Hoisting (takelen of hijsen) in JavaScript betekend dat functies en variabelen in de code naar boven worden gehesen. Deze declaraties worden aan het begin van de globale scope geplaatst of van hun huidige functie. Wat betekend dit? Dit betekend dat we functies en variabelen al kunnen gebruiken voordat ze überhaupt gedeclareerd zijn. Dit kan risicovol zijn en verwarring opleveren. Ik vind het sowieso verstandig om altijd je variabelen bovenin de code op te slaan, dan zie je gelijk welke je kan gebruiken en welke er missen. Zo zul je ook niet snel een variabele overschrijven!

Hoisting gebeurd niet bij function expressions!! Dit is fijn omdat er dan geen chaos ontstaat.

## Voorbeeld
```js
profile = 'Inge';
const profile;

// betekend door hoisting:

const profile;
profile = 'Inge';
```

```js
hoisted(); // logt 'Inge

function hoisted() {
  console.log('Inge');
}
```

## Bronvermelding
* Hoisting. (2019, 23 maart). Geraadpleegd op 11 april 2020, van https://developer.mozilla.org/nl/docs/Glossary/Hoisting
* Wakio, M. (2017, 18 januari). Understanding Hoisting in JavaScript. Geraadpleegd op 11 april 2020, van https://scotch.io/tutorials/understanding-hoisting-in-javascript