## Overview  
The console is represented using a read only react text area. Currently the console outputs any console logs, reports syntax errors, and alerts the user if they are using unsupported code.
`interpreter/executor/interpret.js` is in charge of determining all of the above statements.  
`src/view/index.js` is in charge of calling console outputs based on the information that it receives from `interpreter/executor/interpret.js`  