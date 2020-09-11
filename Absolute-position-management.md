### `/resetPos (int)motorID`
- `motorID` : 1-4, 255

Timing: Always

Reset ABS_POS register to 0. This is equivalent to setting the current position to HOME.

### `/setPosition (int)motorID (int)newPosition`
- `motorID` : 1-4, 255
- `newPosition` : -2,097,152 - 2,097,151

Timing: when the motor is stopped

Rewrites the ABS_POS register to the specified coordinates. The current motor position is set to the specified coordinates.

### `/getPosition (int)motorID`
- `motorID`: 1-4, 255

Timing: Always

Gets the contents of the ABS_POS register (current position).

Response:

```
/position (int)motorID (int)ABS_POS
```