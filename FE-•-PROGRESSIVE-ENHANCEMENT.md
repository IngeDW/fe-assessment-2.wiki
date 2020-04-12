# Progressive Enhancement

## Wat zegt internet over PE?
Progressive enhancement is een principe binnen webontwikkeling dat er voor zorgt dat websites en webapplicaties die moderne technologieën gebruiken toch zullen werken in browsers waarin deze functies niet worden ondersteund.

Bij progressive enhancement wordt van een website of webapplicatie eerst een basisversie ontwikkeld die volledig werkt voor bezoekers met verouderde browsers, functiebeperkingen, die surfen terwijl ze bepaalde technieken zoals JavaScript hebben uitgeschakeld, afwijkende apparaten en schermresoluties of met een trage verbinding. Extra functionaliteit die de gebruikservaring en de werking van de gebruikersinterface verrijkt wordt toegevoegd als laag bovenop de basisversie.

Informatie en basisfunctionaliteit dient beschikbaar te zijn in alle browsers en de hoeveelheid broncode wordt beperkt gehouden en semantisch opgesteld. Verbetering en verrijking van de layout en werking gebeurt met externe stylesheets en JavaScripts, op zo'n manier dat dit een goede werking van het basisproduct niet in de weg kan staan.

Het ontwikkelen van een basisversie zonder toeters en bellen, die optioneel wordt verrijkt, komt ten goede aan de toegankelijkheid en de gebruiksvriendelijkheid van een website. Doordat deze basisversie is gebaseerd op 'gewone' HTML zijn websites die uitgaan van progressive enhancement doorgaans ook beter geoptimaliseerd voor zoekmachines.

BRON: 
Wat is progressive enhancement? (z.d.). Geraadpleegd op 26 maart 2020, van https://www.marketingtermen.nl/begrip/progressive-enhancement

## Mijn opvatting
Wanneer je begint met het maken van een app/site, begin je eerst met correcte html. Werkt dit voor de gebruiker? Pas dan de styling in je CSS toe. Is het nog steeds te gebruiken? Ga dan verder met JavaScript.

Wanneer mensen geen JavaScript kunnen uitvoeren in de browser en misschien zelfs geen CSS, dan moet je site het nog steeds kunnen doen! Met de basis van HTML kan de gebruiker namelijk nog steeds een formulier invullen en dingen opvragen. Het is belangrijk dat we ook denken aan deze mensen zodat je site optimaal kan worden gebruikt. Ook verouderde browsers moeten je site kunnen ondersteunen. Twijfel je of iets werkt of wil je weten in welke browsers je iets kan gebruiken? Check dit op: https://caniuse.com/:

![caniuse](https://user-images.githubusercontent.com/58260360/77660389-8b7a5e80-6f79-11ea-98fd-f21109a983f7.png)



## HTML
### Scroll naar het formulier
Om het in HTML soepel te laten werken, wilde ik wanneer je op de knop drukt om je profiel aan te maken, je naar het form toe scrollt.

In deze afbeelding is de bovenkant van mijn html pagina te zien. Wanneer je op de knop drukt om een profiel aan te maken, scroll je automatisch naar het formulier. Dit doe ik door de knop te linken met het id van het formulier:

```html
<a href='#scrollToForm'> Maak een profiel aan </a>
<legend id='scrollToForm'> Meld je aan </legend>
```

De afbeelding van het blauwe kruis gebruik ik om het formulier in CSS weg te klikken. Dit is iets waar je in HTMl even over heen kunt kijken en dus geen doen heeft.

![wiki-PE-scroll](https://user-images.githubusercontent.com/58260360/77658447-02622800-6f77-11ea-8625-e0f1f03a1d51.png)


### Required
In het formulier gebruik ik **required** om aan te geven dat een veld moet worden ingevuld.

```html
<label from='email'> E-mail </label>
<input id='email' type="email" required>
```

## HTML + CSS
Met CSS ga ik de styling doen voor de app. Dit zorgt voor een fijne UI/UX met knoppen die aantrekkelijk zijn en een form met een progressiebar!

Omdat ik de css ook heb gemanipuleerd met JavaScript moest ik dit ook werkend krijgen zonder JavaScript. 

Dit heb ik opgelost door de positie van het formulier naar beneden te drukken en door de knop die naar het formulier leidt een scroll ding mee te geven.

## HTML + CSS + JS
Met JavaScript ga ik de UX nog meer verbeteren. De knop 'maak profiel aan' gaat er met JS voor zorgen dat de intro tekst weggaat en het formulier tevoorschijn komt. 