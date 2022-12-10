Some great features GCP should have but it doesn't:

## Buckets
* Require Load Balancers -- What! What are these and why do they exist, why do they have IP addresses and why do I need to use them to expose a bucket as a website. It makes no sense.

## CDN
* Doesn't support any way to dynamic update the query using Cloud Functions. Both CloudFlare and AWS CloudFront figured this out, but GCP not

## Firestore
* Is not OpenID compliant, it isn't even OAuth2 compliant.