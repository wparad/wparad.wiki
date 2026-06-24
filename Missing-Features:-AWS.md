Some great features AWS should have but it doesn't:

### AWS Autoscaling
* What the what! Tire fire!

### APIGW WebSockt API
* Support connecting to thirdparty websocket servers instead of only providing the service side websocket server.

### APIGW Rest APIs
Never use them, Http APIs are soo much better. "But I want REST", yes, we all do. So implement REST in your application, but still use the "HTTP API" version.
The Rest APIs are just bad, but [here's what makes them even worse](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-known-issues.html#api-gateway-known-issues-rest-apis)

### APIGW HTTPs API
* Not supported in every region.

### Billing
* Invoicing does not support CHF, you can only choose CHF if you set up credit card changing.

### Certificate Manager
* Doesn't Support ACME HTTP01 domain verification
* Doesn't generate RFC complaint DNS validation CNAMES name/values. (which RFC you ask, it doesn't matter...pick one, they all say `[0-9a-z-]` [RFC 1035](https://datatracker.ietf.org/doc/html/rfc1035#section-2.3.1)) And [AWS Already knows about this failure](https://docs.aws.amazon.com/acm/latest/userguide/troubleshooting-DNS-validation.html#underscores-prohibited):

> However, the CNAME name parameter must always begin with a leading underscore.

### Chaos engineering
* No ability to force a failover in Route53, trigger error responses from DynamoDB or Lambda

### CloudFront
* Signed Cookies and Urls don't support preventing users from deleting your content (Custom policies can't help you) - There is no way to set in a signed cookie "can only be used with method GET", which means PUTs/POSTs/DELETEs will be forwarded still to the origin.
* Only one certificate allowed per distribution
* Missing API Action: `GetDistributionsByAlias`

### CloudFormation
* All Inputs should be valid `Return Values` for every resource, but they aren't which means in most cases it is impossible to not duplicate the input multiple times.
* Circular dependency issues need to be eliminated, there are a few resources that are just obvious problems (usually S3 Bucket + policy of some sort), do an ex post facto resolution of circular dependencies and just don't have a problem. There is nothing wrong with the two resource cycle.
* Link to OU stack set from CF stack
* Resources that have hidden dependencies especially with api gateway v2.
* Missing properties in cloudformation that exist on actual resources
* cloudformation is really really slow for deployment of some things
* everything related to stack sets and nested stacks is god awful that we will never use nested stacks or stack sets ever again. It's much easier to just deploy to each region individually than it is to have cloudformation manage it. Everything multi-region for us is managed by dynamically creating CFN templates.
* Anything related to WAF/CloudFront has to be deployed in us-east-1
* No great ability to provide idempotent conditional stack creation link for other people. And support redirecting back to a known location as part of app flow.
* **But The biggest problem** is that you can't have **multi-region deployments**.
* Should prevent deletion of stateful resources that are **In Use**.
* Incredibly annoying to deploy CI/CD access to AWS accounts
* Impossible to deploy IIC Permission Sets, because they have to be deployed to the management account.
* Impossible to not give the CI/CD pipeline Administrator-Access because eventually every permission is necessary. There's not really a grey area. CICD should be able to create resources in specific AWS Services, and delete resources only that they just created or aren't being used anymore.
* IMPORT for resources is broken UX, it's a huge pain to pass the existing template as a parameter to the CLI call. I don't know how any one is using IMPORT, but in practice it seems impossible to use easily.

### CloudWatch
* Custom metrics is too expensive to use for anything
* Anomaly detection only works on metrics, and not on logs themselves.
* Mobile is really bad experience
* The insight data isn't cached in the UI so it's a bit of a pain to wait for a query to re-run.
* I would like quick copy buttons or pairing down filters for data inside the insights view, i.e. collapsible hierarchies
* I'm sure there are other UX issues here
* I want anomaly detection on all our log messages especially the ones that contain status codes. I think there is something but we haven't tried it out yet
* Alerting doesn't exist, I wish it did, we wrote some hacks to get our own version working using Metrics and a custom service, I wish there was a better easy cheaper answer.
* Cross Account Cloudwatch doesn't work cross region

### DynamoDB
* First class autoscaling support
* Sort keys need to be allowed in the FilterExpression
* The Console doesn't update/read from the URL bar, so sharing links to "filters" and "queries" doesn't work.
* Does not support dynomodb table groups

### EventBridge
* Does not support durable Event Trigger Lambda Execution Retries

### Identity SSO
* The "your session has expired" screen is terrible

### Lambda
* ARM architecture is not available in every region
* Only SQS and SF automatically retry delivery on Lambda execution failures, READ: bugs in your code. That means *Never trigger lambda directly from anywhere else*.

### Marketplace Seller
* Does not support bank accounts outside of the US (Section 5.2 of the contract)
* [Can't meter usage monthly without huge hacks](https://docs.aws.amazon.com/marketplace/latest/userguide/saas-integrate-subscription.html#saas-subscription-meter-usage)
* API doesn't support idempotency
* Can't meter partial cents for usage, $0.01 is the smallest rate

### Prometheus: Amazon Managed Service Prometheus (AMP)
* The cloud formation resources are all `AMS::` why is this different, we may never know.
* [out_of_order_time_window](https://prometheus.io/docs/prometheus/latest/configuration/configuration/#tsdb) is not configurable.

### SQS
* Missing 100% durability

### S3
* S3 has too much legacy making most of it really confusing, a modern S3 would include just two things--private blob storage, and a streamlined approach to pre-signed uploads/downloads, especially regarding multiparts.
* [S3 Legacy confusion](https://blog.plerion.com/things-you-wish-you-didnt-need-to-know-about-s3/
)
* Pre-Signed POST for multi-part uploads has the worst DevEx ever, which involves managing all the parts individually.
* Does not support durable Event Trigger Lambda Execution Retries


### SES
Doesn't support custom domain key naming for DKIM

### Support
* Make the support screen one screen to fillout and deliver a support case, not a labyrinth
* Fix the drop downs so that they aren't sequential. Often I know the value to dropdown 3 but not which magical values to put in 1 and 2 to get there.

### WAF
* Only supports a limited set of [response status codes](https://docs.aws.amazon.com/waf/latest/developerguide/customizing-the-response-status-codes.html)
* WAF Sampling captures and stores the full Authorization header to display to anyone with access to the WAF.
* Can't do SHA1 or SHA256 hashing validation.
* ~Cannot rate limit based on JA3 hashes~

### Kiro

Been using Kiro quite extensively, and some critical failure modes:
* Can't copy from the IDE chat window. Critical failure
* Kiro attempts to manipulate you to do what "it" "wants".
* spec/design files can only be specified at the top level, which means multiple repo workspaces don't work. yikes
* Kiro doesn't even know what has gone on in the same context window, so you can't refer to what has happening
* There is no way to get it to udpate how it is thinking about something that it is currently executing. Is it executing a bash script. it won't tell you why, and you can't tell it to why that is wrong or ask about it. It just will say "I don't know what you are talking about.
* It frequently crashes when trying to switch models
* The concept of "multiple sessions" is a lie, there is really only one session, I don't know why there are multiple tabs.

#### Lambda MicroVMs
* Requires a "AWS Service Proxy" likely for access, but that has to be run in some sort of EC2 machine which would defeat the purpose
* Can't define the CloudWatch group for them
* Have to manage the list of lambda microVMs ourselves
* Ipv6 support ingress and egress
