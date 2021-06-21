# Hoisting
In Javascript, hoisting is where variables and function declarations are moved to the top of their scope. However, _only_ their declarations are moved to the top, not their assignment/initialisation.

### Variables
```js
function hoist() {
  console.log(message);
  var message='Hello world!'
}

hoist(); // Ouput: undefined
```

Take this example, the `var message` is the declaration, which gets hoisted up. The assignment however, `='Hello world!'`, stays where it was written.  
In the code below, you can see how the code is interpreted after running it.

```js
function hoist() {
  var message;
  console.log(message);
  message='Hello world!'
}

hoist(); // Ouput: undefined
```
As you can see, the declaration is hoisted to the top, but the assignment stays under the console log. This results in 'undefined' because at the time the console log tries to read the value of the variable, it has none yet.

### Const and let

In ES6, we use const and let instead of var. When replacing the var in the above code with let, it will give us a different result.

```js
function hoist() {
  console.log(message);
  let message='Hello world!'
}

hoist(); // Output: ReferenceError: message is not defined
```

As you can see, instead of simply saying undefined, it gives us a reference error. It can read the variable message, which was hoisted to the top, but not the value. The order in which the variable was declared and initialized is what causes the error. In order to avoid the error, the best thing to do is to declare your `let` at the start and assign the value later.

```js
function hoist() {
  let message;

  console.log(message);
  message='Hello world!'
}

hoist(); // Ouput: undefined
```

Now the function will simply give undefined instead of a reference error, as it has been declared already, but simply has no value yet.  
When using a const, the same rules apply. The only difference is that you must declare and initialize the variable from the start, so before calling it. This is because the const is a constant variable, so it's value shouldn't be changed later in the document.


### Functions
Just like variable declarations, function declarations are also hoisted up.

```js
hoisted(); // Output: "This function has been hoisted."

function hoisted() {
  console.log('This function has been hoisted.');
};
```


## Sources
* Wakio, M. (2021, 25 april). Understanding Hoisting in JavaScript. https://www.digitalocean.com/community/tutorials/understanding-hoisting-in-javascript
* JavaScript Hoisting. (z.d.). https://www.w3schools.com/js/js_hoisting.asp

# Closures
Closure in Javascript is a feature where an inner function has access to any variables in outer scopes.

```js
var firstWord = "Hello";

function greet() {
  var secondWord = "world"
  function combine() {
    console.log(firstWord + secondWord + "!") // "Hello world!"
  }
  combine();
}
greet();
```
In this example you can see how the inner function can access any variables from outer scopes.  
Variables created inside a function only exist while the function is being executed. Hence, an outer function cannot access variables of an inner function, as that function's variable hasn't been created yet.  
An inner function can access outer function's variables, as that outer function is still running at that time. Once the functions end, the variables of both functions will no longer exist.  
This is useful because it prevents code outside the function from calling on or affecting the variables declared inside the function. This means closures are a way to help you prevent bugs in your code.  
Another example of why closures are useful:

```js
function updateClickCount() {
     let counter = 0;
     ++counter;
 }
```
In this example you see the variable counter is declared and initialized with the value 0. The `++counter` updates the counter value. The problem with this example is that every time you activate the function to increase the value of counter, the variable is remade and the value is reset to 0 again.
To fix this, you could put counter as a global variable, but that would mean any other script can access it.  
This would be a better solution:

```js
function countWrapper() {
     let counter = 0;
     function updateClickCount() {
         ++counter;
         // Do something with counter
     }
     updateClickCount();
     return counter;
 }
```
This way, the code that updates the counter variable is its own function and can run seperately without resetting the value of the  counter. The only problem is that you still have to activate the countWrapper, which means the counter will still reset.

```js
 var updateClickCount = (function(){
     let counter = 0;

     return function(){
         ++counter;
     }
 })();
```
With this code, the outer function will self-invoke once. Calling on the updateClickCount variable will activate the inner function and increase the counter by 1 every time it's activated.

## Sources  
* Ram, P. (2019, 29 augustus). A simple guide to help you understand closures in JavaScript. https://medium.com/@prashantramnyc/javascript-closures-simplified-d0d23fa06ba4
* What is a practical use for a closure in JavaScript? (2010, April 28). Stack Overflow. https://stackoverflow.com/questions/2728278/what-is-a-practical-use-for-a-closure-in-javascript