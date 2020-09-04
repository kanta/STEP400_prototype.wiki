### `/enableUvloReport (int)motorID (bool)enable`
Timing : Always

The following messages are sent when UVLO (Undervoltage Lockout) occurs in the specified motor driver.

```
/uvlo (int)motorID
```

- `motorID` : Motor ID (1-4)

UVLO occurs when the voltage supplied to the motor driver falls below 9.2 V, with or without notification. In this state, the motor cannot be operated. It will be reset when the supply voltage is above 10.4V.

### `/enableThermalStatusReport (int)motorID (bool)enable`
Timing : Always

The following message is sent automatically when there is a change in the temperature status (thermalStatus) of the specified motor driver.

```
/thermalStatus (int)motorID (int)thermalStatus
```
- `motorID` : Motor ID (1-4)
- `thermalStatus` : 0-3

| TH_STATUS | Thermal status | Set condition | Release condition |
| --- | --- | --- | --- |
| 0 | Normal | - | - |
| 1 | Warning | 135℃ | 125℃ |
| 2 | Bridge shutdown | 155℃ | 145℃ |
| 3 | Device shutdown | 170℃ | 130℃ |

In the Bridge shutdown and Device shutdown states, the motor goes into the High Z state with or without notification.

### `/enableOverCurrentReport (int)motorID (bool)enable`
Timing : Always

The following messages are sent when the specified motor driver goes into an overcurrent state (OCD, Over Current Detection).

```
/overCurrent (int)motorID
```
- `motorID` : モータのID (1-4)

When an overcurrent state is reached, the device automatically enters the High Z state regardless of whether notification is given. The threshold can be set with `/setOverCurrentThreshold`.

### `/setOverCurrentThreshold (int)motorID (int)OCD_TH`
Timing : Always

- `motorID` : 1-4, 255
- `OCD_TH` : 0-31

Set the overcurrent threshold. The thresholds are as follows: 312.5 mA to 10 A in increments of 312.5 mA.

| OCD_TH | Overcurrent detection threshold |
| --- | --- |
| 0 | 312.5mA |
| 1 | 625mA |
| ... | ... |
| 30 | 9.6875A |
| 31 | 10A |

You will get the same response as the following `/getOverCurrentThreshold` to see the actual value.

### `/getOverCurrentThreshold (int)motorID`
Timing : Always

Get the threshold of overcurrent.

Response :

```
/overCurrentThreshold (int)motorID (float)overCurrentThreshold
```
- `overCurrentThreshold`: thresholds in mA.

### `/enableStallReport (int)motorID (bool)enable`
Timing : Always

When a stall is detected by the specified motor driver, the following message is sent automatically.

```
/stall (int)motorID
```

- `motorID` : Motor ID (1-4)

The threshold can be set by `/setStallThreshold`.

### `/setStallThreshold (int)motorID (int)STALL_TH`
- `motorID` : 1-4, 255
- `STALL_TH` : 0-31

Timing : Always

Set the threshold for stall detection. The thresholds are as follows: 312.5mA to 10A in increments of 312.5mA.

| STALL_TH | Stall detection threshold |
| --- | --- |
| 0 | 312.5mA |
| 1 | 625mA |
| ... | ... |
| 30| 9.6875A |
| 31 | 10A |

You will get the same response as the following `/getStallThreshold` to see the actual value.

### `/getStallThreshold (int)motorID`
Timing : Always

Get the stall detection threshold.

Response :

```
/stallThreshold (int)motorID (float)stallThreshold
```
- `stallThreshold`: thresholds in mA.
