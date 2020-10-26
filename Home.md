[日本語](https://github.com/kanta/STEP400_prototype/wiki/%E3%83%9B%E3%83%BC%E3%83%A0)
## Overview
Technical documents for STEP400.

The current firmware is based on [Open Sound Control](http://opensoundcontrol.org/) protocol. [Arduino Zero](https://www.arduino.cc/en/Guide/ArduinoZero) and official [Ethernet library](https://www.arduino.cc/en/reference/ethernet) compatible.
Stepper driver chips are STMicroelectronics's [powerSTEP01](https://www.st.com/en/motor-drivers/powerstep01.html) which provide most of functionalities as a stepper driver. If you take a look at the datasheet, it will be easier to understand the functions and commands.

## The current state of these documents
As the entire document is being developed, many sections are not yet written or formatted in a consistent manner.

I'm writing the Japanese version first and then translating it into English, but currently it's mostly in machine translation and not reviewed yet.

## Index
* [[Tutorial]]
* [[Connections and settings]]
  * Power supply and Motor
  * Sensor and Switch
  * [[Setup with a microSD card]]
  * [[Example parameter values for example steppers]]
* [[Function description]]
  * [[Voltage control and current control]]
  * [[Speed profile and types of motor motion]]
  * [[Homing and absolute position management]]
  * Servo mode
* OSC command reference
  * [[System settings and utilities]]
  * [[Alarm settings]]
  * [[Speed profile]]
  * [[KVAL and TVAL]]
  * [[Homing and Limiting]]
  * [[Absolute position management]]
  * [[Motor control]]
  * [[Stop and HiZ]]
  * [[Servo mode]]
* Technical information
  * [[Hardware]]
  * [[Compiling the Arduino sketch]]
