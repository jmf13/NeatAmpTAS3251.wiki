# NeatAmp boards connectivity
Basic configuration:
* Connector: I2S (MCLK, SCLK, LRCK, SDIN, SDOUT)
* Connector: I2C (SDA, SCL, GND, 3.3V - Grove pinout)
* Pin Header: ADR, RESET_AMP, DAC_MUTE, FAULT, CLIP, GND
* Pin Header Fred Adjust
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

To achieve this, 2 options have been identified:
* Option 1: have a controller with different I2C pots: one controls boards 1&2, the second controls boards 3&4, and so on,
* Option 2: use the controllable address pin (ADR) of the TAS3251 chips:
    * the controller set "High" the ADR pin of the chip it needs to drive,
    * then it sends the I2C commands to the associated I2C address,
    * then sets "Low" the ADR pin of the chip,
    * this way, the controller can "address" multiple chips. 


* an external controller controls several NeatAmp boards



# Basic functions (minimum for Slave board)
* board Power ON sequence: /RESET_AMP after sufficient delay after power reached a sufficient level,
* board Voltage monitoring: /RESET_AMP in case of insufficient voltage (about 20V for ex),
* board FAULT management: /RESET_AMP after FAULT
* Power OFF sequence: /MUTE and /RESET from a GPIO state,


# Master board additional functions
* DSP registers programming of local board and slave boards,
* Volume management via board pot and update of volume registers with I2C for local board and slave boards,
* Software Mute function (via I2C).



