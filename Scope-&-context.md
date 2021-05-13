# Scope
The scope determines the accessibility of variables. If a variable is declared inside a function, it is only accessible inside that function. If you try to access that variable outside the function, the result will be simply be 'undefined'.

```js
function localScope() {
  var local = "You can access me from inside the variable";
  console.log(local); // "You can access me from inside the variable"
}

console.log(local); // "Undefined"
```
In the code above, you can see an example of a local variable. This means the variable was declared inside a function and cannot be accessed outside it.  
If you were to run this code, the first `console.log(local)` will show the right content of the variable 'local'. The second one however, is outside the function and will therefore show 'undefined' in the console.

A variable declared outside of a function is a global variable, meaning that it can be accessed from outside and inside any function.

```js
var global = "You can access me from anywhere";
function globalScope() {
  console.log(global); // "You can access me from anywhere"
}

console.log(global); // "You can access me from anywhere"
```

As you can see, both console logs are now able to access the variable, since it is now outside the function. 

## Sources
* JavaScript Scope. (z.d.). https://www.w3schools.com/js/js_scope.asp

# Context


## Bronnen
* freeCodeCamp.org. (2020, 1 juni). How to understand the keyword this and context in JavaScript. https://www.freecodecamp.org/news/how-to-understand-the-keyword-this-and-context-in-javascript-cd624c6b74b8/