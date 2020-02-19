# NeatAmp boards connectivity
Basic configuration:
* Connector: I2S (MCLK, SCLK, LRCK, SDIN, SDOUT)
* Connector: I2C (SDA, SCL, GND, 3.3V - Grove pinout)
* Pin Header: ADR, RESET_AMP, DAC_MUTE, FAULT, CLIP, GND
* Pin Header Freq Adjust
* Pin Header: Volume by external pot (+3.3V, AI, GND)
* Pin Header: 9xGPIO (9xDI, GND) for various purposes
* Pin Header for uC programming (same as pinout as ST-Link)
* Jumper for ADR sectection
* Jumper for "Reset controlled by uC" / "Forced RESET_AMP"

Additions to be populated if needed:
* Connector: Oscillator Sync Interface (OSC-IOP, GND, OSC-IOM)
* Pin Header: additional I2C
* Pin Header: Aux Power 3.3V, 12V, 15V

# Concepts of Operation for Multiple amplifier boards:

As the purpose of the project is to design an "amplification brick" and not enforce stringent options, the design is open to several different options.

One of the important drivers for multiple TAS3251 control is that the chip can only have 2 different I2C addresses. This is OK for 2x2 ways speakers, but the design shall be able to implement 3 ways speakers or additional subwoofers. So ideally, up to 4 NeatAmp boards should be possible to work together. 

To achieve this, 2 options are identified:
* Option 1: have a controller with different I2C pots: one controls boards 1&2, the second controls boards 3&4, and so on,
* Option 2: use the controllable address pin (ADR) of the TAS3251 chips:
    * the controller set "High" the ADR pin of the chip it needs to drive,
    * then it sends the I2C commands to the associated I2C address,
    * then sets "Low" the ADR pin of the chip,
    * this way, the controller can "address" multiple chips. 

Both options can be used with the NeatAmp:
* an external controller controls several NeatAmp boards in slave mode,
* one NeatAmp board acts as master board, and with its embedded uC controls at the same time another NeatAmp board in slave mode, on the main I2C bus,
* one NeatAmp board acts as master board, and with its embedded uC controls at the same time another NeatAmp board in slave mode, on the I2C2 bus,
* one NeatAmp board acts as master board, and with its embedded uC controls at the same time other NeatAmp boards selecting them using the ADR pin trick,
* ...

Software in the NeatAmp uC can be developed and adapted to support those different configurations.

# Concepts of Operation for DSP configuration

The NeatAmp board offers several options for the configuration of the DSP regosters of the TAS3251:
* by an external controller, using the main I2C bus,
* by the NeatAmp board uC, the registers being hard coded in the uC code (header file),
* by the NeatAmp board uC, the parameters being stored in the board EEprom,
* other scenarios to be imagined with the available bricks 
