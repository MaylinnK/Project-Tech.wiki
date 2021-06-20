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

### Function scope & block scope
A local scope can be either a function scope or a block scope. A function scope is exactly what the name says, it's the scope inside of a function's curly brackets.

```js
function scope() {
  // This is a function scope
}
```

A block scope is the scope inside the curly brackets of an if-statement or a for loop. 

```js
if (3 == '3') {
  // This is a block scope
}
```

Another difference between these two scopes is how certain variables behave inside these scopes. For example, var has a function scope. This means if it is declared inside of a function, it will not exist outside of it. So if you try to access a var from outside the function it was declared in, you will get a reference error. 

```js
function scope() {
  var functionScope = "I have a function scope";
}
functionScope; // ReferenceError: functionScope is not defined (in this scope)
```

However, because var has a function scope, it will not be 'contained' inside a block scope. If you declare a var inside a block scope, it will instead be considered a global variable. Meaning it will be accessible from outside that block scope.

```js
if (1 == 1) {
  var functionScope = "I have a function scope";
}
console.log(functionScope) // "I have a function scope"
```

With ES6 we got a new way of declaring variables with const and let. Const and let both have block scopes, so if u were to run the same if-statement above with a let instead of a var, the console.log would give undefined. This is because a let has a block scope, so it is 'contained' inside the if-statement and does not exist outside it.  
So when choosing how to define a variable, it's best to choose between const or let, because those two have a block scope. This means it will be less likely to become buggy when writing many different variables, because the ones inside if-statements will not exist outside the statement, which is how it should be.  
Whether you pick const or let depends on whether the variable will change later on. A cont is a constant variable, meaning the value can't be rewritten.  
So let's say you want to do something like this:

```js
let rewrite = 1;
  if (1 == 1){
    rewrite = 2
  }
```

You have to do this with a let, as a const will not let you rewrite its value.

## Sources
* JavaScript Scope. (z.d.). https://www.w3schools.com/js/js_scope.asp
* Buna, S. (2016, December 8). Function scopes and block scopes in javascript. JSComplete. https://medium.com/edge-coders/function-scopes-and-block-scopes-in-javascript-25bbd7f293d7
* Cardillo, J. (2018, June 21). The Difference Between Function and Block Scope in JavaScript. Medium. https://josephcardillo.medium.com/the-difference-between-function-and-block-scope-in-javascript-4296b2322abe


# Context
Context is the object in which a function is executed. You can refer to this context with `this`.  
If you use `this` in a function that is executed in the global context, it will refer to the `window` object.
If you use it in a function that's executed in an object though, it will refer to that object.

```js
const drinks = [
  {
    name: 'Coffee',
    addictive: true,
    info: function() {
      console.log(`${this.name} is ${this.addictive ? '' : 'not '} addictive.`) // "Coffee is addictive"
    },
  },
  {
    name: 'Celery Juice',
    addictive: false,
    info: function() {
      console.log(`${this.name} is ${this.addictive ? '' : 'not '} addictive.`) // "Celery Juice is not addictive"
    },
  },
]

```

Here you can see `this` is being used in functions that are inside objects. It refers to the `name` and `addictive` inside the function's respective objects.

### Call, apply and bind methods
When working with `this`, there's certain methods you can use to decide what `this` should refer to. Using the `call()` and `apply()` methods when activating a function will allow you to bind an object to a function and will instantly run the function. You can also give a value to the function's parameter. The `call()` method accepts both arrays and as well as single parameter value, while `apply()` will only accept arrays.

```js
const user = { 
    playstyle: "competitive",
    level: 47,
}

function displayDetails(username) {
    console.log("User " + username + " is a level " this.level + ", "+ this.playstyle +" player.");
}

displayDetails.call(user, "RiiKyuu"); // User RiiKyuu is a level 47, competitive player.

```
In this example you can see how the `call()` method works. First it calls on the function, then it refers to the object that `this` will refer to. Lastly it will accept a value for the username parameter. If I had used `apply()` instead, I would've had to write `["RiiKyuu"]` instead.  

```js
const user = { 
    playstyle: "competitive",
    level: 47,

    function displayDetails(username) {
        console.log("User " + username + " is a level " this.level + ", "+ this.playstyle +" player.");
    }
}

const userDetails = user.displayDetails.call(user, "RiiKyuu");

userDetails; // User RiiKyuu is a level 47, competitive player.

```

The `bind()` method will bind an object to a function, same as the `call()` and `apply()` methods, however it won't run the code. This method can be used to bind an object to a function so you can easily activate it later.

## Sources
* Goldberg, O. (2018, July 3). Javascript: call(), apply() and bind() - Omer Goldberg. Medium. https://medium.com/@omergoldberg/javascript-call-apply-and-bind-e5c27301f7bb
* Learn & Solve : call(), apply() and bind() methods in JavaScript. (n.d.). CodinGame. Retrieved June 20, 2021, from https://www.codingame.com/playgrounds/9799/learn-solve-call-apply-and-bind-methods-in-javascript
* freeCodeCamp.org. (2020, 1 juni). How to understand the keyword this and context in JavaScript. https://www.freecodecamp.org/news/how-to-understand-the-keyword-this-and-context-in-javascript-cd624c6b74b8/  
* Understanding Context in JavaScript - Object Literals. (2021b, 10 februari). https://blog.kevinchisholm.com/javascript/context-object-literals/