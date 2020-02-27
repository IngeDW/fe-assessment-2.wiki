## FRONTEND

Elke tag is een node in de DOM.
Gebruik de DOM in JavaScript om html te manipuleren.

![Schermafbeelding 2020-02-27 om 09 41 01](https://user-images.githubusercontent.com/58260360/75426589-4d235c80-5945-11ea-9553-0bd378963595.png)

![Schermafbeelding 2020-02-27 om 09 43 09](https://user-images.githubusercontent.com/58260360/75426765-9a073300-5945-11ea-9c6a-ec519c5bd9b5.png)

Get elements by tagname (not id)
Get elements by tagname.span -> array

## Recursive function
Het herhaalt zichzelf (een call naar zichzelf), dus die functie heeft sowieso een loop.
Het moet een end state (condition) hebben.

Als er geen childerens meer zijn dan moet de loop stoppen. Daar zit namelijk niks meer in.

```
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

lmlm