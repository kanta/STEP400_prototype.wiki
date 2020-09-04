### `/enableServoMode (int)motorID (bool)enable`
- `motorID` : 1-4, 255
- `enable` : 0-1

Timing : Always

Turns on/off the servo mode (position tracking mode). To avoid sudden movement, the current position at the moment of activation is set to the target position.

It is not possible to send other motor control commands such as `/run` or `/goTo` while operating in this mode.

### `/setServoParam (int)motorID (float)kP (float)kI (float)kD`
- `motorID` : 1-4, 255
- `kP` : Proportional control gain
- `kI` : Integral control gain
- `kD` : Differential control gain

Timing : Always

Adjusts the PID control gain.
### `/getServoParam (int)motorID`
- `motorID` : 1-4, 255

Timing : Always

Response :

```
/servoParam (int)motorID (float)kP (float)kI (float)kD
```

### `/setTargetPosition (int)motorID (int)position`
- `motorID` : 1-4, 255
- `position` : -2,097,152 - 2,097,151

Timing : Always

Set the target position in servo mode.

### `/setTargetPositionList (int)position1 (int)position2 (int)position3 (int)position4`
- `position[1-4]` : -2,097,152 - 2,097,151

Timing : Always

Set the target positions of the servo mode for all 4 axes at once.