# Basic functions (minimum for Slave board)
* board Power ON sequence: /RESET_AMP after sufficient delay after power reached a sufficient level,
* board Voltage monitoring: /RESET_AMP in case of insufficient voltage (about 20V for ex),
* board FAULT management: /RESET_AMP after FAULT
* Power OFF sequence: /MUTE and /RESET from a GPIO state,


# Master board additional functions
* DSP registers programming of local board and slave boards,
* Volume management via board pot and update of volume registers with I2C for local board and slave boards,
* Software Mute function (via I2C).



