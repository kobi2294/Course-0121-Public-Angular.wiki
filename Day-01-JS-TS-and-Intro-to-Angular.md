## Day 01 - JavaScript, TypeScript, and introduction to Angular
### Projects:
|     |     |
| --- | --- |
| [Fun With JS](https://github.com/kobi2294/Course-0121-Public-Angular/tree/main/Day%2001/fun-with-js) | Introduction to some javascript gotchas | 
| [Fun with Node](https://github.com/kobi2294/Course-0121-Public-Angular/tree/main/Day%2001/fun-with-node) | Fun with nodejs & the typescript compiler |
| [Hello Angular](https://github.com/kobi2294/Course-0121-Public-Angular/tree/main/Day%2001/hello-angular) | Our first angular app |

### Javascript types and gotchas
* We have Convered the 7 types of javascript: boolean, number, string, object, function, null and undefined
* We have seen how to use JSON to describe complex object values
* We have seen the true meaning of the `new` and `this` keywords, and most specifically - that they do not have the same meaning as in Java.
* We have experienced the problem of the missing `this` context

### Typescript introduction
* How to declare a type for a variable
* Declaring function return type
* Defining arrays
* Defining Tuples
* Using the `let` keyword
* Defining Classes
* Declaring constructors and initializing fields in the constructor signature
* private, public and protected fields
* Using interfaces
* Typescript definition for **Type Safety** as "signature compatible"
* Union Types
* Cross Types
* the `type` alias

### The Evolution of the web into SPA
* We talked about how the web used to be a huge collection of HTML documents
* We talked about the `HTTP` protocol that is used to create short connections to server and receive response to a single request
* We talked about the `AJAX` paradigm where the client sends http requests to the server while the application continues to run, and integrates the received data into the `DOM`
* We have seen how `SPA` (Single Page Application) is the extreme case of the AJAX paradigm, where a full application is delivered as a single, empty page and a JS file with all the code to generate the UI.
* We covered how `Angular` fits into the SPA world by providing a work environment and development patterns for **clientside** single page apps

### How to use Node, Npm, and Tsc
* We have installed NodeJS from the website and run javascript files using node
* Npm was also installed
    * We have seen how the file `pakcage.json` helps to manage our project
    * We used npm to incorporate external JS packages into our project
    * We saw how to use npm to globally install javacript tools so we can execute them from anywhere
* We have created ts file and compiled it with TSC and run it with Node

### Introduction to angular
* We used npm to intall the angular CLI
* We used the cli to generate a new angular project using `ng new`
* we have run the application using `ng serve` and viewed the application in the browser
* We went over the project structure and files, including `main.ts`, `index.html` and `styles.css`
* We have inspected the App Module and App Component and understood that
    * Angular applications are divided into Modules
    * A plain class turns into an Angular module using the `@NgModule` Decorator
    * Angular Modules contain components (amongst other things)
    * A plain class turns into an Angular Component using the `@Component` Decorator
* The anuglar engine inspects the DOM, and applies it's magic on elements it recognizes as components
    * Inject the template into the DOM node
    * Instantiate the component class
    * Bind the html to the component instance members


