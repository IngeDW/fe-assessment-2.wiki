## Progressive Enhancement

Progressive enhancement is een principe binnen webontwikkeling dat er voor zorgt dat websites en webapplicaties die moderne technologieën gebruiken toch zullen werken in browsers waarin deze functies niet worden ondersteund.

Bij progressive enhancement wordt van een website of webapplicatie eerst een basisversie ontwikkeld die volledig werkt voor bezoekers met verouderde browsers, functiebeperkingen, die surfen terwijl ze bepaalde technieken zoals JavaScript hebben uitgeschakeld, afwijkende apparaten en schermresoluties of met een trage verbinding. Extra functionaliteit die de gebruikservaring en de werking van de gebruikersinterface verrijkt wordt toegevoegd als laag bovenop de basisversie.

Informatie en basisfunctionaliteit dient beschikbaar te zijn in alle browsers en de hoeveelheid broncode wordt beperkt gehouden en semantisch opgesteld. Verbetering en verrijking van de layout en werking gebeurt met externe stylesheets en JavaScripts, op zo'n manier dat dit een goede werking van het basisproduct niet in de weg kan staan.

Het ontwikkelen van een basisversie zonder toeters en bellen, die optioneel wordt verrijkt, komt ten goede aan de toegankelijkheid en de gebruiksvriendelijkheid van een website. Doordat deze basisversie is gebaseerd op 'gewone' HTML zijn websites die uitgaan van progressive enhancement doorgaans ook beter geoptimaliseerd voor zoekmachines.

_BRON: https://www.marketingtermen.nl/begrip/progressive-enhancement_

Oftwel, wanneer je begint met het maken van een app/site, dan begin je eerst met correcte html, daarna pas je de css toe en wanneer deze werken, ga je je richten op js en daarna de backend.


## Scope 

## Context 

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