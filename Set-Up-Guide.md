# JAWS Set-Up Guide

Starting from the beginning, this Guide will walk you through the JAWS set-up process.

***

#### AWS Account Set-Up

###### Create An IAM User

We're going to create an admin User which can access and configure all services in your AWS account.  JAWS uses this to automate tasks for you (e.g., upload and create lambda functions).

* Create or login to your Amazon Web Services Account and go the the Identity & Access Management (IAM) Page.

* Click on *Users* and then *Create New Users*.  Enter *jaws_user* in the first field and click *Create*.

* View and copy the security credentials/API Keys.  In your local JAWS app, open the `temp.env` file located in the `lib` folder.  Add the *Access Key* and *Secret Access Key* from your newly created IAM User to the `temp.env` file like this:

        AWS_ADMIN_ACCESS_KEY=AKIAASLKFJSAOFIJASJ
        AWS_ADMIN_SECRET_ACCESS_KEY=ka89Juak8LJHSLJljaaslj82920kpqmzkKD

* In the User record in the AWS IAM Dashboard, look for *Managed Policies* and click *Attach Policy*.  In the next screen, search for and select *AdministratorAccess* then click *Attach*.

###### Create An IAM Role

Next, we're going to create a *Role* in the AWS IAM dashboard.  The *Role* is used by your Lambda functions so that they can access other services in your AWS account (e.g, DynamoDB, S3, etc.).
 
* In the AWS IAM Screen, click on *Roles* and *Create New Role*.  Name the new role *jaws_lambda_role*.

* In the page of your newly created *jaws_lambda_role*, look for *Managed Policies* and click *Attach Policy*.  Search for and select *AWSLambdaFullAccess* and click *Attach*.

* In the page of your newly create *jaws_lambda_role*, copy the *Role ARN*.  Go back in your local JAWS app, open `temp.env` again, and paste in the Role ARN like this:

        AWS_LAMBDA_ROLE_ARN=arn:aws:iam::1498573829103:role/jaws_lambda_role

* Lastly, rename the `temp.env` file in your local JAWS app to `.env`.

***

#### AWS DynamoDB "Users" Table Set-Up

We'll create your first table in DynamoDB for the *Users* of your application.  The JAWS app comes with basic *User* sign-up/sign-in/show functions, so it expects to have this table created, before you do anything.

* You must have completed the AWS Account Set-Up Guide above before doing this.

* Go to DynamoDB in the AWS Management Console and click *Create Table*.

* DynamoDB stores the data for all of your apps in tables listed in this single screen.  So, it's a good idea to prefix each table with the app the table is storing data for.  If you're just getting started with JAWS, call your table *jaws_users* for now.  Also, In each *Model* in the `lib` folder of JAWS, you are able to set the `dyanmodb_table` variable so that you can easily switch out table names in your app.  This is helpful when using multiple environments.

* For *Primary Key Type*, select *Hash And Range*.  This allows the table to have one unique property (Hash) and one non-unique property that can be used for sorting and other queries (Range).  The *Hash Attribute Name* for the **Users Table** is going to be *_id* and it's a *String*.  The *Range Attribute Name* is going to be a date, however we're going to store dates in Unix time, which is a *Number*, and the *Range Attribute Name* should be *created*.

* On the next screen, we're going to create a *Global Secondary Index* for looking up Users by email address, so select that as the *Index Type*.  In *Index Hash Key* put *email*.  Leave the *Index Range Key* blank and select *Add Index To Table*.  

* Continue through the Wizard until the table is being created (which might take ~5 mins).  When the table is created, you should be able to run the JAWS API User lambda functions locally.

***

### Now, check out the Development cheatsheet to develop and deploy Lambda functions with JAWS.