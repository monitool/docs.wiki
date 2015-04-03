There is a procedure to start monitool application:

## 1. Database

You have to install and run mongoDB database. You may install database on your local machine or use a cloud one.

### 1.a Install database on local machine

1. Install mongoDB database on your machine. 
It is available to download on [https://www.mongodb.org/downloads](https://www.mongodb.org/downloads).

2. Create directory for database storage i.e. C:\MongoDb\data
3. Run mongoDb with created directory:
`mongod.exe --dbpath C:\MongoDb\data`

### 1.b Use cloud database database
You can also use a cloud database. We recommend to take a look at [MongoLab](https://mongolab.com/). All you need to do is to sign up and create a new mongoDB deployment following instructions on this page. We suggest to use database name `monitool`. Click on this deployment and copy URI shown in format:
_mongodb://[dbuser]:[dbpassword]@ds059821.mongolab.com:59821/monitool_

## 2. Install Node.js
Download Node.js from its official site [Node.js](https://nodejs.org/) and install it following the instructions.

**Note** - you may use remote cloud platform such as Heroku ([Heroku Homepage](https://www.heroku.com)) to deploy monitool.

## 3. Download and install monitool
1. Download application in selected directory:
`https://github.com/monitool/monitool-backend.git`

2. Set up database location 
Edit file: `[monitool_directory]\monitool-backend\server\datasources.json` and set URL to your database.
If you installed mongoDB on your local machine using default configuration this field will be equal to _mongodb://localhost:27017/monitool_

3. Type in console in directory `[monitool_directory]\monitool-backend`:
`npm install` - this instruction will download all necessary packages from file package.json. It may take a while.

4. Type `node .` - this instruction will start an application. You should see _Web server listening at: http://localhost:3000/_ in the console which means that host application works correctly.

