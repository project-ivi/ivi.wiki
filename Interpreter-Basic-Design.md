# Interpreter Design
All of the functionality of the code interpreting in its current state is in the `interpret.js` file in `/src/interpreter/executor/` folder.

## General Interpreter
Interpreter intakes code and generates an output to be interpreted by the visualizer.  
Step and Run both call the main `evaluate` function and will receive the same output.  The only difference is how the output is interpreted by step vs. run is different.

## Output Format
In its current state the interpreter will output an array of LineRep objects which represents any new information gained on each line.  
For now we only interpret the code in the scope of a single line.

## Objects  
### LineRep
Object to represent a single line in our program.  
We wrap this in an object so it is easy to add information and just reference it by variable name.  
Data contained in this object is:  
* `lineNumber` - The line this object represents
* `dataArray` - All of the new Objects gained from this line (_variable objects_) - For now one variable per line accepted
* `consoleOutput` - Text that should be sent to the console if any
* `variableValue` - If the value of the variable contained refers to another variable's value instead of a literal value
* `unsupported` - If functionality on this line is not supported yet - We use this to alert the user at this line there is unsupported functionality  
  
### Variable
Object to represent a single variable in our program.
Currently pretty simple and has two variables to represent a variable in user code.  
* `name` - Name of the variable
* `value` - The value of the variable

## Master States  
Our interpreter is controlled by analyzing and assuming states in the program.
We start in our default state and look for key words to either shift our state or use evidence to assume state.
Our states include:  
* `DEFAULT` - Our default state where we are looking for new states and also buffering information  
* `ACCEPTING_VAR` - If we see the keyword var then we shift to this state, intake the variable name, and shift to next state  
* `ASSIGNING_VAR` - We shift to this state after `ACCEPTING_VAR` and seeing an `=`.  If we are in this state we buffer information relating to value of this variable, also try to determine if the value is referring to an existing variable.  
* `ACCEPTING_CONSOLE` - This state is used to handle console logs.  This is triggered by seeing a `console.log(`  

If we get to the end of a line on a default state, we try to evaluate and find a variable with or without an assignment.  

## Misc documentation
### Checking input code
We check for syntax errors with the `new Function(inputCode);` line.  
Using this method does not work like eval which makes the code safer.  

### Comment recognition  
Currently checking comments is handled by a boolean variable, this should be changed to a state in the future.  

### Single Variable per line  
Currently we only accept one new variable on a line  

### Variable value recognition  
Currently since we assume one var per line, if we think the variables value is tied to another one, it is handled on a per line basis and not tied to the variable.  
This should be changed.  

### Console handling  
Currently console output is on a per line basis, in the future this should be changed to an object  