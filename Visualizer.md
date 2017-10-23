The visualizer is the component which takes in information from `interpret.js` and outputs a canvas showing pictures of the current variables created. In the future we will be implementing other aspects to visualize.  
  
Visualizer contains:  
* p5_wrapper  
* sketch  
* index.js  
* state.js  

### p5_wrapper  
This imports p5.js into the project. p5 is a drawing library which we are using to visualize variables for our project. You can check out more information about p5 [here](https://p5js.org/).  
The file exports `export default class P5Wrapper extends React.Component` which will create a p5 canvas and allow for p5 use in the visualizer. This will mainly be used in index.js.  
  
### sketch  
This is the file that deals with the rendering of variable visualization using p5. The file reads from the state imported using `state.js`. The `constructor()` sets up a template for each variable which is filled with the variable name and value. `getSketchState()` is used to read the state and find variables that have not yet been drawn. Upon the creation of a new variable coordinates are incremented to avoid overlapping images. To handle window size adjustments the canvas is refitted and the visualizations are reprinted upon a change in window size using ` resizeCanvasToVisualizer()` and `reDrawKnown()`. `getColor(colorState)` is used to generate a color to fill the variable box with. This is currently random however we may specify colors for some sort of representation in the future.
  
### index.js  
This file allows for p5 compatibility: `import P5Wrapper from './p5_wrapper'`  
It also takes in the visually represented variables created in sketch: `import Sketch from './sketch'`  
It will export a div of the visually represented variables.  
  
`const Visualizer = () =>`
    Creates the `div` which will hold the p5 canvas containing the visually represented variables. `Card` is an aspect of 
    react which we are using to build the front end of the project. The card will hold our visualization canvas.
    `<P5Wrapper sketch={ Sketch } />` creates the p5 canvas instance and assigns the visualization created in Sketch to 
    fill it.  
  
### state.js  
This takes in a step generated from `interpreter/executor/interpret.js` and updates the state dictionary based on that step. Other files will import this one when instances of state are needed.  
`state` holds the current state. This information is received from `interpret.js` which goes through the users code and parses it.  
`getSketchState()` returns the current state.  
`putInterpreterStep(step)` disregards blank lines in the user's code and adds variable declarations/instantiations to the state.   
`clearSketchState()` will erase the current state.
 