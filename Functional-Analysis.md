# NeatAmp boards features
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




# Basic functions (minimum for Slave board)
* board Power ON sequence: /RESET_AMP after sufficient delay after power reached a sufficient level,
* board Voltage monitoring: /RESET_AMP in case of insufficient voltage (about 20V for ex),
* board FAULT management: /RESET_AMP after FAULT
* Power OFF sequence: /MUTE and /RESET from a GPIO state,


# Master board additional functions
* DSP registers programming of local board and slave boards,
* Volume management via board pot and update of volume registers with I2C for local board and slave boards,
* Software Mute function (via I2C).



