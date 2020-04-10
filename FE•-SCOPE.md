### Uitleg

Scope heeft te maken met de zichtbaarheid van variabelen en het gebruik van functions die die variabelen gebruiken. Wanneer je een variabelen ín een function gebruikt, dan is die alleen zichtbaar voor die functie. Als er een functie in die functie zit, kan die ook die variabele zien (dat wordt in-scope genoemd).

Kortom, functies kunnen variabelen zien die binnenin worden gedeclareerd en buiten hen zijn gedeclareerd, maar nooit die zijn gedeclareerd binnen andere functies en die binnen hun innerlijke functie is gedeclareerd.


### Mijn voorbeeld:

```js
// Retrieves tags to use in JavaScript
const introduction = document.querySelector('[data-introduction]');
const buttonIntro = document.querySelector('[href="#scrollToForm"]');
const profileForm = document.querySelector('[data-profileForm]');


// Positioning the form NOT in sight
profileForm.classList.add('gone');


// Function that changes the intro text to a form where the user can make a profile
buttonIntro.addEventListener('click', function(){
    event.preventDefault();                                      // Don't do default
    profileForm.classList.toggle('showForm');                    // Show form
    introduction.classList.add('introGone');                     // Remove intro text
});
```

In dit voorbeeld zet ik eerst de variabelen vast. Hierdoor kan ik ze zowel in een functie gebruiken als los (zoals bij het positioneren van het formulier).


### Fout voorbeeld
```js
profileForm.classList.add('gone');

buttonIntro.addEventListener('click', function(){
    const introduction = document.querySelector('[data-introduction]');
    const buttonIntro = document.querySelector('[href="#scrollToForm"]');
    const profileForm = document.querySelector('[data-profileForm]');
    event.preventDefault();                                     
    profileForm.classList.toggle('showForm');            
    introduction.classList.add('introGone');                 
});
```
Dit voorbeeld is dus fout, omdat je de variabelen in de functie hebt gedeclareerd, maar de `profileForm` ook daar buiten wilt gebruiken.


### Global Scope
Wanneer je een JavaScript document begint, zit je in de global scope; de globale afdeling waar alle code inzit. Variabelen in de globale scope kunnen overal in de code worden gebruikt en aangeroepen. Het volgende voorbeeld laat de werking van globale scope zien.

```js
const name = 'Inge';

function logName() {
    console.log(name);
}

console.log(name); // logs 'Inge'
logName(); // logs 'Inge'
```
Omdat de variabele name in de globale scope is gedefinieerd, is die ook in een functie te gebruiken.


### Local scope
Variabelen die zijn gedefinieerd binnen een functie zijn lokaal gedefinieerd/local scope (Ahmed , 2017). Het volgende voorbeeld laat dat duidelijk zien:

```js
// Global Scope

function someFunction() {
    // Local Scope #1
    function someOtherFunction() {
        // Local Scope #2
    }
}

// Global Scope

function anotherFunction() {
    // Local Scope #3
}

// Global Scope
```


### Block scope
Statements in een blok (zoals if/else statements en loops) maken geen lokale scope aan. Variabelen die binnen een blok zijn gedefinieerd, blijven binnen het bereik waarin ze al waren.
Let wel op. In tegenstelling tot het var keyword, let en const zullen wel lokaal gescoped worden in een blok! Gebruik daarom altijd let en const zodat er geen verwarring ontstaat.


### Bronvermelding
* What is the difference between scope and context in JavaScript. (2018, 28 februari). Geraadpleegd op 1 april 2020, van https://blog.kevinchisholm.com/javascript/difference-between-scope-and-context/
* Ahmed , H. (2017, 15 februari). Understanding Scope in JavaScript. Geraadpleegd op 10 april 2020, van https://scotch.io/tutorials/understanding-scope-in-javascript