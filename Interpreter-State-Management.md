# Interpreter State Management
The interpreter state is abstracted by a file located in `src/interpreter/executor/state.js`. This file provides some functions that the Interpreter and Visualizer React components use in order to represent the state of the interpreter.

## `state.js`
### `getSketchState()`
This function returns an object that represents the state of the interpreter. The object returned maps variable names to the data structure it represents in memory.

### `putInterpreterStep(step)`
This function takes a step generated from `src/interpreter/executor/interpret.js` and updates the internal state of the interpreter. It will iterate over all of the actions found in the step and updates the state with the respective behaviors of the action.

### `clearSketchState()`
This function deletes all stored values in the interpreter state.