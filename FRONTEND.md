### Progressive Enhancement

Progressive enhancement is een principe binnen webontwikkeling dat er voor zorgt dat websites en webapplicaties die moderne technologieën gebruiken toch zullen werken in browsers waarin deze functies niet worden ondersteund.

Bij progressive enhancement wordt van een website of webapplicatie eerst een basisversie ontwikkeld die volledig werkt voor bezoekers met verouderde browsers, functiebeperkingen, die surfen terwijl ze bepaalde technieken zoals JavaScript hebben uitgeschakeld, afwijkende apparaten en schermresoluties of met een trage verbinding. Extra functionaliteit die de gebruikservaring en de werking van de gebruikersinterface verrijkt wordt toegevoegd als laag bovenop de basisversie.

Informatie en basisfunctionaliteit dient beschikbaar te zijn in alle browsers en de hoeveelheid broncode wordt beperkt gehouden en semantisch opgesteld. Verbetering en verrijking van de layout en werking gebeurt met externe stylesheets en JavaScripts, op zo'n manier dat dit een goede werking van het basisproduct niet in de weg kan staan.

Het ontwikkelen van een basisversie zonder toeters en bellen, die optioneel wordt verrijkt, komt ten goede aan de toegankelijkheid en de gebruiksvriendelijkheid van een website. Doordat deze basisversie is gebaseerd op 'gewone' HTML zijn websites die uitgaan van progressive enhancement doorgaans ook beter geoptimaliseerd voor zoekmachines.

_BRON: https://www.marketingtermen.nl/begrip/progressive-enhancement_

Oftwel, wanneer je begint met het maken van een app/site, dan begin je eerst met correcte html, daarna pas je de css toe en wanneer deze werken, ga je je richten op js en daarna de backend.


### Scope 

### Context 

### Hoisting

### Closure

### DOM

Elke tag is een node in de DOM.
Gebruik de DOM in JavaScript om html te manipuleren.

![Schermafbeelding 2020-02-27 om 09 41 01](https://user-images.githubusercontent.com/58260360/75426589-4d235c80-5945-11ea-9553-0bd378963595.png)

![Schermafbeelding 2020-02-27 om 09 43 09](https://user-images.githubusercontent.com/58260360/75426765-9a073300-5945-11ea-9c6a-ec519c5bd9b5.png)

Get elements by tagname (not id)
Get elements by tagname.span -> array

### Recursive function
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

