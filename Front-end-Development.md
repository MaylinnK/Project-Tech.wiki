## Progressive enhancement
Progressive enhancement houdt in dat je je website opbouwt uit 3 lagen, HTML>CSS>JS. De website moet met de eerste laag, dus alleen de HTML, al helemaal functioneel zijn. Dit betekent dat je van tevoren moet uitplannen hoe je je website gaat opbouwen uit HTML.

Je begint dus met alleen HTML

![Alleen HTML](https://cloud.netlifyusercontent.com/assets/344dbf88-fdf9-42bb-adb4-46f01eedd629/3b06332d-a48a-4a05-a4d8-a66a47d8338b/navigation-1.png)

Daarna voeg je de CSS toe om het er visueel beter uit te laten zien.

![Alleen CSS](https://cloud.netlifyusercontent.com/assets/344dbf88-fdf9-42bb-adb4-46f01eedd629/b6ae8154-8848-43b2-b036-2dcf9aa68c61/navigation-2.png)

Uiteindelijk gebruik je JS om de usability van de website te verbeteren.

![Met JS](https://cloud.netlifyusercontent.com/assets/344dbf88-fdf9-42bb-adb4-46f01eedd629/e7c971e6-8df6-4646-8076-4ae635cb3f48/navigation-3.png)

Het voordeel van progressive enhancement is dat je een sterke, functionele basis hebt van de website. Als er dus iets mis gaat bij het stylen of het maken van complexere interfaces, dan kun je altijd terugvallen op deze basis.
Ook weet je op deze manier zeker dat het belangrijkste gedeelte van de website zichtbaar is en werkt op alle browsers, namelijk de content. Zo kun je dus in één keer de code schrijven voor alle browsers en hoef je niet aparte code per browser te schrijven om ervoor te zorgen dat het goed werkt.
De website is ook met toetsenbord of screenreader gemakkelijk te gebruiken.

**Bronnen:**

-Progressive Enhancement: What It Is, And How To Use It? (2009, 22 april). Geraadpleegd van https://www.smashingmagazine.com/2009/04/progressive-enhancement-what-it-is-and-how-to-use-it/

-February 11, B. W. C. O. (2018, 19 november). Progressive Enhancement 101: Overview and Best Practices. Geraadpleegd van https://www.webfx.com/blog/web-design/progressive-enhancement/

## Chapter 4: 'Data Structures: Objects and Arrays'
**Arrays**

Data type to store sequences of values. First index is 0.

let listOfNumbers = [2, 3, 5, 7, 11];  
console.log(listOfNumbers[2]);  
// → 5

myString.lenth = Lenth of a string  
myString.value = Property(ies) of myString

***

if (validBindingName == 'true') {  
  value.propertyName;  
}

else if (validBindingName == 'false') {  
  value["Property Name"];  
}

***

array.push(5) = add '5' to the end of the array  
array.pop() = remove last value in array

Object values can be changed  
Var cant have a block scope  
Let can have a block scope

***

const:  
const score = {visitors: 0, home: 0};  
// This is okay  
score.visitors = 1;  
// This isn't allowed  
score = {visitors: 1, home: 1};  

***

let todoList = [];  
function remember(task) {  
  todoList.push(task);  
}

function getTask() {  
  return todoList.shift();  
}

function rememberUrgently(task) {  
  todoList.unshift(task);  
}

remember(task) = add task to start of array  
getTask() = get and remove first task in array  
rememberUrgently(task) = add task to end of array

***

console.log([1, 2, 3, 2, 1].indexOf(2));  
// → 1  
console.log([1, 2, 3, 2, 1].lastIndexOf(2));  
// → 3  
console.log([0, 1, 2, 3, 4].slice(2, 4));  
// → [2, 3]  
console.log([0, 1, 2, 3, 4].slice(2));  
// → [2, 3, 4]  

.indexOf() / lastIndexOf() = will return index of where the given value was found in the array, or -1 if it wasnt found.  
.slice() = will return all elements between the given start and end indexes. Start is included, end is not.

console.log("one two three".indexOf("ee"));  
// → 11

***


console.log("  okay \n ".trim());
// → okay

.trim removes whitespaces

***

console.log(String(6).padStart(3, "0"));
// → 006


## Chapter 13: 'Data Structures: Objects and Arrays