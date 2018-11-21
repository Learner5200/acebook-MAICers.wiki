**What is heroku?**

- Heroku will host our web app for us
- Heroku is cloud-based
- Once we've set it up, our app will automatically 'deploy' to heroku on a git push/merge. Then anyone can navigate to the url and check it out.
- Heroku will take our source code and Gemfile and use them to build the application
  - it will run `bundle install` etc.



**Deployment**

* Must be using Postgres as the database
* When you create an application on Heroku, it associates a new Git remote, typically named heroku, with the local Git repository for your application.
  * As a result, deploying code is just the familiar git push, but to the heroku remote instead:

`git push heroku master`
  * We can also make it so this happens automatically using Travis CI etc.

**Building**
- Heroku will take our source code, Gemfile and something called a **procfile** (which contains commands we want to execute when the app runs), and use them to build a 'slug' (all the code needed to run)
- A Procfile is not technically required to deploy simple apps written in most Heroku-supported languages—the platform automatically detects the language and creates a default web process type to boot the application server. However, creating an explicit Procfile is recommended for greater control and flexibility over your app.
  - For Heroku to use your Procfile, add the Procfile to the root directory of your application, then push to Heroku
- Will load a **dyno** (a container with all the right environment stuff) and run our code in that

**Config**
- Can define config vars that will be loaded as environmental variables for your app to use wherever it's deployed
- If you use `heroku local`, it will take the config from a .env file in your repo
- Running `heroku config` will tell you what config vars you have

**Add ons**
- Heroku has a large marketplace of add-ons we can get.

**500 error message**
- run this command in terminal if getting 500 error message: heroku run rake db:migrate 


For more info, look here: https://devcenter.heroku.com/articles/how-heroku-works
And also here: https://devcenter.heroku.com/articles/getting-started-with-ruby