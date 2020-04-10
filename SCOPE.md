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
profileForm.classList.add('weg');


// Function that changes the intro text to a form where the user can make a profile
buttonIntro.addEventListener('click', function(){
    event.preventDefault();                                      // Don't do default
    profileForm.classList.toggle('tevoorschijn');                // Show form
    introduction.classList.add('wegIntro');                      // Remove intro text
});
```

In dit voorbeeld zet ik eerst de variabelen vast. Hierdoor kan ik ze zowel in een functie gebruiken als los (zoals bij het positioneren van het formulier).

### Fout voorbeeld
```js
profileForm.classList.add('weg');

buttonIntro.addEventListener('click', function(){
    const introduction = document.querySelector('[data-introduction]');
    const buttonIntro = document.querySelector('[href="#scrollToForm"]');
    const profileForm = document.querySelector('[data-profileForm]');
    event.preventDefault();                                     
    profileForm.classList.toggle('tevoorschijn');            
    introduction.classList.add('wegIntro');                 
});
```
Dit voorbeeld is dus fout, omdat je de variablen in de functie hebt gedeclareerd, maar de `profileForm` ook daar buiten wilt gebruiken.

### Bronvermelding
* What is the difference between scope and context in JavaScript. (2018, 28 februari). Geraadpleegd op 1 april 2020, van https://blog.kevinchisholm.com/javascript/difference-between-scope-and-context/