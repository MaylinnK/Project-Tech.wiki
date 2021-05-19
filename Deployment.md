# Heroku
For deploying my app, I picked Heroku. My reason for this is because it was highly recommended for beginners. Lots of others are also using Heroku, so it would be easier to troubleshoot if I did run into a problem at some point.  
My first problem was after pushing the source code on Heroku. I clicked the link and got this application error.

![Heroku error](https://raw.githubusercontent.com/MaylinnK/Project-Tech/main/img/error%20heroku.PNG)

When I checked my log, it showed a lot of errors, all with the code=h10. After googling it, I learnt that I was supposed to change my port to   
```js
process.env.PORT
```
This way the app will run on Heroku's port instead of my hard coded one.  
...  
I was still getting errors though.  
I added a Procfile with `web:npm start`, I ran heroku restart more times than I can count, I restarted all dynos via the Heroku website (probably the same thing) and I checked my server.js for typos, in case that could be causing it. The app still wont work on Heroku however.
It's now 8pm and I decided to document my frustrations here instead of continueing until late at night to try to fix this.

![Heroku error log](https://raw.githubusercontent.com/MaylinnK/Project-Tech/main/img/heroku%20error%20log.PNG)

## Update
After a second attempt to deploy my app, I finally succeeded.. after running into a list of more errors. 
I repushed a lot of times and eventually the app did work, though I still don't know what fixed it.  
However, my connection with the database didnt work anymore. I console logged the database ULR, which came out undefined. After a lot of committing and pushing after making tiny bugfixes, I read it might be a good idea to restart Heroku. Also didn't work.  
The last option I tried was one that was recommended by a student assistent to another student for a different issue. It was to click 'allow connection from anywhere' in the whitelist in the database. Finally, my app is up and running on Heroku now.

This is the link: https://rocky-harbor-70363.herokuapp.com/ 