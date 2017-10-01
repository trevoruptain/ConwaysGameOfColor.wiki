# Conway's Game of Color

Conway's Game of Life is a zero player game devised by mathematician John Conway. It is a cellular automaton, where the evolution of the game is determined by its initial state. The game consists of a grid of cells, where each cell is either 'alive' or 'dead.' Successive states are determined by the previous state, with each cell on the grid governed by four simple rules:

1. Any live cell with fewer than two live neighbours dies, as if caused by underpopulation
2. Any live cell with two or three live neighbors lives on to the next generation
3. Any live cell with more than three live neighbors dies, as if by overpopulation
4. Any dead cell with exactly three live neighbors becomes a live cell, as if by reproduction

This project will be an interactive, browser-based version of Conway's Game where a cell's color is determined by the average of its neighbors. This will create a visually pleasing effect, especially as groups of cells merge into one another. The Game of Color is intended to be used in the hero area of a website, with predetermined patterns or messages written into the grid. Since the grid itself is invisible, the game can overlay a background image. Users will be able to interact with the game by inserting a select number predetermined shapes into the grid at any point. The predetermined shapes will be automata known for interesting behavior, such as a [gun](https://en.wikipedia.org/wiki/Gun_(cellular_automaton)).

## Functionality & MVP

In Conway's Game of Color, users will be greeted with a predetermined state or message written into the grid. They will be able to interact with the game in one of two ways:

* Inserting a predetermined shape into the board, such as a glider, tumbler, or lightweight spaceship
* Seed random squares by clicking a button

 While Conway's Game of Life is typically played on a grid of infinite height and width, this version will have a fixed height and width. Instead of having out of bounds areas, a border cell's neighbors will include the corresponding border cells on the opposite side of the board. This means that moving shapes, such as glider, will reappear on the opposite side of the screen once they hit the edge.

## Wireframe

This app will consist of a single screen with the simulation canvas over a background image. At the bottom right of the canvas, there will be a container for user controls. This will contain the button for random seeding, as well as the options for adding predetermined states.

![Conway's Game of Color Wireframe](./wireframe.png)

## Architecture and Technologies

This project will be implemented with the following technologies:

* Vanilla JavaScript for overall structure and game logic
* HTML5 Canvas for DOM manipulation and rendering
* Webpack to bundle and serve up the various scripts

In addition to the webpack entry file, there will be five scripts involved in this project:

* `board.js`: this script will handle the logic for creating and updating the necessary DOM elements
* `game.js`: this script will handle the logic for running the game
* `view.js`: this script will translate the game logic and render it to the screen
* `util.js`: this script will hold objects representing the initial state of the board and automata which can be added during play
* `main.js`: this entry file will initialize a new game and canvas view.

## Implementation Timeline

### Over the weekend:

* Write the game logic in JavaScript

### Day 1

Setup all necessary Node modules, including getting webpack up and running. Create `webpack.config.js` as well as `package.json`. Write a basic entry file and incorporate the above scripts. Goals for the day:

* Get a green bundle with webpack
* Run a basic version of the game in the browser

### Day 2

Add color to the cells. Refactor the code so that a border cell's neighbors will include the corresponding border cells on the opposite side of the board. Goals for the day:

* Write logic for colliding color
* Run a version of the game with color properties
* Run a version of the game with wrapping

### Day 3

Add the option for random seeding. Add the ability for users to add predetermined automata. Incorporate the logic for both into `game.js`. Goals for the day:

* Write a method that populates random squares based on seed value
* Write position objects for 6 predetermined automata
* Create hover PNGs in the image of the automatas that remain attached to the pointer until click
* Create a hover method when selecting automata to show which cell the automata will be placed on
* Add automata at appropriate point in the render method

### Day 4

Test project for functionality and edge cases. Add background images and some options for preconfigured text. Goals for the day:

* Ensure that the game cannot be broken by user interaction
* Run a beautified version of the game with example text
* Adjust seed values for optimized interesting results

# Bonus Features

* Add additional preconfigured automata
* Improve color logic so that color changes randomly once a color has persisted for multiple turns
* Add controls to pause and play the game