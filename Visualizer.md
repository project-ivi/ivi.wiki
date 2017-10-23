The visualizer is the component which takes in information from `state.js` and outputs a canvas showing representations of the current variables created. In the future we will be implementing other aspects to visualize.  
  
Visualizer contains:  
* `p5_wrapper/index.js`  
* `sketch/index.js`  
* `index.js`  

## p5_wrapper/index.js  
This wraps around p5.js and makes it a react component. p5 is a drawing library which we are using to visualize for our project. You can check out more information about p5 [here](https://p5js.org/).  
The file exports `export default class P5Wrapper extends React.Component` which will create a p5 canvas react component and allow for p5 use in the visualizer. This will mainly be used in index.js.  
  
## sketch/index.js  
This is the file that deals with the rendering of variable visualization using p5. 
Many of these functions are p5 pre-written functions.  Be sure to checkout [the p5 docs](https://p5js.org/reference/) to get familiar with the functions.

### Data gathering
The file reads from the `state.js` that is imported with the `getSketchState()` function.  

### Variable Objects  
We wrap our variables into a class called `VariableRep` which contains all the information about the variable as well as a function to display it.  
The `constructor()` sets up a template for each variable which is filled with the following attributes:  
* `color` - The hex string for this variable's color  
* `highlight` - A boolean telling whether we should highlight this object  
* `x` - The x position of this shape  
* `y` - The y position of this shape  
* `width` - The width of the shape  
* `height` - The height of the shape  
* `name` - The variable name grabbed from our state  
* `value` - The variable value from our state  

**Display Function** - 
Each variable object has a display function that uses p5 functions to display the object on the canvas.  

### General functionality  
The `draw()` function is repeatedly called by p5 in order to display to our canvas.  
`objs` is a list of our `VariableRep` objects that we will loop over and call `display()` on each in order to populate the canvas  
`known` is a dictionary of variable names to values in our canvas that we use to detect if a variable is being updated or freshly created.  
`overflow` is used to trigger our warning message that the canvas is too small for all of our displays.  

**For each loop of the draw** -  
`getSketchState()` is used to read the state and find variables that have not yet been drawn.  
If we overflow, display our error message.  
If we have less variables then the less step we assume that it is a new sketch and clear the canvas.  
`For each` variable in our state, if we do not know it then create a new `VariableRep` object and add it to our known objects with the newest object being highlighted.  We also assign each new object a random color.  
If we are updating a variable, re-highlight it, change its color to show it has changed, and edit its value.  

To handle window size adjustments the canvas is refitted and the visualizations are reprinted upon a change in window size using ` resizeCanvasToVisualizer()` and `reDrawKnown()`.  
`reDrawKnown()` is also called if we are updating an object in order to reflect the changes. 

`getColor(colorState)` is used to generate a color to fill the variable box with. This is currently random however we may specify colors for some sort of representation in the future.
  
## index.js  
This file combines all of our components into one react component.  
We import our p5 wrapper: `import P5Wrapper from './p5_wrapper'`  
It also takes in the visually represented variables created in sketch: `import Sketch from './sketch'`  
It will export a div of the visually represented variables.  
  
`const Visualizer = () =>`
    Creates the `div` which will hold the p5 canvas containing the visually represented variables. `Card` is an aspect of 
    react which we are using to build the front end of the project. The card will hold our visualization canvas.
    `<P5Wrapper sketch={ Sketch } />` creates the p5 canvas instance and assigns the visualization created in Sketch to 
    fill it.  
  
