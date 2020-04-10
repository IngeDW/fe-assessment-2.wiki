## Uitleg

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




Functies en variabelen zijn hoisted (letterlijk: "getakeld" of "omhoog gehesen") in JavaScript. Hoisting is het gedrag in JavaScript waarbij declaraties naar het begin van een scope verplaatst worden (globale scope of de scope van de huidige functie).

Dit betekent dat men een functie of een variabele kan gebruiken vooraleer ze gedeclareerd is. Met andere woorden: een functie of een variabele kan geclareerd worden nadat ze al is gebruikt.

Bron: https://developer.mozilla.org/nl/docs/Glossary/Hoisting

Hoisting gebeurd niet bij function expressions!! Dit is fijn omdat er dan geen chaos ontstaat.