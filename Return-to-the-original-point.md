### `/goUntil (int)motorID (bool)ACT (float)speed`
- `motorID` : 1-4, 255
- `ACT` : 0-1
- `speed` : -15625 - 15625 [step/s]

Timing: Always

When the actuator rotates at the specified speed and the HOME switch terminal is closed, processing is performed in accordance with the ACT value.

| ACT | Processing |
| --- | --- |
| 0 | Reset the ABS_POS register |
| 1 | Copy the contents of the ASB_POS register to the MARK register |

Then a SoftStop takes place, but if the SW_MODE is set to 0 in the `/setSwMode` command, it will be a hardStop instead of a softStop. This command will keep the BUSY state until the motor stops.

### `/releaseSw (int)motorID (bool)ACT (bool)DIR`
- `motorID` : 1-4, 255
- `ACT` : 0-1
- `DIR` : 0-1

Timing: Always

When the motor rotates at minimum speed (5[step/s] by default), and the HOME switch pin becomes open, processing is done according to the ACT value. Then, hardStop takes place.
| DIR | Motor direction |
| --- | --- |
| 1 | Forward |
| 0 | Reverse |

### `/getHomeSw (int)motorID`
- `motorID` : 1-4, 255

Timing: Always

Gets the status of the HOME switch.

Response:

```
/homeSw (int)motorID (bool)swState (bool)direction
```
| swState | Status |
| --- | --- |
| 0 | Open, Unresponsive state |
| 1 | Closed, Reactive state | 

| DIR | Motor direction |
| --- | --- |
| 1 | Forward |
| 0 | Reverse |

### `/enableHomeSwReport (int)motorID (bool)enable`
Timing: Always

The following message is sent automatically when there is a change in the status of the HOME switch terminal of the specified motor.

```
/homeSw (int)motorID (bool)swState
```

- `motorID` : Motor ID (1-4)
- `swState` : 

| swState | Status |
| --- | --- |
| 0 | Open, Unresponsive state |
| 1 | Closed, Reactive state | 

### `/setHomeSwMode (int)motorID (bool)SW_MODE`
- `motorID` : 1-4, 255
- `SW_MODE` : 0-1

Timing: High Z state

Specifies whether to stop immediately when there is an input to the HOME switch terminal (switch mode).
| SW_MODE | Switch mode |
| --- | --- |
| 0 | HardStop interrupt|
| 1 | User disposal|

By default, it is set to 1 (User disposal).

### `/getHomeSwMode (int)motorID`
Timing: Always

Gets the above Switch mode.

Response:

``` 
/swMode (int)motorID (bool)swMode
```

### `/goHome (int)motorID`
- `motorID` : 1-4, 255

Timing: When BUSY is released

Moves according to the speed profile to the HOME position.

### `/goMark (int)motorID`
- `motorID` : 1-4, 255

Timing: When BUSY is released

Moves according to the speed profile to the MARK position.

### `/setMark (int)motorID (int)mark`
- `motorID` : 1-4, 255

Timing: Always

Sets the mark to the desired position.

### `/getMark (int)motorID`
- `motorID` : 1-4, 255

Timing: Always

Gets the position of MARK.

Response:

```
/mark (int)motorID (int)mark
```