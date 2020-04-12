# Progressive Enhancement

### Wat is PE
Progressive enhancement is een principe binnen webontwikkeling dat er voor zorgt dat websites en webapplicaties die moderne technologieën gebruiken toch zullen werken in browsers waarin deze functies niet worden ondersteund.

Bij progressive enhancement wordt van een website of webapplicatie eerst een basisversie ontwikkeld die volledig werkt voor bezoekers met verouderde browsers, functiebeperkingen, die surfen terwijl ze bepaalde technieken zoals JavaScript hebben uitgeschakeld, afwijkende apparaten en schermresoluties of met een trage verbinding. Extra functionaliteit die de gebruikservaring en de werking van de gebruikersinterface verrijkt wordt toegevoegd als laag bovenop de basisversie.

Informatie en basisfunctionaliteit dient beschikbaar te zijn in alle browsers en de hoeveelheid broncode wordt beperkt gehouden en semantisch opgesteld. Verbetering en verrijking van de layout en werking gebeurt met externe stylesheets en JavaScripts, op zo'n manier dat dit een goede werking van het basisproduct niet in de weg kan staan.

Het ontwikkelen van een basisversie zonder toeters en bellen, die optioneel wordt verrijkt, komt ten goede aan de toegankelijkheid en de gebruiksvriendelijkheid van een website. Doordat deze basisversie is gebaseerd op 'gewone' HTML zijn websites die uitgaan van progressive enhancement doorgaans ook beter geoptimaliseerd voor zoekmachines.

### De PE-strategie bestaat dus uit de volgende kernprincipes:
* De basis content moet toegankelijk zijn in alle web browsers
* De basis functionaliteiten moeten toegankelijk zijn in alle web browsers
* De semantische markup moet alle content bevatten die nodig is om de web app te gebruiken
* De lay-out wordt geleverd door extern gekoppelde CSS, dus niet in de html of JavaScript
* Het gedrag/interactie wordt geleverd door extern gekoppelde JavaScript
* Voorkeuren van webbrowsers van eindgebruikers worden gerespecteerd

### Fonts
Het gebruiken van lettertypes van internet heeft ook te maken met Progressive Enhancement. Wanneer de gebruiker zich op een traag netwerk met een zware site bevindt, verslechteren ze zeker de gebruikerservaring. In deze situatie moet het systeemlettertype worden gebruikt als terugval om inhoud weer te geven en kan het worden gewijzigd in een weblettertype wanneer ze worden geladen. Het weergeven van de content is belangrijker dan wachten op het juiste font. Daarom kies je naast het font dat je graag wilt, ook een default lettertype (kies uit: sans-serif, serif, monospace, cursive en fantasy).

`font-family: 'Source Sans Pro', sans-serif;`

### Waarom PE
* Sterke fundering qua content
* Stabiliteit in elke browser
* Toegankelijk voor iedereen en overal


### Hoe ga je te werk
Wanneer je begint met het maken van een app/site, begin je eerst met correcte html. Werkt dit voor de gebruiker? Pas dan de styling in je CSS toe. Is het nog steeds te gebruiken? Ga dan verder met JavaScript. Belangrijk is ook dat je regelmatig checkt of het nog steeds te gebruiken is zonder JavaScript, omdat je met JavaScript ook de CSS kan manipuleren.

### Can I Use
Wanneer mensen geen JavaScript kunnen uitvoeren in de browser en misschien zelfs geen CSS, dan moet je site het nog steeds kunnen doen! Met de basis van HTML kan de gebruiker namelijk nog steeds een formulier invullen en dingen opvragen. Het is belangrijk dat we ook denken aan deze mensen zodat je site optimaal kan worden gebruikt. Ook verouderde browsers moeten je site kunnen ondersteunen. Twijfel je of iets werkt of wil je weten in welke browsers je iets kan gebruiken? Check dit op: https://caniuse.com/:

![caniuse](https://user-images.githubusercontent.com/58260360/79067973-a9f39000-7cc3-11ea-8571-32464ad95fff.png)



# Toepassing in mijn feature

## HTML, CSS en JS

Wanneer alle componenten werken, ziet de gebruiker een intro tekst met een knop 'maak profiel aan'. Deze knop zorgt er met JavaScript voor dat de intro tekst weggaat en dat het formulier verschijnt. Wanneer de gebruiker op het kruis klikt, gaat het formulier weg en zal de intro tekst weer zichtbaar zijn.

![html-css-js](https://user-images.githubusercontent.com/58260360/79067969-a6600900-7cc3-11ea-93fe-da8fa9fae0ef.png)

![html-css-js –2](https://user-images.githubusercontent.com/58260360/79067967-a2cc8200-7cc3-11ea-9e4a-48e9a3e75c54.png)

## HTML en CSS (zonder JS)
Met CSS doe ik de styling voor de app. Dit zorgt voor een fijne UI/UX met knoppen die aantrekkelijk zijn en een formulier met een progressie bar! De progressie bar gebruikt geen JavaScript en is dus heel toegankelijk. De CSS manipuleer ik met JavaScript dus wanneer de JavaScript uit staat moest ik aanpassingen doen om het nog steeds te laten doen werken. De intro tekst en het formulier overlapten elkaar namelijk. Ik heb er voor gekozen om het formulier meer naar beneden te positioneren. Klik op de knop 'maak profiel aan' waardoor de browser naar beneden scrolt naar het formulier.

![html-css](https://user-images.githubusercontent.com/58260360/79067966-a19b5500-7cc3-11ea-80e9-bd252872573b.png)



## HTML (zonder CSS en JS)
Om het in HTML soepel te laten werken, wilde ik wanneer je op de knop drukt om je profiel aan te maken, je naar het formulier toe scrolt.

In deze afbeelding is de bovenkant van mijn html pagina te zien. Wanneer je op de knop drukt om een profiel aan te maken, scrol je automatisch naar het formulier. Dit doe ik door de knop te linken met het id van het formulier:

```html
<a href='#scrollToForm'> Maak een profiel aan </a>
<legend id='scrollToForm'> Meld je aan </legend>
```

De afbeelding van het blauwe kruis gebruik ik om het formulier in CSS weg te klikken. Dit is iets waar je in HTML even over heen kunt kijken.

![html](https://user-images.githubusercontent.com/58260360/79067965-a102be80-7cc3-11ea-8311-0358d93ee1e6.png)
![html – 2](https://user-images.githubusercontent.com/58260360/79067963-a06a2800-7cc3-11ea-8fd7-f1d24fbd643b.png)

In het formulier gebruik ik **required** om aan te geven dat een veld moet worden ingevuld. Dit wordt dus niet gedaan met JavaScript maar in de basis van HTML.

```html
<label from='email'> E-mail </label>
<input id='email' type="email" required>
```


# BRONNEN: 
* Wat is progressive enhancement? (z.d.). Geraadpleegd op 26 maart 2020, van https://www.marketingtermen.nl/begrip/progressive-enhancement
* What is Progressive Enhancement, and why it matters. (2018, 7 november). Geraadpleegd op 12 april 2020, van https://www.freecodecamp.org/news/what-is-progressive-enhancement-and-why-it-matters-e80c7aaf834a/
