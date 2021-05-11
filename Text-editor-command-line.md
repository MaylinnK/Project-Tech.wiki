# Text editor
I used Atom at the start of this project, but after multiple recommendations from both students and teachers, I decided to try out Visual Studio Code.   Something I instantly preferred about VSCode compared to Atom is that it had packages preinstalled, like a formatter that can format multiple languages.  
While i had seperate formatters installed per language in Atom.   Also, VSCode had a lot of features that Atom only had if you installed the package for it, like using the terminal.  
Using the terminal in my text editor was a lot more convenient than having it in a seperate window.


There was a problem I encountered was when I started using the EJS templating engine. The file was recognized as an HTML file by my formatter, which worked fine until I wrote some loops for arrays in EJS.

![EJS format problem](https://raw.githubusercontent.com/MaylinnK/Project-Tech/main/img/EJS%20format%20problem.PNG)

As you can see here, the indentation is off in some areas.  
I have tried finding solution for this issue by installing different formatters and googling it, but it seems there is no clear fix for it, since the formatters I could find do not support EJS. The main solution I found was disabling format on save for EJS-files and fixing the indentation manually.
