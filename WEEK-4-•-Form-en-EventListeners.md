## Front-end

Voor EventListeners gebruik je geen anonieme functies, maar declareer je ze eerst zodat ze een reverence krijgen in je geheugen om ze zo makkelijk aan te sturen en te verwijderen. Sluit EventListeners altijd af!
Functie in variabele plaatsen.

Event stuurt callback (setTimeout = API) naar browser -> **Asynchrones programming**

Daardoor kan JavaScript blijven uitvoeren.


Debouncing

Hoelang heb je de toets niet ingedrukt in (200) miliseconden. Handig voor autocompleet. Is de gebruiker klaar met typen dan...

```javascript
<textarea>Type something here...</textarea>
<script>
  let textarea = document.querySelector("textarea");
  let timeout;
  textarea.addEventListener("input", () => {
    clearTimeout(timeout);
    timeout = setTimeout(() => console.log("Typed!"), 500);
  });
</script>
```

***

## Promises

V  Resolved -> then (goed)

X  Reject -> catch (error handeling)





