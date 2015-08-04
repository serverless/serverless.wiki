# JAWS Set-Up Guide

Starting from the beginning, this Guide will walk you through the JAWS set-up process.

### AWS Account Set-Up
* Create or login to your Amazon Web Services Account and go the the Identity & Access Management (IAM) Page.

### DynamoDB
* You must have an AWS account and have created an IAM User that has permission to perform DynamoDB tasks.
* Go to DynamoDB in the AWS Management Console and click *Create Table*.
* Let's create a table for **Users**.  You can call it *myapp_users*.  Remember, DynamoDB stores all data for all of your apps in tables listed in this screen.  So, it's a good idea to prefix each table with the app the table is storing data for.
* For *Primary Key Type*, select *Hash And Range*.  This allows the table to have one unique property (Hash) and one non-unique property that can be used for sorting and other queries (Range).  The *Hash Attribute Name* for the **Users Table** is going to be *_id* and it's a *String*.  The *Range Attribute Name* is going to be a date, however we're going to store dates in Unix time, which is a *Number*, and the *Range Attribute Name* should be *created*.
* On the next screen, we're going to create a *Global Secondary Index* for looking up Users by email address, so select that as the *Index Type*.  In *Index Hash Key* put *email*.  Leave the *Index Range Key* blank and select *Add Index To Table*.  
* Continue through the Wizard until the table is being created (which might take ~5 mins).