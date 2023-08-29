Some great features GCP should have but it doesn't:

## Console
* Useless, 99% of the resources can't be created/edit/viewed/managed in the Console. If this isn't a good enough reason not to use GCP, I don't know what is.

## Buckets
* Require Load Balancers -- What! What are these and why do they exist, why do they have IP addresses and why do I need to use them to expose a bucket as a website. It makes no sense.

## CDN
* Doesn't support any way to dynamic update the query using Cloud Functions. Both CloudFlare and AWS CloudFront figured this out, but GCP not.
* The IAP (Identity Aware Proxy) doesn't work for every backend, because why not, which means you need the hacks specified in https://issuetracker.google.com/issues/114133245?pli=1 to secure content saved in buckets.

## Firestore
* Is not OpenID compliant, it isn't even OAuth2 compliant.

## CloudRun
* By default gets an IAM role, that IAM role has tons of permissions to your GCP Project. Danger by default.

## Certificate Manager
* Why are these 5 different versions of this service in GCP. For a monolith, there sure is a ton of duplication. Whereas a microservices company AWS has literally only one of these.