Simple, step-by-step instructions on how to do development tasks with JAWS...


### Create A New Lambda Function

* Go to the `api` folder which contains Lambda functions for each of your API routes.

* The naming convention JAWS uses here is to create a folder for each API resource (users, events, etc.) and then create subfolders for each function that deals with that resource (users/show, users/sign-in, events/create).

* Copy one of the existing functions that JAWS comes with so that you have all of the files required for your Lambda function: `lambda.json`, `event.json`, `package.json`, `index.js`.

* Make sure you sym-link your `lib` folder to your new Lambda function.  This enables any changes you make in `lib` to be present in your Lambda functions.  [Here is a great guide on how to do that.](https://egghead.io/lessons/node-js-using-npm-link-to-use-node-modules-that-are-in-progress)

* Use this JAWS CLI in the root folder of your Lambda function to run/test it locally:
        
        $ jaws run


### Deploy A Lambda Function

* Navigate to the function you want to deploy in the `api` folder.

* Make sure the `lambda.json` settings are configured correctly.  The `Role` in `lambda.json` defaults to the `AWS_LAMBDA_ROLE_ARN` in `lib/.env` if you do not specify one.

* Make sure you all npm dependencies have been installed. Except for your `lib` folder which should exist in your function's `node_modules` as an empty folder since it is [sym-linked](https://egghead.io/lessons/node-js-using-npm-link-to-use-node-modules-that-are-in-progress).  JAWS will copy, zip and upload your function's code, node modules and `lib` folder to your AWS account.

* Use this JAWS CLI in the root folder of your Lambda function to deploy it:
        
        $ jaws deploy
