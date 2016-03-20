###What is Heroku
Heroku is a cloud application platform, where you can create and deploy your application. With Heroku you can focus on coding your application, without worrying about deploying it or pushing it onto a server.
###Usage
In your terminal or git bash, wherever you can use your node commands, type heroku git:remote -a jackson5. This will set up your git to access the source file in heroku. In order to deploy manually just git add/commit your changes, then type git push heroku master, and this will push your local changes to master for deployment onto heroku.

###Configuration
In order for your heroku app to deploy properly, you will need to update your package.json with any node modules that you've decided to add on top of the existing ones listed in the file.