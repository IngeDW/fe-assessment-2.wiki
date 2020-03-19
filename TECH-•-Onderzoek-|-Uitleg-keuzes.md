# Code editor
Ik heb gekozen om Atom te gebruiken voor mijn project. Atom en VScode leken erg op elkaar qua features en snelheid, maar Atom was qua lay-out voor mij makkelijker te begrijpen. Voor mij was dat een belangrijk punt, aangezien Tech al vrij 'overwhelming' is.

![Schermafbeelding 2020-03-19 om 14 54 01](https://user-images.githubusercontent.com/58260360/77074705-848ba300-69f1-11ea-92f8-55d14abf222c.png)


Bron: https://areknawo.com/vs-code-vs-atom-how-to-decide/
Bron: Klasgenoten

# Code standards
* Functies niet langer dan 4x inspringen
* geen ; (of bij alle wel)
* Nette code zorgt voor een goede leesbaarheid en dat de code overdraagbaar is. Ook wordt debuggen een stuk makkelijker als de code overzichtelijk is.
* Gebruik duidelijke benamingen voor variablen en functies. Hierdoor weet iedereen gelijk waarvoor hij bedoeld is. Doe dit het liefst in het Engels voor betere overdraagbare code.
* Gebruik code die begrijpbaar is voor iedereen
* Gebruik comments in de code

#### Advantages of Coding Guidelines:

* Coding guidelines increase the efficiency of the software and reduces the development time.
* Coding guidelines help in detecting errors in the early phases, so it helps to reduce the extra cost incurred by the software project.
* If coding guidelines are maintained properly, then the software code increases readability and understandability thus it reduces the complexity of the code.
* It reduces the hidden cost for developing the software.

Bron: https://www.geeksforgeeks.org/coding-standards-and-guidelines/

# Template engine
Met ons team gaan we EJS (Embedded JavaScript templating) gebruiken. Dit doen we zodat we allemaal op 1 lijn liggen. Verder gebruiken we EJS omdat de syntax gemakkelijk is en de docent dit aanraden.

![Schermafbeelding 2020-03-19 om 13 50 22](https://user-images.githubusercontent.com/58260360/77069385-a03e7b80-69e8-11ea-8eab-a2c061d97be5.png)

### EJS features
* Fast compilation and rendering
* Simple template tags: <% %>
* Custom delimiters (e.g., use <? ?> instead of <% %>)
* Includes
* Both server JS and browser support
* Static caching of intermediate JavaScript
* Static caching of templates
* Complies with the Express view system

Documentatie: https://ejs.co/

# NPM packages

## Eslint

ESLint is een opensource-hulpprogramma voor JavaScript-linting, oorspronkelijk gemaakt door Nicholas C. Zakas in juni 2013. Code-linting is een soort statische analyse die vaak wordt gebruikt om problematische patronen of code te vinden die niet aan bepaalde stijlrichtlijnen voldoet. Er zijn codelinters voor de meeste programmeertalen en compilers nemen soms linting op in het compilatieproces.

JavaScript, dat een dynamische en losjes getypte taal is, is vooral vatbaar voor fouten van ontwikkelaars. Zonder het voordeel van een compilatieproces, wordt JavaScript-code meestal uitgevoerd om syntaxis of andere fouten te vinden. Linting-tools zoals ESLint stellen ontwikkelaars in staat problemen met hun JavaScript-code te ontdekken zonder deze uit te voeren.

De belangrijkste reden waarom ESLint is gemaakt, was om ontwikkelaars in staat te stellen hun eigen pluisregels te maken. ESLint is ontworpen om alle regels volledig inplugbaar te hebben. De standaardregels zijn geschreven zoals alle regels voor plug-ins zouden zijn. Ze kunnen allemaal hetzelfde patroon volgen, zowel voor de regels zelf als voor tests. Hoewel ESLint met een aantal ingebouwde regels wordt geleverd om het vanaf het begin nuttig te maken, kunt u op elk moment dynamisch regels laden.

ESLint is geschreven met Node.js om een ​​snelle runtime-omgeving en eenvoudige installatie via npm te bieden.

Bron:https://eslint.org/docs/about/

#### Hoe te installeren?
Volg documentatie: https://eslint.org/docs/user-guide/getting-started

#### Rules
Zie: https://eslint.org/docs/rules/

## Avatar
Avatar is a JavaScript library for showing Gravatars or generating user avatars.

`npm i avatar-initials`

```javascript
import Avatar from 'avatar-initials';
const avatar = new Avatar(document.getElementById('avatar'), {
  'useGravatar': false,
  'initials': 'MC',
});
```

This example will render an avatar with my initials "MC" as the image.

![Schermafbeelding 2020-03-13 om 11 30 55](https://user-images.githubusercontent.com/58260360/76613293-260c8380-651e-11ea-96d4-32d7546b422f.png)

Deze package heb ik niet geïnstaleerd, omdat ik toch op een datingsite de mensen wil aanmoedigen om een echte profielfoto toe te voegen. 

Bron: https://www.npmjs.com/package/avatar-initials