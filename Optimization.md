**Here is how to optimize your JAWS app for performance...**

### AWS Lambda Cold-Starts Issue

AWS Lambda functions take 1-3x longer after ~5 minutes of inactivity.  AWS's infrastructure de-prioritizes inactive Lambda functions.  Further, if you are using DynamoDB within your Lambda functions, this problem is compounded because DynamoDB requests also take much longer after ~5 minutes of inactivity.  Here is how we recommend mitigating this issue:

**Increase Lambda Memory**

From what we've read, AWS CPU performance is tied to the *Memory Size* of your Lambda functions.  So, upgrading memory not only gives you more memory, but more CPU as well.  Upgrading the memory of your Lambda functions is one of the biggest speed gains you will get.

**Lean Codebase**

Keep your codebase lean so that less code is read on initialization.  The JAWS `lib` folder is designed so that you can only require in the specific code that you need for your function.  Use small modules from npm.




