I use the following soldering sequence:
* solder all the bottom SMD,
* solder the remaining power supply SMD:R19, L5, C42 (use solder paste), J5 (for power connection)
* solder JP5.

=> test that I have 15V on associated pin from J18

* solder JP4, J15

=> Power with 17 to 20V (in order to limit the power sent to the board). Test that I have 3.3, 12, 15V generated. LED D5 is ON.
=> program the stm32 with a "Blink" to test correct operation and programming of the uC 

* solder TAS3251, 
=> double check by visual inspection that there are no solder bridges, no cold soldering, all solder paste melted...

* solder all remaining through hole components/Jumpers, by size, from smaller to taller
* Install Jumper on JP1: Forced Reset bt uC
* Install Jumper on J2 (Master)

=> power the board (17 to 20V)
!!! /FAULT may be RED - This can be normal if uC does not force the RESET to LOW  
=> check correctness for all voltage test points
=> AVDD should be 0V (TAS not initialized)
=> If all OK, power OFF

Then prepare for full operation:
* Connect I2S,
* Connect Pot for volume control (or anything else to be used to control Volume),
* I like to set 8R resistors at the outputs to have  a load (I use 2 22W 15R resistors in parallel on each channel)

!!! TAS3251 can operate at low level without heatsink. Easier for tests...
* Power ON
* Program the uC with full featured software

=> /FAULT should be OFF,
=> AVDD should be between 7V and 8V
=> if music playing and all OK, voltage at outputs should be moving around 0 with no DC value
=> If all OK, you can connect a test loudspeakers to check for music
 