# Technology Antipatterns
These are patterns that show up, by antipattern, I specifically mean that they solve a non-problem, and usually a patch that makes the situation worse. The right solution is to go back and fix the underlying issue.

No the antipattern isn't better. No it won't be faster. It only takes 2 weeks after implementing an antipattern for it to cause a critical failure.

### Shared Libraries
When someone says "shared libs" what they mean is that "business critical logic is stored in a library which multiple microservices download and use. The version of that dependency is expected to the be the same across all usages, and having different version between services will likely cause unexpected effects and negative impact the business expectations." If there are these sorts of libraries in use, then you've created a distributed monolith. This is the definition of a distributed monolith. You don't solve the problem by automating the update of all libraries usages. The correct solution is to mold the library into a dedicated microservice that can be called remotely using a REST api.

A great example of this is authentication and authorization. Frequently services all implement the same logic, this should never need to be changed, the problem is that it's all too common to use a shared library for the modeling of these resources and how roles and user should be defined. Whenever a new role needs to be added or issuers/public key material changes, the library would change. The solution is to use centralized auth here, one implementation of this is [Authress](https://authress.io).

### Long Lived non-production environment

### Invalidating the cache of your website on deployment
It's a "break the glass". modern apps generate hashed files that never need to be invalidated. So unless something really really bad happens, this only makes the app worse, there is zero benefit.

If we are incorrectly packing our files the better thing to do is to "pack them correctly." The file contents of a file never change.

Take for instance, we build the website there are two files:
* index.html
* route.js

With webpack/rollup/vite etc... we will get this as the output
* index.html
* route-111aaa.js

Where `111aaa` is the hash of route.js. Index.html will be automatically updated to point to the hashed route file.

since the hash of the file is included in the file name, a file never needs to be updated. it will always be the same, except for the index.html file. For the index.html we should set a cache control of ~10 mintues (we can play around with this later). If we don't change the route.js file in later deployments, there is nothing to upload, so there is nothing to change. If we do change it, then we'll deploy the index.html and the new hashed route file.

At that point there will be three files in the bucket:
* index.html
* route-111aaa.js
* route-222abc.js

At some point later we can delete the `route-111aaa.js` because the index.html file that was referencing it no longer exists, BUT we will keep it for a some time (~1 month at least) to ensure future requests from a cached version of the index.html can still be resolved correctly.

### Creating shared bot channels
You are getting too much bot spam in your shared communication channels, be it Slack, Email, Discord, or whatever. One tendency is to create a shared channel to push those announcements to. You might even decide to create multiple channels one for each bot.

Don't do this. On occasion you might find that you personally want certain notifications, if possible you can create a private channel just for your notifications, but shared channels are wrong. Why?

Because if you are getting so many messages you need a dedicate place to put them then it becomes a dumping ground. This is especially horrific if these are "production incidents". When there is an incident you want that public and right in your view. You don't want that segregated to a separate location. If you are getting too many production incidents, the solution isn't to hide them from view, the solution is to fix them. Everything can be changed. If there are production incidents you can't do anything about, then you can stop creating an incident on that type of event. Don't report problems that aren't problems.

### Automatically changing anything
Changes should always be driven by a process. For instance, if you set up a production process to find issues, the automatic remediation of them is a mistake. Why? Because some real problem caused the issue, automatically fixing it doesn't fix the root cause. You need to fix the root cause. Alerting to the problem is the right approach, not automatic remediation.

Why do I bring this up, because this antipattern is most used for **Package Updates**. For some inane reason, people want to automatically update dependencies, and do it without reviews. And do it often, and without thinking about it. That's always wrong. There is no better waste of time for everyone than updating libraries to new versions without a concrete already identified need.

**Don't automatically update your package versions.**
**Don't automatically kill and restart machines**
**Don't automatically invalidate caches, browser or otherwise**

The list goes on. Everything should be deliberate, **here is problem X**, **here is the solution to this instance**. And then trace the problem back to source and figure out why that is happening. The last step is preventing it from being a problem in the first place.

When you do this you hide critically important problems. You ignore solving the issue, and it will return. And next time it will be worse. That package update will bring down production. Your cache invalidation will spam requests to your services. Your services will run out of resources immediately after deployment.

Automatic anything is wrong. Deliberate prevention on problems is the appropriate path.

Some problems aren't solvable, so having the reactive validation is required, but every time that validation runs and finds a problem, do the manual investigation.