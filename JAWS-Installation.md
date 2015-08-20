**Starting from the beginning, this Installation Guide will walk you through the JAWS set-up process.  All of this will be streamlined in JAWS V1 and we are working hard to deliver V1 ASAP!  In the interim, sorry for all of this...**

***

#### Install The Project

Download the zipfile for JAWS from the Repo's main page.  Please do not install via npm.

#### AWS Account Set-Up

###### AWS Free Tier

AWS gives you a ton of free resources whenever you create a new AWS account.  This is called the free tier.  It includes a massive allowance of free Lambda Requests, DynamoDB tables, S3 storage, and more.

Before building JAWS apps, we strongly recommend starting with a fresh AWS account for maximum cost savings.

###### Create An IAM User

We're going to create an admin User which can access and configure all services in your AWS account.  Part of what JAWS does is automate AWS tasks for you (e.g., upload and create lambda functions), but JAWS needs *Admin* access to your AWS account to perform these automations.

* Create or login to your Amazon Web Services Account and go the the Identity & Access Management (IAM) Page.

* Click on *Users* and then *Create New Users*.  Enter *jaws_user* in the first field and click *Create*.

* View and copy the security credentials/API Keys.  In your local JAWS app, open the `temp.env` file located in the `lib` folder.  Add the *Access Key* and *Secret Access Key* from your newly created IAM User to the `temp.env` file like this:

        AWS_ADMIN_ACCESS_KEY=AKIAIOSFODNN7EXAMPLE
        AWS_ADMIN_SECRET_ACCESS_KEY=wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY

* In the User record in the AWS IAM Dashboard, look for *Managed Policies* and click *Attach Policy*.  In the next screen, search for and select *AdministratorAccess* then click *Attach*.

###### Create An IAM Role

Next, we're going to create a *Role* in the AWS IAM dashboard.  The *Role* is used by your Lambda functions so that they can access other services in your AWS account (e.g, DynamoDB, S3, etc.).
 
* In the AWS IAM Screen, click on *Roles* and *Create New Role*.  Name the new role *jaws_lambda_role*.

* In the *Select Role Type* page, choose *AWS Lambda*

* In the *Attach Policy* page, search for and select *AWSLambdaFullAccess* and click *Next Step*.

* In the *Review* page:
 * review your new role to ensure it 
    * is named *jaws_lambda_role*
    * has the policy *arn:aws:iam::aws:policy/AWSLambdaFullAccess*.
 * copy the *Role ARN* and set the `AWS_LAMBDA_ROLE_ARN` value in `temp.env`. For Example,

        AWS_LAMBDA_ROLE_ARN=arn:aws:iam::123456789012:role/jaws_lambda_role

 * click *Create Role*.

* Lastly, rename the `temp.env` file in your local JAWS app to `.env`.

***

#### AWS DynamoDB "Users" Table Set-Up

We'll create your first table in DynamoDB for the *Users* of your application.  The JAWS app comes with basic *User* sign-up/sign-in/show functions, so it expects to have this table created, before you do anything.

* You must have completed the AWS Account Set-Up Guide above before doing this.
* In the *AWS Management Console* select the *US East (N. Virginia)* region to ensure your resources are in *us-east-1*.
* Go to DynamoDB in the AWS Management Console and click *Create Table*.
* On the Primary Key screen:
  * Enter `jaws_users` as the *Table Name*    
    **Advanced Note:** In each *Model* in the `lib` folder of JAWS, you are able to set the `dynamodb_table` variable so that you can easily switch out table names in your app.  This is helpful when using multiple environments.
  * Select `Hash` as the *Primary Key Type*
  * Select `String` as the *Hash Attribute* type.
  * Enter `_id` as the *Hash Attribute Name*
  * Click *Continue*
* On the Add Indexes (optional) screen:
  * Create an index
    * Select *Global Secondary Index* as the *Index Type*
    * Enter `email` as the *Index Hash Key* using *String* as the type
    * Leave *Index Range Key* blank
    * Leave *Index Name* as the default, `email-index`
    * Leave *Projected Attributes* as *All Attributes*
    * Click *Add Index To Table*
  * Click Continue
* On the Provisioned Throughput Capacity screen, click *Continue* with no changes.
* On the Additional Options (optional) screen, 
  * Enter an email address in *Send notification to*
  * Click *Continue* with no other changes
* On the Summary screen,
  * Review the table
  * Click *Continue*
* The table will initially be in the `CREATING` status. It might take ~5 mins for the table to be created. When the table is created, you should be able to run the JAWS API User lambda functions locally.
* Again, if you are on the AWS free tier and this is your first DynamoDB table, this will cost you nothing!

***

#### Install Dependencies

**Note:** These step might require sudo access depending on your setup.

Ensure you have [npm](https://docs.npmjs.com/getting-started/installing-node) and [bower](http://bower.io/) installed.
From the root of your project:
```
cd lib
npm install
cd cli
npm install
cd site
npm install
bower install
```
Now, is a good time to do this.

***

#### NPM Link `Lib` With Your Lambda Functions

The `lib` folder is intended for code you want to share across all of your Lambda functions.  The `lib` folder is an npm module, which you can `require` into your Lambda functions.  While developing locally, you can `sym-link` the `lib` folder into your Lambda functions, so that all changes you make in the `lib` folder are instantly accessible in all of your lambda functions.

* [Watch this short and awesome tutorial on 'npm link'](https://egghead.io/lessons/node-js-using-npm-link-to-use-node-modules-that-are-in-progress)

* Run `npm link` in `lib` folder's root directory.  Make sure you know what the `lib` module is named in the `package.json`.  It's `jaws-lib` by default.

* In all of your Lambda functions root directories, run `npm link <lib module name>`.  

        npm link jaws-lib

* Now all changes in `lib` will work in across your lambda functions.

* Don't forget to do this for new lambda functions you create!

***

#### Install the JAWS CLI (Command Line Interface)

JAWS comes with a Command Line Interface you can use to help you develop faster, but you need to install it first.  For now, we recommend installing it from local code instead of via the npm registry.  This way, you can go into the `cli` folder and edit the command line interface to your liking.

* Go to the `cli` root folder and run:

        npm install ./ -g

* Now, you should be able to run commands like this:

        $ jaws run  // Runs a lambda function locally if you're in its root directory

***

#### Set-Up Your JSON Web Tokens

* Open up the `lib/.env` file from before and add a random string to the variable `JWT_SECRET`.

        JWT_SECRET=secret-key-goes-here

* Add the name of your app (or any other identifier) to `JWT_ISSUER`.

        JWT_ISSUER=myapp

***

### [Now, use the "JAWS Cheatsheet" to rapidly develop and deploy Lambda functions](https://github.com/servant-app/JAWS/wiki/JAWS-Cheatsheet)