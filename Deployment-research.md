# Migrating Local MongoDB to MongoDB Atlas

This document outlines the process of migrating a local MongoDB database to MongoDB Atlas.

## 1. Migrating using MongoDB Atlas User Interface

- If your MongoDB version is **6.0.4 or later**, you can use a guided live migration in the Atlas UI.

- If your MongoDB version is **earlier than 6.0.4**, you have two options:
  - If your source cluster is monitored by Cloud Manager or Ops Manager, use live migration (push).
  - If it's not monitored by these tools, use live migration (pull). This requires access to the source deployment through the deployment's firewall.

## 2. Migrating using Command Line Tools

- Run `mongodump` on the local system with no options. This command creates a dump of your database.

- Run `mongorestore --uri mongodb+srv://<USER>:<PASSWORD>@thename.mongo.gives.your.cluster.mongodb.net`. This command restores the dump into your MongoDB Atlas cluster. Replace `<USER>` and `<PASSWORD>` with your MongoDB Atlas username and password.

You may need to open the MongoDB Atlas firewall to allow connections from the IP of your local machine if you haven't already done so.

## 3. Migrating using `mongoimport`

If you have exported your collections as JSON files, you can use `mongoimport`:

- Run `mongoimport --uri mongodb+srv://<USERNAME>:<PASSWORD>@your-cluster.mongodb.net/<DATABASE_NAME> --collection <COLLECTION> --type <FILETYPE> --file <FILENAME>`

## 4. Using `mongorestore` with SSL

If you're encountering issues with the previous methods, you can use `mongorestore` with SSL:

- Run `mongorestore --ssl --host <host> --authenticationDatabase admin --dir="<dumpDirectory>" -u <adminUserName> --password <password>`

## Deploying to Heroku

After migrating your database to MongoDB Atlas, you'll need to change your MongoDB connection string in your code to point to your MongoDB Atlas cluster instead of your local database. The connection string for MongoDB Atlas looks like `mongodb+srv://<username>:<password>@clustername.mongodb.net/dbname`. After deploying your app to Heroku, you'll need to set up this connection string as an environment variable on Heroku to avoid hardcoding sensitive information in your code.

It's recommended to check the Heroku and MongoDB Atlas documentation for detailed instructions on these steps.


# Deploying to Heroku

After migrating your database to MongoDB Atlas, follow these steps to deploy your application to Heroku:

## 1. Install the Heroku CLI

- You need to install the Heroku Command Line Interface (CLI) on your machine. The Heroku CLI is used to manage and scale your applications, provision add-ons, view your application logs, and run your application locally.

## 2. Login to Heroku

- Once you have installed the Heroku CLI, open a terminal and login to your Heroku account using the command `heroku login`.

## 3. Create a New Heroku Application

- Use the `heroku create` command to create a new application on Heroku.

## 4. Push Your Code to Heroku

- After creating a new application, push your code to Heroku using Git. First, initialize a new Git repository in your project directory using `git init`. Then, add your files to the repository with `git add .` and commit the changes with `git commit -m "initial commit"`.
- Next, add your Heroku application as a remote Git repository using `heroku git:remote -a your-app-name`. Replace "your-app-name" with the name of your Heroku application.
- Finally, push your code to Heroku using `git push heroku master`.

## 5. Set Up Environment Variables

- If your application uses environment variables, you need to set these up on Heroku. You can do this through the Heroku Dashboard or by using the Heroku CLI. The command to set an environment variable is `heroku config:set VARNAME=value`, replacing "VARNAME" with the name of your variable and "value" with its value.
- Remember to set up your MongoDB Atlas connection string as an environment variable to avoid hardcoding sensitive information in your code. The connection string usually looks like `mongodb+srv://<username>:<password>@clustername.mongodb.net/dbname`.

## 6. Start Your Application

- You can start your application on Heroku using the command `heroku ps:scale web=1`. This starts one instance of your application.
- You can view your application by navigating to its URL in a web browser, or by using the command `heroku open`.
- If you want to view the logs for your application, you can use the command `heroku logs --tail`.

Note: If your application doesn't start, you may need to specify a start script in your package.json file or a Procfile in your repository.

Remember to check the Heroku documentation for more detailed instructions and for troubleshooting help.
