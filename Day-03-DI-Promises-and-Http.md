Day 03 - Dependency Injection, Promises and Http
### Projects
|     |     |
| --- | --- |
| [fun-with-di](https://github.com/kobi2294/Course-0121-Public-Angular/tree/main/Day%2003/fun-with-di) | Deep dive into Dependency Injection in angular |
| [fun-with-promises](https://github.com/kobi2294/Course-0121-Public-Angular/tree/main/Day%2003/fun-with-promises) | Introduction to promises in JS |
| [ex2-solution](https://github.com/kobi2294/Course-0121-Public-Angular/tree/main/Day%2003/ex2-solution) | Solution of Exercise 2 - Tic Tac Toe |
| [fun-with-http](https://github.com/kobi2294/Course-0121-Public-Angular/tree/main/Day%2003/fun-with-http) | Introduction to `HttpClient` |

### Introduction to Dependency Injection 
* We talked about the motivation to use a dependency injection infrastructure
* We saw how to create a service - an object encapsulating a bit of logic and perhaps data
* We defined the terms:
    * **Consumer** - the object that requires dependency
    * **Injection request / token** - The item that the consumer asks for, to be provided using dependency in the constructor
    * **Injector** - An object responsible for resolving (providing, injecting) the injection request
    * **Provider** - The algorithm, or logic, used to resolve the injected object
* We saw how to define injecter and provider using the `providers` property of a Module, or Component
* We understood the effect of defining a component as injector, and how to use the component hierarchy as injector hierarchy
* We saw how to define a provider that used another class instead of the requested class
* Finally, we saw how to define a service as Injectable so it can also consume dependencies

### Introduction to Promises and Async Development
* We defined a promise as an object that tells us if an action that takes time has completed, and what is the result
* We saw that we can not "pull" that information, but rather have to use the `.then` and `.catch` methods and provide callbacks that will be called when the promise completes
* We saw how to create a promise using the `Promise Constructor`.
* We understood what `async` and `await` keywords do and how do they affect the compilation
* We understood that the `.then` method, and the `async` keywords, also create promises, out of other promises
* We saw how to use `Promise.all` and `Promise.race` to group promises together and wrap them in a single promise that returns all the results from all the promises or from the first one to complete.
* We understood how to create proper services, that return promises from all public methods

### Introduction to Http in Angular
* We talked about the structure of Http Request - Verb, URL, Header, Body
* We talked about the various types of verbs: 
    * `GET` to query a single or a list of objects
    * `POST` to add a new object
    * `PUT` to update an entire existing object
    * `DELETE` to delete an existing object or list of objects
    * `PATCH` to modify a part of an existing object (several fields only)
* We used `HttpClientModule` to provide our services with the `HttpClient` service
* We used the `HttpClient` Service to create web requests to an online api called [TV Maze](https://www.tvmaze.com/api)
* We saw that the `HttpClient` methods all return Observables
* We saw that it is preferable to use the `toPromise` operator, to convert the observable to promise.
* We saw how to use sites like [QuickType](https://app.quicktype.io/) to automatically generate model for json data




