### `/goUntil (int)motorID (bool)ACT (float)speed`
#### Argument
|Argument|Range|Description|
|---|---|---|
|motorID|1-4, 255|motor ID|
|ACT|0-1||
|speed|-15625 - 15625 [step/s]||

| ACT | Processing |
| --- | --- |
| 0 | Reset the ABS_POS register |
| 1 | Copy the contents of the ASB_POS register to the MARK register |

#### Executable timing
Always

#### Description
When the actuator rotates at the specified speed and the HOME switch terminal is closed, processing is performed in accordance with the ACT value.
Then softStop, but if the SW_MODE is set to 0 in the `/setSwMode` command, it will be a hardStop instead of a softStop. This command will keep the BUSY state until the motor stops.

### `/releaseSw (int)motorID (bool)ACT (bool)DIR`
#### Argument
|Argument|Range|Description|
|---|---|---|
|motorID|1-4, 255|motor ID|
|ACT|0-1||
|DIR|0-1||

| DIR | Motor direction |
| --- | --- |
| 1 | Forward |
| 0 | Reverse |

#### Executable timing
Always

#### Description
When the actuator rotates at minimum speed (5[step/s] by default) in the specified direction and the HOME switch pin becomes open, it will perform processing according to the value of ACT. Then, it will be a hardStop.

### `/getHomeSw (int)motorID`
#### Argument
|Argument|Range|Description|
|---|---|---|
|motorID|1-4, 255|motor ID|

#### Executable timing
Always

#### Description
Gets the status of the HOME switch.

#### Response
```
/homeSw (int)motorID (bool)swState (bool)direction
```

|Argument|Range|Description|
|---|---|---|
|motorID|1-4, 255|motor ID|
|swState|0-1|State|
|direction|0-1|direction|

| swState | State |
| --- | --- |
| 0 | Open, Unresponsive state. |
| 1 | Closed, Reactive state. | 

| direction | Motor direction |
| --- | --- |
| 1 | Forward |
| 0 | Reverse |

### `/enableHomeSwReport (int)motorID (bool)enable`
#### Argument
| Argument | Range | Description |
| --- | --- | --- |
| motorID | 1-4, 255 |  motor ID |
| enable | 0-1 | 1:Enable, 0:Disable |

#### Executable timing
Always

#### Description
指定したモータのHOMEスイッチ端子の状態に変化があったら自動で下記のメッセージを送信します。

```
/homeSw (int)motorID (bool)swState (bool)direction
```

|Argument|Range|Description|
|---|---|---|
|motorID|1-4, 255|motor ID|
|swState|0-1|State|

| swState | State |
| --- | --- |
| 0 | Open, 反応していない状態 |
| 1 | Closed, 反応している状態 | 

| direction | Motor direction |
| --- | --- |
| 1 | Forward |
| 0 | Reverse |

### `/setHomeSwMode (int)motorID (bool)SW_MODE`
#### Argument
|Argument|Range|Description|
|---|---|---|
|motorID|1-4, 255|motor ID|
|SW_MODE|0-1|state|

| SW_MODE | Switch mode |
| --- | --- |
| 0 | HardStop interrupt （即時停止する）|
| 1 | User disposal （停止しない）|

初期状態では1のUser disposalになっています。

#### Executable timing
HiZ状態

#### Description
HOMEスイッチ端子に入力があった際に即時停止するかどうか(Switch mode)を指定します。

### `/getHomeSwMode (int)motorID`
#### Argument
|Argument|Range|Description|
|---|---|---|
|motorID|1-4, 255|motor ID|

#### Executable timing
Always

#### Description
上記のSwitch modeを取得します。

#### Response
``` 
/swMode (int)motorID (bool)swMode
```

|Argument|Range|Description|
|---|---|---|
|motorID|1-4, 255|motor ID|
|swMode|0-1||

### `/goHome (int)motorID`
#### Argument
|Argument|Range|Description|
|---|---|---|
|motorID|1-4, 255|motor ID|

#### Executable timing 
BUSY解除時

#### Description
HOME位置までスピードプロファイルに従って移動します。

### `/goMark (int)motorID`
#### Argument
|Argument|Range|Description|
|---|---|---|
|motorID|1-4, 255|motor ID|

#### Executable timing
BUSY解除時

#### Description
MARK位置までスピードプロファイルに従って移動します。

### `/setMark (int)motorID (int)mark`
#### Argument
|Argument|Range|Description|
|---|---|---|
|motorID|1-4, 255|motor ID|
|mark|||

#### Executable timing
Always

#### Description
markを任意の位置に設定します。

### `/getMark (int)motorID`
#### Argument
|Argument|Range|Description|
|---|---|---|
|motorID|1-4, 255|motor ID|

#### Executable timing
常時

#### Description
MARKの位置を取得します。

#### Response
```
/mark (int)motorID (int)mark
```

|Argument|Range|Description|
|---|---|---|
|motorID|1-4, 255|motor ID|
|mark|||