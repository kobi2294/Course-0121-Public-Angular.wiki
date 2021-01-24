## Ex2 - Practice Services using Tic Tac Toe

## Overview
Write a tic tac toe game where two players can play.
* Use a stateful service to hold the board
* The components should use the board and communicate with it
* Use the app component to draw the board and show winning result
* Use a "cell" component to nicely display the board

# Step 1: Model
* Define the `CellContent` type to hold the different states that each cell can be in
* Define the `Board` type to hold a board (can be a 2-dimensional of CellContent)
* Build a service that holds the board and the current result
* Expose a method that allows to set the next cell
* Write a method (or several methods) that calculates winning condition

# Step 2: Cell Component
* Define a component that receives the following inputs:
    - row index
    - column index
* Inject the service into **Each Cell** so that each cell can present its current status
* When the cell is clicked, call the service to change its status

# Step 3: App Component
* Create a grid of cells (hint: use nested *ngIf with `let i = index` to pass the indicies to the cells)
* Present the result under the grid

# Solution
[Here](https://github.com/kobi2294/Course-0121-Public-Angular/tree/main/Day%2003/ex2-solution)


