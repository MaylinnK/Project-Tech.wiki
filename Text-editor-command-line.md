# Text editor
I used Atom at the start of this project, but after multiple recommendations from both students and teachers, I decided to try out Visual Studio Code.   Something I instantly preferred about VSCode compared to Atom is that it had packages preinstalled, like a formatter that can format multiple languages.  
While I had seperate formatters installed per language in Atom.  
Also, VSCode had a lot of already working features that Atom only had if you installed the package for it, like using the terminal.  
Using the terminal in my text editor was a lot more convenient than having it in a seperate window.

There were, of course, things that bothered me about VSCode too. Like the different syntax. I am a very picky person when it comes to this, but I still tried to get used to VSCode's standard syntax. It didnt work :').  
So I tried some of the themes I found in the extensions list, like the 'Winter is coming' theme and 'Palenight' theme. I couldn't get used to any of them, so instead of continueing the headache of looking at a new theme every day, I just installed the Atom One Dark Theme extension to change it back to Atom's standard syntax.

![VSCode theme](https://raw.githubusercontent.com/MaylinnK/Project-Tech/main/img/VSCode%20theme.PNG)

There was a problem I encountered was when I started using the EJS templating engine. The file was recognized as an HTML file by my formatter, which worked fine until I wrote some loops for arrays in EJS.

![EJS format problem](https://raw.githubusercontent.com/MaylinnK/Project-Tech/main/img/EJS%20format%20problem.PNG)

As you can see here, the indentation is off in some areas.  
I have tried finding a solution for this issue by installing different formatters and googling it, but it seems there is no clear fix for it, since the formatters I could find do not support EJS. The main solution I found was disabling format on save for EJS-files and fixing the indentation manually.
