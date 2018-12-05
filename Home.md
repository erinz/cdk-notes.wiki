Questions:

1. What's async and await in Javascript?
2. What is lambda function? what's the building blocks of a lambda function? event, context parameters
3. What's difference between Construct and Stack?
 - Constructs are building blocks of CDK app, it can be a default construct provided by CDK. e.g. S3, Lambda. Or it can be a construct created by composting other constructs and relate them.
 - Stack is a construct that can be **deployed** to an AWS environment. A stack has an **environment (region + account)**. Stack usually contains the initialization of a CDK app.
