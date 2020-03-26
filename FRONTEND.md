# Progressive Enhancement

Progressive enhancement is een principe binnen webontwikkeling dat er voor zorgt dat websites en webapplicaties die moderne technologieën gebruiken toch zullen werken in browsers waarin deze functies niet worden ondersteund.

Bij progressive enhancement wordt van een website of webapplicatie eerst een basisversie ontwikkeld die volledig werkt voor bezoekers met verouderde browsers, functiebeperkingen, die surfen terwijl ze bepaalde technieken zoals JavaScript hebben uitgeschakeld, afwijkende apparaten en schermresoluties of met een trage verbinding. Extra functionaliteit die de gebruikservaring en de werking van de gebruikersinterface verrijkt wordt toegevoegd als laag bovenop de basisversie.

Informatie en basisfunctionaliteit dient beschikbaar te zijn in alle browsers en de hoeveelheid broncode wordt beperkt gehouden en semantisch opgesteld. Verbetering en verrijking van de layout en werking gebeurt met externe stylesheets en JavaScripts, op zo'n manier dat dit een goede werking van het basisproduct niet in de weg kan staan.

Het ontwikkelen van een basisversie zonder toeters en bellen, die optioneel wordt verrijkt, komt ten goede aan de toegankelijkheid en de gebruiksvriendelijkheid van een website. Doordat deze basisversie is gebaseerd op 'gewone' HTML zijn websites die uitgaan van progressive enhancement doorgaans ook beter geoptimaliseerd voor zoekmachines.

_BRON: https://www.marketingtermen.nl/begrip/progressive-enhancement_

Oftwel, wanneer je begint met het maken van een app/site, dan begin je eerst met correcte html, daarna pas je de css toe en wanneer deze werken, ga je je richten op js en daarna de backend. Wanneer mensen geen JavaScript kunnen uitvoeren in de browser en misschien zelfs geen css, dan moet je site het nog steeds kunnen doen! Met de basis HTML kan de gebruiker namelijk nog steeds een formulier invullen en dingen opvragen. Het is belangrijk dat we ook denken aan deze mensen zodat je site optimaal kan worden gebruikt. Ook meerdere browsers moeten je site kunnen ondersteunen. Dit kan je checken op: https://caniuse.com/.

Om het in HTML soepel te laten werken, wilde ik wanneer je op de knop drukt om je profiel aan te maken, je naar het form toe scrollt. (zie voorbeeld)

## Scope 

Scope has to do with the the visibility of variables. In JavaScript, scope is achieved through the use of functions. When you use the keyword “var” inside of a function, the variable that you are initializing is private to the function, and cannot be seen outside of that function. But if there are functions inside of this function, then those “inner” functions can “see” that variable, and that variable is said to be “in-scope”. Functions can “see” variables that are declared inside of them. They can also “see” any that are declared outside of them, but never those declared inside of functions that are nested in that function. This is scope in JavaScript.
_BRON: https://blog.kevinchisholm.com/javascript/difference-between-scope-and-context/_

## Context 

Context is related to objects. It refers to the object to which a function belongs. When you use the JavaScript “this” keyword, it refers to the object to which function belongs.
Scope refers to the visibility of variables, and content refers to the object to which a function belongs.

For example, inside of a function, when you say: “this.accoutNumber”, you are referring to the property “accoutNumber”, that belongs to the object to which that function belongs. If the object “foo” has a method called “bar”, when the JavaScript keyword “this” is used inside of “bar”, it refers to “foo”. If the function “bar” were executed in the global scope, then “this” refers to the window object (except in strict mode). It is important to keep in mind that by using the JavaScript call() or apply() methods, you can alter the context within which a function is executed. This, in-turn, changes the meaning of “this” inside of that function when it is executed.
_BRON: https://blog.kevinchisholm.com/javascript/difference-between-scope-and-context/_

## Hoisting

Functies en variabelen zijn hoisted (letterlijk: "getakeld" of "omhoog gehesen") in JavaScript. Hoisting is het gedrag in JavaScript waarbij declaraties naar het begin van een scope verplaatst worden (globale scope of de scope van de huidige functie).

Dit betekent dat men een functie of een variabele kan gebruiken vooraleer ze gedeclareerd is. Met andere woorden: een functie of een variabele kan geclareerd worden nadat ze al is gebruikt.

_Bron: https://developer.mozilla.org/nl/docs/Glossary/Hoisting_

Hoisting gebeurd niet bij function expressions!! Dit is fijn omdat er dan geen chaos ontstaat.


## Closure

## Browser (H13)

A network protocol describes a style of communication over a network. The Hypertext Transfer Protocol (HTTP) is a protocol for retrieving named resources (chunks of information, such as web pages or pictures).

TCP (Transmission Control Protocol) is a standard that defines how to establish and maintain a network conversation through which application programs can exchange data. TCP works with the Internet Protocol (IP), which defines how computers send packets of data to each other.

De server geeft aan naar welke poorten hij kan luisteren waardoor je kunt connecten met de client computer.

To become part of the Web, all you need to do is connect a machine to the Internet and have it listen on port 80 with the HTTP protocol so that other computers can ask it for documents. Each document on the Web is named by a Uniform Resource Locator (URL):

