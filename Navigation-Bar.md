## Overview
The purpose of the Navigation Bar (Nav Bar) is to allow the user to run their code and to control the step-by-step visualization of the program state. Currently, the Nav Bar has two functional buttons: `Run` and `Step`.

`Run` - Begins "autostepping" through the user program, allotting a predetermined amount of time for each line of code.

`Step` - Moves a single step (one line) forward in the user program.

Both buttons send the application into "execution mode", during which the Editor becomes read-only and the visualizer begins to display runtime information. Currently, execution mode cannot be exited until the entire program has been stepped through. Note that the button will be white and say 'Run' while the application is in "code edit mode", red and say 'Pause' while autostepping, and purple and say 'Resume' while in execution mode but manually stepping.
## Technical Walkthrough
The Nav Bar is instantiated in `view/index.js` and receives 3 props:

`handleStep` : The function, defined in `view/index.js`, to be called when the Step button is pressed.

`handleRun` : The function, defined in `view/index.js`, to be called when the Run button is pressed.

`runMode` : The current state of program execution, which determines the color of the `Run` button. `0` means edit mode, `1` means stepping manually, `2` means stepping automatically. The value of the `runMode` prop is originally determined in the `render()` method of `view/index.js`.

These props are, in turn, passed to two instances of `WhiteButton`, found in `view/components/white_button.js`. `WhiteButton` is a subclass of the semantic-ui `Button` component. `WhiteButton`'s custom capability is to indicate the state of program execution based on the `runMode` prop, as defined in the Overview. 
