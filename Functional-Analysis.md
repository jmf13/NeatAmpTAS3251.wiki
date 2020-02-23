# Basic functions (minimum for Slave board)
* board Power ON sequence: /RESET_AMP after sufficient delay after power reached a sufficient level,
* board Voltage monitoring: /RESET_AMP in case of insufficient voltage (about 20V for ex),
* board FAULT management: /RESET_AMP after FAULT
* Power OFF sequence: /MUTE and /RESET from a GPIO state,


# Master board additional functions
* DSP registers programming of local board and slave boards,
* Volume management via board pot and update of volume registers with I2C for local board and slave boards,
* Software Mute function (via I2C).


# To implement from TAS3251 datasheet SLASEG6 –MAY 2018:
## Startup sequence
8.3.11.1 Power Up and Startup Sequence
The device analog front-end, including the DAC and DSP, are controlled independently of the output power
stage. Follow the sequence below to power up the digital front-end and power stage to begin playing audio.
1. Apply power to DAC_DVDD, DAC_AVDD, GVDD_x, and PVDD_x. The power supplies do not have a power
on sequence and can be powered on in any order.
2. Apply I2S or TDM clocks to the device to enable the internal system clocks.
3. Mute the left and right DAC channels, by setting Register 0x03, Bits 0 (right) and 4 (left) to '1'.
4. Set DSP coefficients and configuration settings through I2C (optional). The DSP will pass-through audio if no
registers are changed.
5. Bring the DSP out of standby by setting Register 0x02, Bit 7 (DSPR) to '1'.
6. Unmute the left and right DAC channels, by setting Register 0x03, Bits 0 (right) and 4 (left) to '0'.
7. Enable the amplifier output stage by setting the RESET_AMP pin high.
8. Play audio through I2S or TDM.

8.3.11.2 Power Down and Shutdown Sequence
Follow the sequence below to initiate standby and power down the digital front-end and power stage.
1. Stop audio playback.
2. Disable the amplifier output stage by setting the RESET_AMP pin low.
3. Mute the left and right DAC channels by setting Register 0x03, Bits 0 (right) and 4 (left) to '1'.
4. Optional: Put the DAC into a low-power mode register 0x02.
5. Optional: Remove voltage from all power supply rails.


## Fault management
8.3.10.8 Fault Handling
If a fault situation occurs while in operation, the device acts accordingly to the fault being a global or a channel
fault. A global fault is a chip-wide fault situation and causes all PWM activity of the device to be shut down, and
will assert FAULT low. A global fault is a latching fault and clearing FAULT and restarting operation requires
resetting the device by toggling RESET. Deasserting RESET should never be allowed with excessive system
temperature, so it is advised to monitor RESET by a system microcontroller and only allow releasing RESET
(RESET high) if the CLIP_OTW signal is cleared (high). A channel fault results in shutdown of the PWM activity
of the affected channel(s). Note that asserting RESET low forces the FAULT signal high, independent of faults
being present.

8.3.10.9 Output Power Stage Reset
Asserting RESET low initiates the device ramp down. The output FETs go into a Hi-Z state after the ramp down
is complete. Output pull downs are active both in SE mode and BTL mode with RESET low.
In BTL modes, to accommodate bootstrap charging prior to switching start, asserting the reset input low enables
weak pulldown of the half-bridge outputs.
Asserting reset input low removes any fault information to be signaled on the FAULT output, that is, FAULT is
forced high. A rising-edge transition on reset input allows the device to resume operation after a fault. To ensure
thermal reliability, the rising edge of reset must occur no sooner than 4 ms after the falling edge of FAULT.
