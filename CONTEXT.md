### Uitleg
Context is gerelateerd aan objecten.

### Voorbeeld

```js
const profile = {
    name: 'Inge',
    age: 22,
    place: 'Egmond',
    message: function(){
        return `${this.name} is ${this.age} years old and lives in ${this.place}!`;
    },
};

console.log(profile.message());
```
In dit voorbeeld gebruik ik ook Template literals, dat zijn strings met daar binnengesloten een expressie `${this.place}`. In vergelijk met `return this.name + ' is ' + this.age + ' years old and lives in ' + this.place + '.';` scheelt het veel tekens en voorkom je mogelijke syntax en spatie fouten.


Context is related to objects. It refers to the object to which a function belongs. When you use the JavaScript “this” keyword, it refers to the object to which function belongs. Scope refers to the visibility of variables, and content refers to the object to which a function belongs.

For example, inside of a function, when you say: “this.accoutNumber”, you are referring to the property “accoutNumber”, that belongs to the object to which that function belongs. If the object “foo” has a method called “bar”, when the JavaScript keyword “this” is used inside of “bar”, it refers to “foo”. If the function “bar” were executed in the global scope, then “this” refers to the window object (except in strict mode). It is important to keep in mind that by using the JavaScript call() or apply() methods, you can alter the context within which a function is executed. This, in-turn, changes the meaning of “this” inside of that function when it is executed. BRON: https://blog.kevinchisholm.com/javascript/difference-between-scope-and-context/