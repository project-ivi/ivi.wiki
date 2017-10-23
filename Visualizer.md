Visualizer contains:  
* p5_wrapper  
* sketch  
* index.js  
* state.js  

### p5_wrapper  
This imports p5.js into the project. p5 is a drawing library which we are using to visualize variables for our project. You can check out more information about p5 [here](https://p5js.org/).  
The file exports `export default class P5Wrapper extends React.Component` which will allow us to import P5Wrapper into other files and allow for p5 compatibility throughout the project.  

### sketch  
This is the file that deals with the rendering of variable visualization using p5.  

### index.js  
This file allows for p5 compatibility: `import P5Wrapper from './p5_wrapper'`  
it also takes in the visually represented variables created in sketch: `import Sketch from './sketch'`  
