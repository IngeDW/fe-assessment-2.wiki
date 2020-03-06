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


***

## Linting

Lint, or a linter, is a tool that analyzes source code to flag programming errors, bugs, stylistic errors, and suspicious constructs. They started with those simple checks, but nowadays, they are getting more and more sophisticated. They perform Static Analysis, enforce configuration flags, check for compliance with a given style-guide or security rule, and a lot more.

#### Static Analysis

Static Analysis means that automated software runs through your code source without executing it. It statically checks for potential bugs, memory leaks, and any other check that may be useful.

#### Code standardizing

Standardizing your code is a great way to move the conversation to a more productive level. Having a guideline and running linters against the codebase avoids aesthetical changes in your pull request, like replacing all tabs for spaces, indenting a variable assignment, or even line breaks after a given number of characters.

### Benefits of linting
* It improves code review discussion level
* Makes code look like written by a single person
* Gives visibility of your codebase health
* Spreads awareness and ownership over code quality

### Examples of linters

There are a vast number of linters out there. Depending on the programming language, there are even more than one linters for each job. For instance, for the Go programming language, there are ktlint and detekt. Both perform a similar job. The same happens to eslint, a linter designed for JavaScript. It works very similar to tslint or jshint.

#### Linters focused on Security

*    Brakeman for Ruby
*    Bandit for Python
*    Node Security for JavaScript

#### Linters focused on the style guide and coding conventions

*    CSSLint. SCSS Lint and Sass Lint for Cascading Style Sheet
*    Gofmt for Go language
*    Swiftlint for Switft
*    rustfmt for Rust

#### Linters for Static Analysis

*    pep8 for Python
*    Phan for PHP
*    kibit for Clojure, ClojureScript, cljx, and other Clojure variants.

## Conclusion

Linters help you get more productive and save you time and money. They drive your team to better decisions (those oriented by data) and share ownership over the quality.

At SourceLevel, we support lots of linters. They run against each pull request open and comment on the proper line and file the found issues. It increases developers’ productivity and effectiveness.

We call it automation of code review. Each repository can have its configuration file and then have pull requests reviewed according to chosen style-guide rules.

In other words, SourceLevel does the tedious part of code review. It also provides you a friendly dashboard with charts showing the results throughout your product’s lifecycle.



Bron: https://sourcelevel.io/blog/what-is-a-linter-and-why-your-team-should-use-it
