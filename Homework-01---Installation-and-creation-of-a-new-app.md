## Goal
In this exercise we will practice creating and running our first angular application

## Overview
* Install VS Code
* Install NodeJS
* Install the angular cli using NPM
* Create a new angular project
* Run the Application
* Change the content of AppComponent

## Step 1: Install VS Code
- Download and install VS Code
- Install the recommended extensions
- Open an existing folder
- Add a new text file

## Step 2: Install NodeJS
- Download and install the latest version of NodeJS
- Open a command line, and run `node -v` to check which version is installed (and verify that it was installed properly)
- also run `npm -v` to see that NPM was also installed properly

## Step 3: Install the angular CLI
- Install the angular CLI (if you don't remember how - consult the angular CLI web page)
- run `ng v` to make sure it is installed properly

## Step 4: Create a new angular project
- Open `CMD` and get into the folder where you want to create the project
- run `ng new hello-angular` and wait (and wait and wait) till the project is created
- `cd` into the newly created folder
- open visual studio code on that project using `code .`
- Inspect the files and get comfortable with the folder structure

## Step 5: Running the application
- Open a terminal console inside vscode and run `ng serve`
- Wait (and wait and wait) till the project is compiled and the server is up and running
- Open chrome browser and navigate to `http://localhost:4200`
- View the web page, open F12 and inspect the content of the DOM

## Step 6: Change the content of `AppComponent`
- Find the file `app.component.html`
- Delete all its content. Save and go back to chrome to see that the welcome page has now disappeared
- Enter a few lines of HTML, save and see in chrome that they appear on the screen
- Add at least one `h2` element, and inside of it enter `{{title}}`. save, and go back to chrome to see that the place holder is replaced with the title as defined in `app.component.ts`

## Final result
You can see the expected result in [The example](https://github.com/kobi2294/Course-0121-Public-Angular/tree/main/Day%2001/hello-angular)
