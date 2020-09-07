### `/run (int)motorID (float)speed`
- `motorID` : 1-4, 255
- `speed` : -15625 - 15625 [step/s]

Rotates the motor at the specified speed. Accelerates according to the acceleration of the pre-set speed profile. The specified rotation speed will be limited by maxSpeed if the maxSpeed is exceeded. The motor remains in the BUSY state until the specified speed is reached.


Timing: Always

### `/move (int)motorID (int)step`
- `motorID` : 1-4, 255

Timing: when the motor is stopped

Moves a specified number of steps according to the pre-set speed profile. Remains in the BUSY state until it finishes moving the specified number of steps.

### `/goTo (int)motorID (int)position`
- `motorID` : 1-4, 255
- `position` : -2,097,152 - 2,097,151

Timing: Always

Moves to the specified position in the shortest route according to the pre-set speed profile. Remains in the BUSY state until it finishes moving to the specified position.

Inside the driver, -2,097,152 and 2,097,151 are located next to each other in a circle.

### `/goToDir (int)motorID (bool)DIR (int)position`
- `motorID` : 1-4, 255
- `DIR` : 0-1
- `position` : -2,097,152 - 2,097,151

Timing: Always

Moves to the specified position in the specified direction according to the pre-set speed profile. Remains in the BUSY state until it finishes moving to the specified position.
