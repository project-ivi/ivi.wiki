## Overview
The purpose of the Navigation Bar (Nav Bar) is to allow the user to run their code and to control the step-by-step visualization of the program state. Currently, the Nav Bar has two functional buttons: `Run` and `Step`.

`Run` - Begins "autostepping" through the user program, allotting a predetermined amount of time for each line of code.

`Step` - Moves a single step (one line) forward in the user program.

Both buttons send the application into "execution mode", during which the Editor becomes read-only and the visualizer begins to display runtime information. Currently, execution mode cannot be exited until the entire program has been stepped through. Note that the button will be white while the application is in "code edit mode", red while autostepping, and purple while in execution mode but manually stepping.