![Schermafbeelding 2020-03-10 om 14 01 07](https://user-images.githubusercontent.com/58260360/76314754-aee5ae00-62d7-11ea-9816-a416ca56dcef.png)

Hoe link je JS met HTML:
`<script src="code/hello.js"></script>`

## DOM (H14)

Elke tag is een node in de DOM.
Gebruik de DOM in JavaScript om html te manipuleren.

![Schermafbeelding 2020-02-27 om 09 43 09](https://user-images.githubusercontent.com/58260360/75426765-9a073300-5945-11ea-9c6a-ec519c5bd9b5.png)

Get elements by tagname (not id)
Get elements by tagname.span -> array

In theory, you could move anywhere in the tree using just these parent and child links. But JavaScript also gives you access to a number of additional convenience links. The firstChild and lastChild properties point to the first and last child elements or have the value null for nodes without children. Similarly, previousSibling and nextSibling point to adjacent nodes, which are nodes with the same parent that appear immediately before or after the node itself. For a first child, previousSibling will be null, and for a last child, nextSibling will be null.

There’s also the children property, which is like childNodes but contains only element (type 1) children, not other types of child nodes. This can be useful when you aren’t interested in text nodes

When dealing with a nested data structure like this one, recursive functions are often useful. The following function scans a document for text nodes containing a given string and returns true when it has found one:

```javascript
function talksAbout(node, string) {
  if (node.nodeType == Node.ELEMENT_NODE) {
    for (let i = 0; i < node.childNodes.length; i++) {
      if (talksAbout(node.childNodes[i], string)) {
        return true;
      }
    }
    return false;
  } else if (node.nodeType == Node.TEXT_NODE) {
    return node.nodeValue.indexOf(string) > -1;
  }
}

console.log(talksAbout(document.body, "book"));
// → true
```

## Recursive function

Het herhaalt zichzelf (een call naar zichzelf), dus die functie heeft sowieso een loop.
Het moet een end state (condition) hebben.

Als er geen childerens meer zijn dan moet de loop stoppen. Daar zit namelijk niks meer in.

``` javascript
  function recur(data, tries) {
      if(tries === 10) {
      return data;
   }
   if(!data) {
     data = [];
   }

    data.push(tries);
   
    return recur(data, tries +1);
  }

recur(null, 0)

```
## Promises

De Promise interface stelt een proxy voor een waarde voor die niet noodzakelijk gekend is op het ogenblik wanneer de promise (belofte) is gecreëerd. Het laat toe om handlers te associëren met het eventuele succes of falen van een asynchrone actie. Dit laat asynchrone methoden toe om waarden terug te geven zoals synchrone methoden: in plaats van de uiteindelijke waarde geeft een asynchrone methode een promise (belofte) terug die in de toekomst een waarde zal hebben.

![promises](https://user-images.githubusercontent.com/58260360/76312619-b86d1700-62d3-11ea-90e8-92c4e2429f27.png)

##### Voorbeeld
``` javascript
promise.then(function(result) {
  console.log("Promise worked");
}, function(err) {
  console.log("Something broke");
});
```
##### Uitleg
If promise was successful, a resolve will happen and the console will log Promise worked, otherwiseSomething broke. That state between resolve and reject where a response hasn’t been received is pending state. In short, there are 3 states to a promise:

 1.  pending: awaiting promise response
 2.  resolve : promise has successfully returned
 3.  reject: failure occurred

##### Ander voorbeeld

```javascript
const loadImage = url => {
  return new Promise(function(resolve, reject) {

    //Open a new XHR
    var request = new XMLHttpRequest();
    request.open('GET', url);

    // When the request loads, check whether it was successful
    request.onload = function() {
      if (request.status === 200) {
        // If successful, resolve the promise
        resolve(request.response);
      } else {
        // Otherwise, reject the promise
        reject(Error('An error occurred while loading image. error code:' + request.statusText));
      }
    };

    request.send();
  });

};
```

_BRON:[1] https://developer.mozilla.org/nl/docs/Web/JavaScript/Reference/Global_Objects/Promise_
_[2] https://codeburst.io/javascript-promises-explained-with-simple-real-life-analogies-dd6908092138_


## Higher order functions

A higher order function is a function that takes a function as an argument, or returns a function. Higher order function is in contrast to first order functions, which don’t take a function as an argument or return a function as output.

Earlier we saw examples of .map() and .filter(). Both of them take a function as an argument. They're both higher order functions.

```javascript
const censor = words => {
  const filtered = [];
  for (let i = 0, { length } = words; i < length; i++) {
    const word = words[i];
    if (word.length !== 4) filtered.push(word);
  }
  return filtered;
};censor(['oops', 'gasp', 'shout', 'sun']);
// [ 'shout', 'sun' ]
```
_Bron: https://medium.com/javascript-scene/higher-order-functions-composing-software-5365cf2cbe99_

Je hebt een outer en innerfunction.

```javascript
function greaterThen(number){
    return innerNumber => number > innerNumber


}
greaterThen10 = greaterThen(10);
greaterThen20 = greaterThen(20);

console.log(greaterThten10(12));
//true



var user = { preverence: 32}

greaterThen20(user.preverence);
//true

```



## Looping
The statements for loops provided in JavaScript are:

*    for statement
*    do...while statement:
```javascript

do {
  i = i + 1;
  result = result + i;
} while (i < 5);
```
*    while statement
*    labeled statement
*    break statement
*    continue statement
*    for...in statement -> loop door de keys van een object
*    for...of statement -> loop door de values van een object

_Bron: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Loops_and_iteration_

