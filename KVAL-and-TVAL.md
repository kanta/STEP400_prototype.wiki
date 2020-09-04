### `/setKval (int)motorID (int)holdKVAL (int)runKVAL (int)accKVAL (int)setDecKVAL`
- `motorID` : 1-4, 255
- `holdKVAL` : 0-255
- `runKVAL` : 0-255
- `accKVAL` : 0-255
- `setDecKVAL` : 0-255

Timing: Always

Sets the four KVALs together.

### `/getKval (int)motorID`
- `motorID` : 1-4, 255

Timing: Always

Get the four KVALs together.

Response:

```
/kval (int)motorID (int)holdKVAL (int)runKVAL (int)accKVAL (int)setDecKVAL
```
### `/setHoldKval (int)motorID (int)holdKVAL`
- `motorID` : 1-4, 255
- `holdKVAL` : 0-255

Timing: Always

Sets only KVAL when stopped.

### `/setRunKval (int)motorID (int)runKVAL`
- `motorID` : 1-4, 255
- `setRunKVAL` : 0-255

Timing: Always

Sets only KVAL in constant speed operation.

### `/setAccKval (int)motorID (int)accKVAL`
- `motorID` : 1-4, 255
- `accKVAL` : 0-255

Timing: Always

Sets only KVAL during acceleration.

### `/setDecKval (int)motorID (int)decKVAL`
- `motorID` : 1-4, 255
- `decKVAL` : 0-255

Timing: Always

Sets only KVAL during deceleration.

### `/setTval (int)motorID (int)holdTVAL (int)runTVAL (int)accTVAL (int)setDecTVAL`
- `motorID` : 1-4, 255
- `holdTVAL` : 0-127
- `runTVAL` : 0-127
- `accTVAL` : 0-127
- `setDecTVAL` : 0-127

Timing: Always

Sets the four TVALs together.

In STEP 400, the TVAL is as follows.

| TVAL | Setting value[mA] |
| --- | --- |
| 0 | 78mA |
| 1 | 156mA |
| ... | ... |
| 127 | 9,984mA |

### `/getTval (int)motorID`
- `motorID` : 1-4, 255

Timing: Always

Get the four TVAL types together.

Response:

```
/tval (int)motorID (int)holdTVAL (int)runTVAL (int)accTVAL (int)setDecTVAL
```
### `/setHoldTval (int)motorID (int)holdTVAL`
- `motorID` : 1-4, 255
- `holdTVAL` : 0-255

Timing: Always

Sets only TVAL when stopped.

### `/setRunTval (int)motorID (int)runTVAL`
- `motorID` : 1-4, 255
- `setRunTVAL` : 0-255

Timing: Always

Sets only TVAL in constant speed operation.

### `/setAccTval (int)motorID (int)accTVAL`
- `motorID` : 1-4, 255
- `accTVAL` : 0-255

Timing: Always

Sets only TVAL during acceleration.

### `/setDecTval (int)motorID (int)decTVAL`
- `motorID` : 1-4, 255
- `decTVAL` : 0-255

Timing: Always

Sets only TVAL during deceleration.
