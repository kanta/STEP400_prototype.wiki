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

Then softStop, but if the SW_MODE is set to 0 in the `/setSwMode` command, it will be a hardStop instead of a softStop. This command will keep the BUSY state until the motor stops.

### `/releaseSw (int)motorID (bool)ACT (bool)DIR`
- `motorID` : 1-4, 255
- `ACT` : 0-1
- `DIR` : 0-1

Timing: Always

When the actuator rotates at minimum speed (5[step/s] by default) in the specified direction and the HOME switch pin becomes open, it will perform processing according to the value of ACT. Then, it will be a hardStop.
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
| swState | State |
| --- | --- |
| 0 | Open, Unresponsive state. |
| 1 | Closed, Reactive state. | 

| direction | Motor direction |
| --- | --- |
| 1 | Forward |
| 0 | Reverse |


### `/enableHomeSwReport (int)motorID (bool)enable`
Timing: Always

指定したモータのHOMEスイッチ端子の状態に変化があったら自動で下記のメッセージを送信します。

```
/homeSw (int)motorID (bool)swState
```

- `motorID` : モータのID (1-4)
- `swState` : 

| swState | 状態 |
| --- | --- |
| 0 | Open, 反応していない状態 |
| 1 | Closed, 反応している状態 | 


### `/setHomeSwMode (int)motorID (bool)SW_MODE`
- `motorID` : 1-4, 255
- `SW_MODE` : 0-1

タイミング：HiZ状態

HOMEスイッチ端子に入力があった際に即時停止するかどうか(Switch mode)を指定します。
| SW_MODE | Switch mode |
| --- | --- |
| 0 | HardStop interrupt （即時停止する）|
| 1 | User disposal （停止しない）|

初期状態では1のUser disposalになっています。

### `/getHomeSwMode (int)motorID`
タイミング：常時

上記のSwitch modeを取得します。

返答:

``` 
/swMode (int)motorID (bool)swMode
```

### `/goHome (int)motorID`
- `motorID` : 1-4, 255

タイミング：BUSY解除時

HOME位置までスピードプロファイルに従って移動します。

### `/goMark (int)motorID`
- `motorID` : 1-4, 255

タイミング：BUSY解除時

MARK位置までスピードプロファイルに従って移動します。

### `/setMark (int)motorID (int)mark`
- `motorID` : 1-4, 255

タイミング：常時

markを任意の位置に設定します。

### `/getMark (int)motorID`
- `motorID` : 1-4, 255

タイミング：常時

MARKの位置を取得します。

返答:

```
/mark (int)motorID (int)mark
```