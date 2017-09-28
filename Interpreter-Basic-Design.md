# Base API Design  

## General Interpreter
Interpreter intakes code and generates an output to be interpreted by the visualizer  
Interpreter will handle console output, simple prints

## Run and Step  
On initial Run or Step Interpreter intakes full text from code editor and LOCKS the code editor  
  
Done so by putting `isRunning = true`

### General rules on steps  
* 1st step: || Run `isRunning = true`  
* Last step: `isRunning = false`
* Nth Step: Interpreter will hold onto current line which will be incremented on a step call.

## Checking input code
For now a basic idea on how to check if code is valid is to eval the code (this is a bit unsafe and should be re-thought)

## Interpreter output to visualizer
So far thinking of outputting JSON like object.  

For variables the things we are thinking we need currently are  
* Scope
* Name
* Value