# Interpreter State Management
The interpreter state is abstracted by a file located in `src/interpreter/executor/state.js`. This file provides some functions that the Interpreter and Visualizer React components use in order to represent the state of the interpreter.

## `src/interpreter/executor/state.js`
### `getSketchState()`
This function returns an object that represents the state of the interpreter. The object returned maps variable names to the data structure it represents in memory.

### `putInterpreterStep(step)`
This function takes a step generated from `src/interpreter/executor/interpret.js` and updates the internal state of the interpreter. It will iterate over all of the actions found in the step and updates the state with the respective behaviors of the action.

### `clearSketchState()`
This function deletes all stored values in the interpreter state.

## `src/view/index.js`
This file is the location of the overarching Interpreter React component. This component controls most of the logic of the application and is essential to presenting the executor results and visualizer display to the end user.

### State
This component keeps the state of
- `autoStepInterval`: the JavaScript interval instance used to step the interpreter automatically.
- `code`: the code that the user is running.
- `isRunning`: if the interpreter is currently being used
- `isSteppingAutomatically`: flag to determine if the user is currently running the interpreter automatically.
- `interpreterSteps`: array of steps of the executed program from the executor module.
- `currentStep`: the number of steps taken 
- `consoleOutput`: array of messages in the console output

### `evaluateCode()`
Generates a Promise that will evaluate the steps of the user program and stores it in the state of the component.

### `stepInterpreter()`
Moves the state of the user program to the next expression.

### `handleRunInterpreter()`
Behavior of Run button when it is clicked.

### `handleStepInterpreter()`
Behavior of Step button when it is clicked.