### `/setMaxSpeed (int)motorID (float)maxSpeed`
- `motorID` : 1-4, 255
- `maxSpeed` : 15.25 - 15610 [step/s]

Timing: Always

Sets the maximum speed of the speed profile.

### `/setAcc (int)motorID (float)acc`
- `motorID` : 1-4, 255
- `acc` : 14.55 - 59590 [step/s/s]

Timing: when the motor is stopped

Sets the acceleration of the speed profile.

### `/setDec (int)motorID (float)dec`
- `motorID` : 1-4, 255
- `dec` : 14.55 - 59590 [step/s/s]

Timing: when the motor is stopped

Sets the deceleration of the speed profile.

### `/setSpeedProfile (int)motorID (float)acc (float)dec (float)maxSpeed`
- `motorID` : 1-4, 255
- `acc` : 14.55 - 59590 [step/s/s]
- `dec` : 14.55 - 59590 [step/s/s]
- `maxSpeed` : 15.25 - 15610 [step/s]

Timing: when the motor is stopped

Sets the acc, dec, and maxSpeed of the speed profile together.

### `/getSpeedProfile (int)motorID`
- `motorID` : 1-4, 255

Timing: Always

Gets the acc, dec, and maxSpeed of the speed profile together.

Response:

`
/speedProfile (int)motorID (float)acc (float)dec (float)maxSpeed
`

### `/setFullstepSpeed (int)motorID (float)fullstepSpeed`
- `motorID` : 1-4, 255
- `fullstepSpeed` : 7.63-15625 [step/s]

Timing: Always

Sets the threshold at which the microstepping mode automatically switches to full-step mode.