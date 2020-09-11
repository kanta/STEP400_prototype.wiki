## Sample files for this tutorial
### Max (under development)
Since the Max sample covers the most information so far, we encourage you to [download Max](https://cycling74.com/downloads) and try with the following patch.
[STEP400_proto_r4.maxpat](https://www.dropbox.com/s/ho8j1dj120b6jcb/STEP400_proto_r4.maxpat?dl=0)

This is an exactly same file of:

https://github.com/kanta/STEP400_prototype/blob/master/rev4/STEP400_proto_r4.maxpat

### openFrameworks
https://github.com/ponoor/step-series-example-openFrameworks

### Unity
[https://github.com/ponoor/step-series-example-Unity](https://github.com/ponoor/step-series-example-Unity)

### Touch Designer
[https://github.com/ponoor/step-series-example-TouchDesigner](https://github.com/ponoor/step-series-example-TouchDesigner)
(under development)

## Connection
To simplify the conditions for this tutorial, we will assume that the PC and the board are connected 1:1 to a LAN. Of course, you can actually go through a network switch as well.
See [here](https://github.com/kanta/STEP400_prototype/wiki/%E6%8E%A5%E7%B6%9A%E3%81%A8%E8%A8%AD%E5%AE%9A) for more information on connecting the board to the motor and the power supply.

## Network settings
### Configutation Tool
You can change the network settings using the Configuration Tool (HTML+JavaScript) to generate a configuration file to be written into the microSD card, but we will use the default settings here, just leave the microSD slot empty.

### Board side
The DIP switch on the board must be set to 1. That is, only the digit 1 is ON, and all other digits are OFF. In this state, the board has the following network settings.

| item | assigned value |
| ---- | ---- |
| IP address | 10.0.0.101 |
| Reply address | 10.0.0.10 |
| OSC incoming port | 50000 |
| OSC outgoing port | 50101 |

### PC side
Set the fixed IP to the Ethernet port to which STEP400 is connected. Set it as follows.

| item | assigned value |
| ---- | ---- |
| IP address| 10.0.0.10 |
| Subnet mask | 255.255.255.0 |

How to set up a static IP depends on the operating system.

If you have no problems for these settings, you should be able to check the connection with commands like `ping 10.0.0.101` from a Terminal at Mac, or Command Prompt at Windows. 

## Check the connection
From here on, the actual operations will vary depending on the environment used for control, but we will only describe the actual Open Sound Control messages that are sent and received.

At first, the command `/setDestIp` has to be sent to STEP400 to tell it the return address of messages. The destination address is `10.0.0.101`, and the sending port is `50,000`. Until this command is received, STEP400 does not send any OSC messages. This is because the operation may become unstable if STEP400 continues to send OSC messages to a non-existent destination.
If `/setDestIp` is received without problems, you should get the following response. The receiving port is `50101`.

```
/destIp (int)destIp[0] (int)destIp[1] (int)destIp[2] (int)destIp[3] (bool)isNewDestIp
```

- `destIp[0-3]` : each bytes of destIp
- `isNewDestIp` : Indicates whether or not destIp has been changed. 1 if it has been changed, or 0 if the same address has already been set.

Now we're ready to exchange messages.

## Get the motor running
Let's send a command to run the motor. `/run (int)motorID (float)speed` command causes the motor to rotate at the specified speed.

`motorID` specifies which motor to run with the number printed on the board of STEP400. If you set the ID to `255`, you can send the command to all motors. This is available for most commands with an ID. So possibly values are 1,2,3,4, and 255.

`speed` specifies the speed and the direction of the motor. The range you can specify is -15625.0 - 15625.0, and the unit is [step/s]. If you're using a motor with 200 steps per revolution, you can specify `200.0` to make one revolution per second. If you specify a negative value, it will go backwards.

For example, to make one revolution in one second for a motor connected to connector number 1, the OSC message would look like this;

```
/run 1 200.
```

Does it work? If something is wrong with the motor and you want to stop it, specify `0.0` for `speed` or send a message `/hardHiZ 255` to stop all motors.

It probably didn't turn nicely in many cases. We need to adjust the parameters for the motor, so we'll continue to set it up.

## KVAL setting
In most of the cases, the reason of lacking smoothness in the motion is due to insufficient drive voltage (sometimes too high), which can be adjusted with the KVAL register. This specifies the voltage to drive the motor on a scale of 0 to 255, where 0 means 0V (cannot turn) and 255 means the motor drive voltage is almost the same as the power supply voltage. For example, if you are using a 24V power supply and you specify 128 for KVAL, the motor will be driven at about 12V.

KVAL is structured into four types as follows.

| KVAL name | function | initial value at STEP400 |
| --- | --- | --- |
| KVAL_HOLD | Holding KVAL | 0 |
| KVAL_RUN | Constant speed KVAL | 16 |
| KVAL_ACC | Acceleration KVAL | 16 |
| KVAL_DEC | Deceleration KVAL | 16 |

Let's adjust KVAL_RUN while rotating the motor at a constant speed.
Send this message to rotate the motor.

```
/run 1 200.
```

Although you can set only KVAL_RUN with the command `/setRunKval`, we will use the following message which can be set four KVALs at a time.

```
/setKval (int)motorID (int)holdKVAL (int)runKVAL (int)accKVAL (int)setDecKVAL
```

`motorID` is `1-4, 255` as same as `/run`, and KVAL is 0-255 for all. Let's set KVAL to `0` for stopping, and gradually increase the value for acceleration and deceleration to the same value as KVAL for constant speed.

```
/setKval 1 0 24 24 24
```

This message specify the first motor KVAL as 0 for holding, rest of it are 24 (approximately 9% of the power supply voltage). Gradually increase the numbers as follows, and somewhere along the line the motor will begin to turn quietly.

```
/setKval 1 0 32 32 32
```

As you increase KVAL, the torque will increase, but the motor will generate more heat and the vibration will increase again, so adjust it to suit the load.


