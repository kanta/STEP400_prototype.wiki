# Connection
To simplify the conditions for this tutorial, we will assume that the PC and the board are connected 1:1 to a LAN. Of course, you can actually go through a network switch as well.
See [here](https://github.com/kanta/STEP400_prototype/wiki/%E6%8E%A5%E7%B6%9A%E3%81%A8%E8%A8%AD%E5%AE%9A) for more information on connecting the board to the motor and the power supply.

# Network settings
## Board side
The DIP switch on the board must be set to 1. That is, only the digit 1 is ON, and all other digits are OFF. In this state, the board has the following network settings.

| item | assigned value |
| ---- | ---- |
| IP address | 10.0.0.101 |
| Reply address | 10.0.0.10 |
| OSC receive port | 50000 |
| OSC transmit port | 50101 |

## PC side
Set the fixed IP to the Ethernet port to which STEP400 is connected. Set it as follows.

| item | assigned value |
| ---- | ---- |
| IP address| 10.0.0.10 |
| Subnet mask | 255.255.255.0 |

If you have no problems for these settings, you should be able to check the connection with commands like `ping 10.0.0.101` from a Terminal (Command Prompt for Windows). 

# Check the connection
From here on, the actual operations will vary depending on the environment used for control, but we will only describe the actual Open Sound Control messages that are sent and received.

At first, the command `/setDestIp` has to be sent to STEP400 to tell it the return address of messages. The destination address is `10.0.0.101`, and the sending port is `50,000`. Until this command is received, STEP400 does not send any OSC messages. This is because the operation may become unstable if STEP400 continues to send OSC messages to a non-existent destination.
If `/setDestIp` is received without problems, you should get the following response. The receiving port is `50101`.
```
/destIp (int)destIp[0] (int)destIp[1] (int)destIp[2] (int)destIp[3] (bool)isNewDestIp
```
- `destIp[0-3]` : each bytes of destIp
- `isNewDestIp` : Indicates whether or not destIp has been changed. 1 if it has been changed, or 0 if the same address has already been set.

Now we're ready to exchange messages.

# KVAL settings

# Speed profiles

# Get the motor running

# Type of motions