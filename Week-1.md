# Front-end

## Week 1

### Progressive enhancement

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



### Chapter 4: 'Data Structures: Objects and Arrays'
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



### Chapter 13: 'JavaScript and the Browser'

1950: Computer networks were created. Computers exchanged data through cable connection.  
1980: Internet was created.  
Network protocols describe styles of communication over a network.  
-Sending emails  
-Fetching emails  
-Sharing files  
-Controlling infected computers

HTTP = HyperText Transfer Protocol  
protocol for receiving named resources such as web pages, pictures or information.  
GET /index.html HTTP/1.1  
Requester has to request using the name of the resource and version of the protocol.

TCP = Transmission Control Protocol  
If a computer sends an email, the sending computer is the _client_. The client connects to the receiving computer through a port. The receiving computer is called the _server_. The email can then be read on the receiving computer.

Machines connected to the web listen on port 80 with the HTTP protocol. Documents on the web are named by a URL (Uniform Resource Locator).  
http://eloquentjavascript.net/13_browser.html  
URL: protocol|server|path

HTML = HyperText Markup Language  
Javascript on certain websites can infect your computer with viruses, this is why certain browsers limit the things you can do with Javascript.  
Browsers used to be filled with bugs and all worked differently, making it hard to build websites at that time.  
Browsers are way less buggy now and act more uniform, making it easier to build websites for them.



### Chapter 14: The 'Document Object Model'

Each HTML element is an object, which can be interacted with to find out what objects and text it contains. This is also called the Document Object Model (DOM).  

The 'document' binding gives access to these objects. 'documentElement' will refer to an element inside the <html> tag.

DOM node objects have a nodeType property which has a code that identifies the type of node. 

getElementsByTagName() = Get an element by writing the name of the tag, selects all elements with this tagname.  
getElementById() = Get an element by writing the id of the element. Will only select elements with that id.  
getElementsByClassName = Get elements by writing their class name. Will select a string of all elements with written class name.  
These selectors are live.

createTextNode = Creates a text node in the HTML.

document.createElement() = Create empty element of written type.

Block elements = Start on a new line.  
Inline elements = Start on the same line  
getBoundingClientRec = Returns object with top, bottom left and right properties in pixels from the top left of the screen.

If your script constantly switches between reading and changing the DOM layout information, it will run very slow.

It is possible to change the style properties of elements on a page through JavaScript.  
Property names with "-" are changed to camelCase. So font-family is changed to fontFamily/

CSS = Cascading Style Sheets

querySelectorAll() = Selects all elements that match written tag name. querySelectorAll() is _not_ live.  
querySelector() = Selects a single element with the matching tag name. If there are multiple matches, the first one will be selected.

requestAnimationFrame = Keeps an animation running after the script is finished