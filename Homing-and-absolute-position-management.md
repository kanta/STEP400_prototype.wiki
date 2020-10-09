## Stepper motor and homing
When the system powers up, it's unknown where the motor is currently positioned. It could be pointing in various directions depending on the timing of the last time the system was shut off.

Also, if an external force exceeding the limit is applied to the stepper motor, the step will slip out of alignment (**stall**). If this happens, the motor will continue to work with a misalignment between the programmed and physical positions.

Therefore, applications that have a position or orientation must use sensors to detect a reference position at startup or periodically. This action is called **homing**.

## Sensor and switch
![Two configuration of homing sensor](http://ponoor.com/manage/wp-content/uploads/2020/10/two-homing-sensors.png)

Photointerrupters are often used as home sensors. On the left, a white resin attached to the slider blocks the photointerrupter's light-emitting and light-receiving parts. On the right is an example of a rotary table, where the photo interrupter responds to the black screws.

Other devices are also used, such as microswitches, or photoelectric sensors.

## Homing functions of STEP400
STEP400 has two connectors for each axis, HOME and LIMIT, which can be connected to sensors and switches. Also 5V power supply for sensors is supplied to each connector.

### HOME
It is connected directly to the motor driver chip and can be used in conjunction with the driver's homing function. Usually, this connector is used for the home sensor.

### LIMIT
Some applications may require two sensors. For example, a slider has a limited operating range, and if it stalls during operation, it may collide with either end. In such a case, installing sensors on both ends of the slider will prevent collision.

The motor can be forced to stop when these pins respond, but it can also be used as a simple switch input to separate it from the motor operation. For example, you can connect a push button and receive an OSC message when it is pressed.

### Homing commands
STEP400 has the following homing commands inherited from the Motor Driver Chip PowerSTEP01.

### `/goUnitl`
First, use this command to move toward the home sensor. The motor will decelerate to a stop when the home sensor reacts (if set up as such).
-> [`/goUntil`](https://github.com/kanta/STEP400_prototype/wiki/%E5%8E%9F%E7%82%B9%E5%BE%A9%E5%B8%B0#gountil-intmotorid-boolact-floatspeed)

### `/releaseSw`
The position where the motor stops is the home! However, strictly speaking, the `/goUnitl` command does not stop immediately, but decelerates to a stop, so it stops off from the point at where the sensor responds. This command moves slowly in the opposite direction from the current position and stops immediately when the sensor is no longer responsive.
-> [`/releaseSw`](https://github.com/kanta/STEP400_prototype/wiki/%E5%8E%9F%E7%82%B9%E5%BE%A9%E5%B8%B0#releasesw-intmotorid-boolact-booldir)

Both commands can be set to reset the current position to zero as soon as the sensor responds. -> [`/getHomeSwMode`](https://github.com/kanta/STEP400_prototype/wiki/%E5%8E%9F%E7%82%B9%E5%BE%A9%E5%B8%B0#sethomeswmode-intmotorid-boolsw_mode)

See this video for an example of these commands and their operation. 
[https://youtu.be/AydxbL6-a_g](https://youtu.be/AydxbL6-a_g)

## Normal open and normal close
### electrical connection
Let's consider "sensors react" a little more strictly.
The pin assignments of HOME and LIMIT connectors are as follows.
| Pin number | Function |
| ---- | ---- |
| 1 | GND |
| 2 | Switch/Sensor input |
| 3 | 5V Power Output | 

Each sensor pin on HOME and LIMIT is pulled up with 3.3V.
To connect the switch, connect the GND (#1) and the sensor terminal (#2). When the switch is pressed, it is connected to the GND pin and the voltage drops from 3.3V to 0V.
When the voltage changes from HIGH level to LOW level (a.k.a. **Falling Edge**), it is judged that the sensor has responded.

In the case of a sensor, taking [EE-SX671A] (http://www.ia.omron.com/product/item/2219/) as an example, the connection is as follows.

![EE-SX671A Diagram](http://ponoor.com/manage/wp-content/uploads/2020/10/ee-sx67.jpeg)

| Pin number | Function | Sensor pin |
| ---- | ---- | ---- |
| 1 | GND | - |
| 2 | Switch/Sensor input | OUT |
| 3 | 5V Power Output |  + |

## Whether light enters or is blocked when the sensor reacts
This is the part you need to consider carefully before shopping for a sensor.

![Dark on or Light on](http://ponoor.com/manage/wp-content/uploads/2020/10/sensor_dark_light.png)

In the left case, the light enters the sensor at the home position, but in the right case, the light is blocked at the home position.

There are two types of sensors, one that turns on when light enters and the other that turns on when light is interrupted. In the case of the above Omron sensor, the action is toggled by shorting out the "L" terminal and the "+" terminal.

The structure and sensor must be combined so that the sensor pin goes from HIGH to LOW at the home position.

## For rotary tables

In the above picture, for example, the response position of the home sensor will be different between clockwise and counterclockwise by the size of the hole in the left rotary table. In STEP400, both HIGH to LOW and LOW to HIGH changes of the home sensor can be notified by an OSC message. This message also includes the rotation direction, so you can align the home position if you case it according to the rotation direction.
-> [`/enableHomeSwReport`](https://github.com/kanta/STEP400_prototype/wiki/%E5%8E%9F%E7%82%B9%E5%BE%A9%E5%B8%B0#enablehomeswreport-intmotorid-boolenable)
