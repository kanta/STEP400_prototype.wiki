## The difference between voltage control and current control
The driver chip used in the STEP400, PowerSTEP01, has two control modes: **voltage control** and **current control**. The initial state of STEP400 is voltage-controlled. The difference between these modes is clearly summarized in [this presentation PDF](https://www.st.com/content/dam/AME/2019/developers-conference-2019/presentations/STDevCon19_3.6_Using%20Powerstep01.pdf) by STMicroelectronics.

The differences for the users can be described as follows;

- Voltage mode turns quietly and smoothly, but only works at low speeds.
- Current mode is noisy, but can rotate to high speeds.

## Test with STEP400
Here is a video about:
- The difference between constant voltage control and constant current control
- The difference between full-step and micro-stepping drive

[https://youtu.be/ydPHQfc22kQ](https://youtu.be/ydPHQfc22kQ)

First, the motor is run under constant voltage control (hereinafter referred to as “**voltage mode**”). After around 800step/sec, the motor cannot run properly and starts to vibrate, then it stalls at about 1,400step/sec and stops completely. The motor runs quietly until the vibration starts, but in this video, a microphone is attached to the motor so that we can capture the smallest noise.

Next, the motor is switched to constant current control (hereinafter referred to as "**current mode**"). It is noisy, but it can rotate up to high speed. In this setting, we were able to achieve more than 11,000 steps/sec.


## KVAL and TVAL
**KVAL** registers controls the voltage in the case of voltage control, and **TVAL** registers controls the current in the case of current control. Although they are physically the same registers inside the driver, the firmware keeps them as separate values and rewrites them when switching modes to avoid unintended values.


## Voltage mode setting
In the voltage mode of STEP400, registers called KVAL can be used to specify what percentage of the power supply voltage should be applied to the motor. Also, if a higher voltage power supply is applied, more current may flow than necessary when the motor is spinning at low speed. To adjust for this current imbalance, there is a group of registers to compensate for relatively lower applied voltage at low speeds and higher applied voltage at higher speeds. The calculation of these register values is described in the [STMicroelectronics application note](https://www.st.com/resource/en/application_note/dm00061093-voltage-mode-control-operation-and-parameter-optimization-stmicroelectronics.pdf).

We have calculated the register values for some of the motors based on our actual measurements and have made them available in the form of configuration files. We have only a small number of these motors at the moment, but we hope to add them gradually.

https://github.com/kanta/STEP400_prototype/wiki/Example-parameter-values-for-example-steppers

## Current mode setting
In current mode, the TVAL registers are used to set the target current value, which can be set up to 5A in increments of 78mA in STEP400. You still need a high voltage power supply to deliver the target current when you're spinning at high speed. 
Although the PowerSTEP01's original capability is controllable up to 10A, the STEP400 has an upper limit of 5A due to the power rating limitation of the current sensing resistor. At a 5A phase current, the torque is quite strong, and the tiniest mistake can lead to great danger. In these situations it is better to use industrial drivers.

## Notes on switching modes
To switch between voltage control and current control, the motor must be in a high impedance (High Z)state.

In addition, the microstepping is limited to minimum 1/16 in current mode. Any lower value of 1/16 will work as 1/16. 

