### `/softStop (int)motorID`
#### Argument
|Argument|Range|Description|
|---|---|---|
|motorID|1-4, 255|motor ID|

#### Executable timing
Always

#### Description
After decelerating according to the speed profile, it stops with the motor excited. Remains in the BUSY state until the motor stops. If it was originally in the High Z state, the motor is excited with stopping.

If it was in servo mode, it will be released.

### `/hardStop (int)motorID`
#### Argument
|Argument|Range|Description|
|---|---|---|
|motorID|1-4, 255|motor ID|

#### Executable timing
Always

#### Description
Immediately stops the motor and leave it excited. Remains in the BUSY state until the motor stops. If it was originally in the High Z state, the motor is excited with stopping.

If it was in servo mode, it will be released.

### `/softHiZ (int)motorID`
#### Argument
|Argument|Range|Description|
|---|---|---|
|motorID|1-4, 255|motor ID|

#### Executable timing
Always

Decelerate according to the speed profile and then stop the motor to de-excite it. When the motor is de-excited, it goes into the High Z state. Remains in the BUSY state until the motor is stopped.

If it was in servo mode, it will be released.

### `/hardHiZ (int)motorID`
#### Argument
|Argument|Range|Description|
|---|---|---|
|motorID|1-4, 255|motor ID|

#### Executable timing
Always

#### Description
Immediately stops the motor and de-excites the motor. When the motor is de-excited, it goes into the High Z state. Remains in the BUSY state until the motor is stopped.

If it was in servo mode, it will be released.
