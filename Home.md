# Welcome to the SpiralQuery documentation!
## Base functions:
There are **2** base functions:
`$();` and `timeout();`.
`$();` receives one argument, you can use the same string syntax as you would use on `document.querySelectorAll()`, but it returns a new `ElementCollection()`.
### What's an `ElementCollection()`?
A `ElementCollection` it's a class, that extends Array.
It have some more methods.
### What about `timeout()`?
It is a function wich returns a `Promise`
```js
export function timeout(ms) {
    return new Promise(resolve => setTimeout(resolve, ms));
}
```
It resolves when a miliseconds number input ends. For example
```js
async() => {
await timeout(2000);
$('h1').text('Hi! Thanks for waiting 2 seconds (2000ms)!');
}
```
This code will wait 2 seconds (2000ms) and then it will continue.
# The `ElementCollection` methods.
It's methods are:
```js
text(string); // If argument provided, sets element(s) innerText to it, else, returns element(s) innerText. If ElementCollection has only 1 item, returns string, else, returns array with every string
html(string); // If argument provided, sets element(s) innerHTML to it, else, returns element(s) innerHTML. If ElementCollection has only 1 item, returns string, else, returns array with every string
addClass(string); // Adds given class to the element(s).
removeClass(string); // Removes given class from the element(s).
toggleClass(string); // Toggles a class to the element(s).
hasClass(class); // Returns true if element(s) has given class, else, returns false. As other methods, if it's one element, returns the value, if there are various elements, returns an array with each value.
on(eventstring, callbackOrSelector, fallbackCallback); // Adds an event listener to the element(s)
off(eventFunction, callbackOrSelector, fallbackCallback) // Removes an event listener from the element(s).
ready(callback); // Run callback if ready, if its not, waits for it to be ready.
css(option, value); // If no option or value given, returns element(s) style, if option is given but value isn't, returns option value, if every arg is given, sets option to value.
value(setter); // If given, sets elements value to setter, else, returns it.
attr(atribute, setter) // If setter is given, sets given attribute to given setter, else, returns the given atribute.
append(elementcol); // Appends a ElementCollection to the element(s).
add(...elements); // Creates a ElementCollection with given element(s).
children(); // Returns ElementCollection with element(s) children.
child(childnumber); // If childnumber is given, returns element child with that number. Else, returns the first element child.
nodeChild(childnumber); // If childnumber is given, returns node child (including text) with that number. Else, returns the first node child (commonly text content).
next(); // Returns ElementCollection with the next element (if exists).
prev(); // Returns ElementCollection with the previous element (if exists).
first(); // Returns first element on ElementCollection.
last(); // Returns last element on ElementCollection.
```