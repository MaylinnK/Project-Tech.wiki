# Text editor
I used Atom at the start of this project, but after multiple recommendations from both students and teachers, I decided to try out Visual Studio Code.   Something I instantly preferred about VSCode compared to Atom is that it had packages preinstalled, like a formatter that can format multiple languages.  
While I had seperate formatters installed per language in Atom.  
Also, VSCode had a lot of already working features that Atom only had if you installed the package for it, like using the terminal.  
Using the terminal in my text editor was a lot more convenient than having it in a seperate window.

## Themes
There were, of course, things that bothered me about VSCode too. Like the different syntax. I am a very picky person when it comes to this, but I still tried to get used to VSCode's standard syntax. It didnt work :').  
So I tried some of the themes I found in the extensions list, like the 'Winter is coming' theme and 'Palenight' theme. I couldn't get used to any of them, so instead of continueing the headache of looking at a new theme every day, I just installed the Atom One Dark Theme extension to change it back to Atom's standard syntax.  

![VSCode theme](https://raw.githubusercontent.com/MaylinnK/Project-Tech/main/img/VSCode%20theme.PNG)

Along with the Atom theme, I also installed the EJS Language Support extension, which adds syntax for the EJS code.

***

## Linter
A linter is an extension you can install in your text editor. It will check your code for errors and inform you of them.  
There's 4 linters that kept coming up when I looked up recommended linters. JSLint, JSHint, ESLint and JSCS. I won't be talking about JSCS however, because its technically more a style formatter than a linter.

### JSLint
_+_ Ready to use from the start  
_-_ Not customisable  
_-_ Not all features are documented
* 141k downloads

### JSHint
_+_ Most settings are configurable  
_+_ Supports many libraries (NodeJS, JQuery,QUnit, etc)  
_-_ Cant add custom rules  
* 1.8 million downloads

### ESLint 
_+_ Customisable, rules are togglable  
_+_ Many plugins  
_+_ Best ES6 support  
_-_ Requires some configuration  
* 14.4 million downloads

I ended up choosing for ESLint as it is clearly recommended to be the best linter. This linter is extensible and customisable, which is something the other linters aren't. Along with the relatively big difference in download numbers, I decided ESLint would be the best option.

***

## Formatter
A formatter is an extension that formats your code to make it look nicer. This includes things like fixing indentation and removing unnecessary whitespace. Formatting your code makes it easier for you, as well as others, to read and write it. This is why it's important to have a good formatter installed.  
Three formatters I found are Beautify, Prettier and JS-CSS-HTML formatter, which is preinstalled in VSCode.

### Beautify
* Works on JavaScript, JSON, CSS, Sass and HTML
* 6.6 million downloads

### Prettier
* Works on JavaScript, TypeScript, Flow, JSX, JSON, CSS, SCSS, Less, HTML, Vue, Angular, GraphQL, Markdown and YAML
* 12.5 million downloads

### JS-CSS-HTML formatter
* Works on JavaScript, CSS, HTML and JSON
* 2.1 million

I chose for the Prettier formatter, as it is the most popular and supports the most languages. This way I wont have to install multiple formatters for different languages.

There was a problem I encountered was when I started using the EJS templating engine. The file was recognized as an HTML file by my formatter, which worked fine until I wrote some loops for arrays in EJS.

![EJS format problem](https://raw.githubusercontent.com/MaylinnK/Project-Tech/main/img/EJS%20format%20problem.PNG)

As you can see here, the indentation is off in some areas.  
I have tried finding a solution for this issue by installing different formatters and googling it, but it seems there is no clear fix for it, since the formatters I could find do not support EJS. The main solution I found was disabling format on save for EJS-files and fixing the indentation manually.

## Sources
* Hartikainen, J. (2015, 15 maart). A Comparison of JavaScript Linting Tools - SitePoint. https://www.sitepoint.com/comparison-javascript-linting-tools/
* Reynolds, F. (2020, 28 mei). 4 options to help you get started linting your JavaScript. https://blog.logrocket.com/four-options-to-help-you-get-started-linting-your-javascript-b4b829828648/
* Beautify - Visual Studio Marketplace. (z.d.). https://marketplace.visualstudio.com/items?itemName=HookyQR.beautify
* Prettier - Code formatter - Visual Studio Marketplace. (z.d.). Geraadpleegd van https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode

# CLI
I didn't actually use the seperate terminal for very long. I tried using Ubuntu at the start, but there was a problem after installing it where my root folder was somewhere very deep inside my C drive. I couldn't figure out how to fix it and was hesitant to start messing around with the dot-files, so I started using the windows CMD instead.  
Using this still cost me a lot of time, since I kept needing to find the right file im working in. When I started using VSCode, I saw i could use the terminal inside the editor and I pretty much stuck to that since then.  
The only thing I changed about the terminal is the cursor, so it doesn't look like a block anymore.