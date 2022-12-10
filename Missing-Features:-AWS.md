Some great features AWS should have but it doesn't:

### APIGW
* Support connecting to thirdparty websocket servers instead of only asking as the service side application?

### DynamoDB
* Sort keys need to be allowed in the FilterExpression
* The Console doesn't update/read from the URL bar, so sharing links to "filters" and "queries" doesn't work.

### SQS
* Missing 100% durability

### CloudWatch
* Custom metrics is too expensive to use for anything

### Certificate Manager
* Doesn't Support ACME HTTP01 domain verification

### Identity SSO
* The "your session has expired" screen is terrible

### Chaos engineering
* No ability to force a failover in Route53, trigger error responses from DynamoDB or Lambda

### Billing
* Invoicing does not support CHF

### Marketplace
* Does not support bank accounts outside of the US (Section 5.2 of the contract)

### APIGW Rest APIs
Never use them, Http APIs are soo much better. "But I want REST", yes, we all do. So implement REST in your application, but still use the "HTTP API" version.
The Rest APIs are just bad, but here's what makes them even worse: https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-known-issues.html#api-gateway-known-issues-rest-apis