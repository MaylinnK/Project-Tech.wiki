# Templating engine
The three templating engines recommended for this project were Handlebars, Pug and EJS.  
* Handlebars was recommended as a clean templating engine. However, also as one of the hardest ones to start off with. I didnt pick this one for that reason. I had trouble understanding how to use templating engines, so I decided not to make it harder than I had to.
* Pug is a templating engine that is said to be on the same level of difficulty as EJS.  
After looking into how Pug works, I really don't like the way the HTML is written without the brackets. To me, it makes it harder to read.
```html
doctype html
html(lang='en')
 head
   title Hello, World!
 body
   h1 Hello, World!
   div.remark
     p Pug rocks!
```
* The templating engine I chose to use is EJS. One of the reasons I chose for this is because most people chose for it, making it easier to ask about any issues I might run into later. Another reason is because the way EJS is written is much more understandable to me than Pug or Handlebars.

## Sources
* Hibbard, J. (2019, 15 mei). A Beginner’s Guide to Pug - SitePoint. https://www.sitepoint.com/a-beginners-guide-to-pug/
* Pug Tutorial | Complete Introduction to Pugjs. (2020, 18 juni). https://codingshala.com/pug-tutorial/
* Getting Started – Pug. (z.d.). https://pugjs.org/api/getting-started.html
* Why developers like Handlebars.js. (z.d.). https://stackshare.io/handlebars
* Slant - Handlebars.js Review. (z.d.). https://www.slant.co/options/181/%7Ehandlebars-js-review