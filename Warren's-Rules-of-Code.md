These are common patterns that are much better to implement than their alternatives. You'll find following these avoids common pitfalls and other complexities that make coding a challenge.

# General Development
### All dependencies are injected in constructors of classes
No `new`ing up of dependencies inside functions or anywhere else. [See composition root](#new-everything-in-the-composition-root) for non dependency `new`ing.

### No singletons except in languages that support mocking imports
Most languages don't support `Mock`ing imports. The rare exception are languages like `javascript` that don't have "class" or "library" imports but instead actually import code. With Javascript you can mock imports, and imports can be treated as dependencies. The one exclusion to this rule is when using a singleton pattern.

### No code execution in constructors
Constructors should never contain executable code other than parameter munging. The reason is that it is impossible to **not** execute this code during a unit test. If you can't exclude the execution of code in a unit test, then you can't actually test just a single method.

### All classes go in their own file
And all files must be named the same as their class. To easily find the appropriate class or file, IDEs and search tools are optimized for this. Using different names between these two causes great confusion for additional engineers trying to find these classes later.

Multiple classes in the same file are hard to figure out what is going wrong.

The one exception to this is DTOs - Data Transfer Objects, in other words definitions of DB Schemas or API endpoint objects can go in shared places assuming they are small in size.

### Inheritance is always wrong

### New everything in the `Composition root`
Do not use a DI Framework. It might be tempting to use a magic DI Framework if you have more than 100 classes that all get newed up. At 100, it is still 100x better to new everything in the root. The composition root is the top level class of your program (it doesn't have to be `index.js` or `__init__.py`, but it is somewhere). This is the only place where new objects should be created as dependencies.

The three exclusions to this rule are:
* Task/Thread creation for parallel processing (`await Task.create`...)
* DB Connection pooling providers (`with connection.create`...)
* Factory classes that are used when thousands of instances of the same class are going to be generated (`CarFactory.createCar(params)`)

### Do not trust http responses from services
HTTP Responses from services should not be taken at face value. Sure 404 means Not Found, and 401 means not authorized. However, those are the errors, do not immediately assume that there is a problem on your side. For instance, let's say you are using a token from an auth provider to call another service. If that service returns a 401, do not assume it is a problem with the token. It is much more likely for that service to have a bug than the auth provider. If you are getting back 401s correctly, change your code, but a wrong pattern for this would be:
```js
try {
  await callService();
} catch (error) {
  if (error.status === 401) {
    await getNewToken();
    await callService();
  }
}
```

If there is a bug with the service, then `getNewToken` will be called an unnecessary extra number of times.

### Duplication is not always bad
Knowing the difference between good deduplication and bad is critical. Just because two methods do the exact same thing, doesn't mean that they **must** do the exact same thing. They just happen to do it right now. If they **must** then immediately group that logic together. However if these two things can change independently then there is negative value to grouping them together. You are pushing all the complexity from the source locations into a shared location. Once you get to 3~6 instances of exactly the same code, that's the moment to consider pulling out only the share core code. Doing it before that moment and forcing different patterns to support deduplication creates bad code architecture.

### Type checking is always wrong*
If you have code that is `typeof(thing) === MagicalType` you did something wrong. Function parameters and constructor parameters should be treated as instances that implement an interface. Interfaces have properties and methods. You don't care what the `name` of a class is, you care how the properties work. Parameters should always be of the correct interface, consumers must never need to validate this. You might think in strict type languages this is automatically solved, but no, engineers still attempt to determine what behavior to execute based on the class type, don't do that. If you want to do something different add a property to the injected parameter class that enables different behavior. This will push the responsibility out of the wrong place. However whether or not that parameter's class should have a property is going to be a new discussion. Find the right place to put the property, the class type is never the answer. The first step is ask the question "why are we in this situation", where did the `null` or `MagicalType` come from, can we do something else in that spot instead.

(*) The one caveat to this is primitive type checking in recursive structures or Graphs in dynamically typed languages. When you are executing a recursive function in a weak typed language on a dynamically typed object (for instance a JSON object) you will have to validate that each property is an `object`, `array`, or `null` (`boolean`, `string`, and `number` all are technically the same, they are what they are but don't need special handling). For objects you need to handle each of the properties, for arrays, you need to handle each of the elements, and when the property is `null` you need to skip it. That's it. If you reference a `type` in code, go back and change the code so that you don't need the type anymore.

### Exception-control flow
See also [this article on error modeling](https://joeduffyblog.com/2016/02/07/the-error-model/) - ([PDF](https://github.com/wparad/wparad/files/10282069/Joe.Duffy.-.The.Error.Model.pdf))

This pattern is so bad it has its own name. Never throw an exception when you can return null or early. Throw an exception only when an unexpected situation that can't possible be resolved in any way happens. Why? Exception control flow is lazy. It's lazy to not write the right code, it's lazy to not think about what the problems could be, and it's lazy to not refactor your code so you can handle standard control flow results. If a result could be null, don't throw an exception and force the caller to handle it. It's so much easier to handle a `null` than it is to handle a `thrown error`. The only approved errors are:
* System exceptions - such as out of memory
* http connection exceptions - DNS not found, connection closed
* http error status codes - most of the time (not all the time) 4XX and 5XX can be treated as exceptions from the dependent services. But they should be handled explicitly in most cases. Most 404 should be converted to returning null, and most 5XX should automatically retry (with exponential back-off)
* Explicit new exceptions that represent unexpected or edge business cases that can't be represented by returning `null`. Usually these are called as a result of a "write", i.e. "Update field to X" if field X doesn't exist, then `DoesNotExistError` is good to throw.

That's the full list. Any other exception in your code is absolutely not appropriate.

### Comments
Comments should never describe what code does, they should describe why the code does it the way it does it. A comment like `fetch data from database` is worse than worthless, the only thing worse is a comment like "fetch data from database and retries 5 times on failure". That couples the implementation "5 retries" to the comment, and then if the retries change the comment must also. Don't "rewrite code in english" in a comment, that's completely unnecessary. A much better comment is the why "We retry from the database up to 5 times because the database is actually unreliable and waiting ~5 seconds is okay because this is executed async". Or "We retry multiple times because we assume eventual consistency and have a conditional update. When it fails we'll retry and attempt to merge the states. If it can't be merged, then we throw". Those are much better comments.


### Do not make numbered keys in dicts
Dictionaries and Objects should never have `numbered` keys. That is:
```js
let o = {
  0: "zero"
  1: "one"
  2: "two"
};
```
Inevitably someone is going to check `if (key && o[key]?.subPorperty)` before doing something, and `if(0)` is `false`.

# Testing

### Test deduplication is bad
Unlike most code where we have to decide should we refactor to have a single function do to X, tests should never be refactored in this way. Tests should be as simple as possible and duplicate as much code too. The more complex a test is the harder it is change, and the more complicated it has to be, tells us that our source code isn't optimized to support testing. Fix the code. It makes way more sense for every test to have its own `Setup` `execute` `teardown` inside the test method than it does for multiple tests to share the same setup. Sharing code between tests is a great way to have unexpected failures during testing.

### Do not unit test libraries
Libraries are already tested, do not test again. If you are writing service level tests, then these will call the libraries already, explicit unit testing should mock all libraries.

### Do not `assert` invalid situations and test for them
Only unit test happy path code. Unhappy path code should implicitly throw an error, we don't need nor should ever test that. If there is a specific place where the business logic is expecting an explicit error or attempts to handle an explicit thrown error, then that's worth testing. Testing that code throws when the wrong thing happen isn't valuable and worse it creates more effort on later changes that attempt to fix those errors or create graceful degradation.

### Do not run integration, e2e, or full "user flow" tests outside of production
Can the test report a failure even if something outside of the source code being tested changed? If so this is an integration test. Integration tests can and will fail even if the code being changed has nothing to do with the test. That's because external services are not 100% reliable. These flaky tests by nature will prevent real production fixing code from making it to production. They are also frequently slow tests blocking and slowing down development.

Any test that is an integration tests should be run **after** deployment to production. The integration between services must only be tested among the production versions of services and only outside of deployment.

# Environment management

### The one environment
There is only one long lived environment, and that's `production`. There is no `test`, there is no `staging`, there is only `production`. A shared environment is always wrong, environments serve one version of code at a time. Temporary environments to load test or run more extensive tests can and should be set up. All non-production tests are run against an ephemeral development environment which is dynamically created when a PR is made and destroyed as soon as the PR is merged.

The one caveat to this is each engineer get's there own account to run their code in for development purposes.

# Pull/Merge Requests

### Creating the perfect PR and creating the perfect PR review
See [Code review Love](https://mtlynch.io/code-review-love/) and the sequel [Doing code reviews](https://mtlynch.io/tags/code-review/)

### Everything is a discussion
Never use "comment" or posts to PRs that don't allow a discussion. It's impossible to follow and makes updating and tracking their completion a challenging activity. "what's the status of a comment", is a question no one wants to answer. Always use discussions, for everything.

### Don't mark discussions as resolved until they actually are
If there is a problem in a PR and you fix it in a commit, don't mark the discussion as resolved until after the commits have been pushed to the PR. If you do it the other way around, you confuse your reviewers by telling them it is fixed. Then they'll go to the PR and see it as not fixed.

### Resolve discussions with a comment
Context goes a long way, unless you yourself started the discussion, when you resolve a discussion, add a comment "updated", or "closed because we agreed X". Don't just close, and definitely don't close with "resolved due to offline discussion", no one knows what that discussion was, put it in the tool so everyone can see.

### Never squash or rebase unless absolutely necessary
Squashing and rebasing during a PR makes it impossible for reviewers to see what has changed. And after a merge they corrupt the history pushed to the main line making tools that track down bugs impossible to use. While it may be "pretty" for you, it is actually negative value and pain for everyone else.

# Architecture

### Always use public DNS
A great example of what goes wrong is from [AWS Morning Brief](https://www.lastweekinaws.com/podcast/aws-morning-brief/whiteboard-confessional-naming-is-hard-don-t-make-it-worse/).

Further things like HTTPS won't work out of the box, and besides domain hijacking everything then needs access to the private DNS zone. Exposing your private DNS publicly IS NOT A SECURITY FLAW. There is no way to exploit it.

### Exposing your IP Address is not a security flaw
But exposing ports publicly to a service running on that IP Address is.

# Databases

### Data goes in Git first
Always put data in your source code first. I don't care many users you have. If there are only ever going to be two types of something, then that enum goes in your source code. If there are only ever going to be N types of something, even if that N is one million, it still goes in your source code.

You know whether something goes in source code versus a database, based on how frequently it changes. If it changes frequently it goes in a DB, if it changes once a year, it goes in the source code.

### NoSQL is the default
I don't want to hear it. NoSQL is the default database type, these are near-infinitely scaleable solutions that are optimized for most applications. You need a very very convincing use case to use a relational DB. And need a very very unique use case to need a graphDB (no graphQL is not the same thing.)