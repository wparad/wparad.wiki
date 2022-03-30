## Technology Antipatterns
These are patterns that show up, by antipattern, I specifically mean that they solve a non-problem, and usually a patch that makes the situation worse. The right solution is to go back and fix the underlying issue.

No the antipattern isn't better. No it won't be faster. It only takes 2 weeks after implementing an antipattern for it to cause a critical failure.

#### Shared Libraries
When someone says "shared libs" what they mean is that "business critical logic is stored in a library which multiple microservices download and use. The version of that dependency is expected to the be the same across all usages, and having different version between services will likely cause unexpected effects and negative impact the business expectations." If there are these sorts of libraries in use, then you've created a distributed monolith. This is the definition of a distributed monolith. You don't solve the problem by automating the update of all libraries usages. The correct solution is to mold the library into a dedicated microservice that can be called remotely using a REST api.

A great example of this is authentication and authorization. Frequently services all implement the same logic, this should never need to be changed, the problem is that it's all too common to use a shared library for the modeling of these resources and how roles and user should be defined. Whenever a new role needs to be added or issuers/public key material changes, the library would change. The solution is to use centralized auth here, one implementation of this is [Authress](https://authress.io).
