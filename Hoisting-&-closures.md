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

## Sources  
* Ram, P. (2019, 29 augustus). A simple guide to help you understand closures in JavaScript. https://medium.com/@prashantramnyc/javascript-closures-simplified-d0d23fa06ba4