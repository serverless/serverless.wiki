**Here is how to optimize your JAWS app for performance...**

### AWS Lambda Cold-Start Issue

AWS Lambda functions take 1-3x longer after ~5 minutes of inactivity.  AWS's infrastructure de-prioritizes inactive Lambda functions.  Further, if you are using DynamoDB within your Lambda functions, this problem is compounded because DynamoDB requests also take much longer after ~5 minutes of inactivity.  Here is how we recommend mitigating this issue:

**Increase Lambda Memory**

From what we've read, AWS CPU performance is tied to the *Memory Size* of your Lambda functions.  So, upgrading memory not only gives you more memory, but more CPU as well.  Upgrading the memory of your Lambda functions is one of the biggest speed gains you will get.

**Lean Codebase**

Keep your codebase lean so that less code is read on initialization.  The JAWS `lib` folder is designed so that you can only require in the specific code that you need for your function.  Use small modules from npm.

### AWS Pop-Up Loft
#### San Francisco
AWS has an office/loft in downtown San Francisco where you can meet with an AWS engineer for free to discuss your project and your use of AWS services.  It's an incredibly valuable resource, but I don't think many people know about it. 

All you have to do is schedule a meeting in advance.  Meetings can last up to 1 hour and can be scheduled M-F during normal business hours.

Further, their office and loft is also a free co-working space, as long as you are using AWS services.  They have some nice couches and desks and it's a great way to network with other developers who use AWS services.  

Again, all of this costs nothing.  If you're in SF, or traveling there, check it out!

#### New York City
see: https://aws.amazon.com/start-ups/loft/ny-loft/
