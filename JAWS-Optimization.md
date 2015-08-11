**Here is how to optimize your JAWS app for performance**

### AWS Lambda Cold-Start Issue

AWS de-prioritizes Lambda functions after ~5 minutes of inactivity (aka it becomes "cold").  When a Lambda function is cold, the next initial invocation will take ~1-3x longer in duration because AWS's infrastructure has to spin up your code in a new container.  This is known as the **"Lambda Cold-Start Issue"** and it specifically affects Lambdas using Node.js as their runtime.  After the initial invocation, requests will be much faster because your Lambda function has already been initialized in a container (aka it's "hot").  But, this is an issue when considering using Lambdas + Node.js to perform tasks where low-latency is key (e.g., REST APIs).

AWS is well aware of this issue and they are currently implementing several strategies to improve it (keep in mind, building instant, on-demand computing resources at the scale AWS works at is tough!).  So, while they work on that, here is what you can do to improve Lambda performance today:

**Memory Size**

AWS Lambda gives you CPU performance proportional to the *Memory Size* you set for your functions.  Dialing up the memory of your Lambda function gives you better CPU performance.  This is one of the biggest performance gains you will get.  

If you are building a new app and you expect your Lambdas to be invoked infrequently, start with a lot of memory.  Once your application has more frequent requests, you won't need as much memory since it is less likely that your lambdas will be cold.  

Remember to use the AWS free tier to help mitigate any cost impact of increasing your memory.

**Lean Codebase**

Keep your Lambda code lean.  Use as few dependencies as possible. This way, there is less code for AWS Lambda to transfer around and initialize.  This is important.  

This is even more important if you are using the `aws-sdk` in your Lambda.  Remember, the `aws-sdk` is big already and doing anything with the `aws-sdk` in your lambda function is going to result in more start-up latency because that code has to initialize.

JAWS will always be designed to help you use the least amount of code as possible in your Lambdas.


### AWS Pop-Up Loft
#### San Francisco
AWS has an office/loft in downtown San Francisco where you can meet with an AWS engineer for free to discuss your project and your use of AWS services.  It's an incredibly valuable resource, but I don't think many people know about it. 

All you have to do is schedule a meeting in advance.  Meetings can last up to 1 hour and can be scheduled M-F during normal business hours.

Further, their office and loft is also a free co-working space, as long as you are using AWS services.  They have some nice couches and desks and it's a great way to network with other developers who use AWS services.  

Again, all of this costs nothing.  If you're in SF, or traveling there, check it out!

#### New York City
see: https://aws.amazon.com/start-ups/loft/ny-loft/
