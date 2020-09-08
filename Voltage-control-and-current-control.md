## The difference between voltage control and current control
The driver chip used in the STEP400, PowerSTEP01, has two modes: voltage control and current control. The initial state of STEP400 is voltage-controlled. The difference between these modes is clearly summarized in a presentation by STMicroelectronics here.

[STDevCon19_3.6_Using Powerstep01.pdf](https://www.st.com/content/dam/AME/2019/developers-conference-2019/presentations/STDevCon19_3.6_Using%20Powerstep01.pdf)

The differences for the users can be summarized as follows;

- Current control: noisy, but can rotate up to high speed
- Voltage control: Can only turn at low speeds, but turns beautifully and quietly

## KVAL and TVAL
KVAL controls the voltage in the case of voltage control, and TVAL controls the current in the case of current control. Although they are physically the same register inside the driver, the firmware keeps them as separate values and rewrites them when switching modes to avoid unintended values.

## Notes on mode switching
To switch between voltage control and current control, the motor must be in a high impedance (High Z)state. In addition, since the microstepping mode can only be used up to 1/16 in current control, it will switch to 1/16 if the value is lower than that. When the microstepping mode is switched, the coordinate system is also changed.
