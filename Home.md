**Welcome to the NeatAmpTAS3251 wiki!**

This project is about the software part of the NeatAmp, an audio amplifier based on Texas Instrument (TI) TAS3251 chip.

The discussion about the project can be found here [[design log] Neat 2x170W I2S in, I2C controlled, integrated DSP amp (TAS3251)](https://www.diyaudio.com/forums/class-d/325826-design-log-neat-2x170w-i2s-i2c-controlled-integrated-dsp-amp-tas3251.html)

The purpose of the project is to design the "amplification brick" of digital centered audio systems, like systems based on Raspberry Pi, or PC music servers relying on digitalized music files. Some versatile and cheap micro-controllers (uC) have also rich audio features very suitable for audio projects like multi I2S or SPDIF outputs and DSP functions (like used in [Why-Stm32-is-interesting](https://github.com/jmf13/Const_DSP_I2S_DAC/wiki/Why-Stm32-is-interesting)).

The sound quality shall be High. Not a "No compromize" quality, but sort of 95% of that quality for a fraction of the price (adjusted pareto rule :-). The quality shall be above the Chinese common offer around class D amps, where often design cuts the corners and needs retrofitting and "tuning" to have target performance.

Target applications are classic stereo systems, but more specifically multi channel active speakers, for which there are less easy to implement options for the hobbyist.

A key idea is modularity. The amplification module shall easily interface with generic, open (manufacturer independant) and well spread protocols. This ensures the possibility to be used in various projects, and on the long term:

* I2S for the audio streams (reference interface since the beginning)
* I2C for the control of the device (propocol that we can find in any uC

The DSP in feature opens possibilities of removing analog filters, easy performance of tests and experiments on filters, easy implementation of active speakers with oly one digital in wire....

As much as possible the design of the "brick" shall not enforce usage options. I should, as far as possible, let the end user choose how he wants to use the amplification chip. This is a key difference with the ready made amps, where the cheap price comes with an heavy lack of flexibility. Some flexibility for the tuning of some key components would be an advantage (like output selfs and caps).

The final system should be cost competive with the latest Hypex fusion plates DIYclassd.com. 300€ for 2x125W + DSP + Power supply. Is it achievable to have a similar thing for 100€ ?

Last, It should be possible to build from PCB by the hobbyist, with achievable SMD soldering. This is to ensure that even if no manufacturing, the design could be useful to hobbyists. 

The board finally embeds a stm32F030C8T6 uC that allows base functions and multiple functional scenarios:
* board Power ON sequence: /RESET_AMP after sufficient delay after power reached a sufficient level,
* board Voltage monitoring: /RESET_AMP in case of insufficient voltage (about 20V for ex),
* board FAULT management: /RESET_AMP after FAULT
* Power OFF sequence: /MUTE and /RESET from a GPIO state,
* DSP registers programming of local board and slave boards,
* Volume management via board pot and update of volume registers with I2C for local board and slave boards,
* Software Mute function (via I2C),
* Management of slave boards,
* ... 

There is also an I2C 256K EEprom for parameters and DSP configurations storage.

A 3D rendring of the PCB:
![](https://github.com/jmf13/NeatAmpTAS3251/blob/master/Pictures/TAS3251_3D.JPG)

![Under operation](https://github.com/jmf13/NeatAmpTAS3251/blob/master/Pictures/IMG_20200510_144029.jpg)

As of the 10/05/02/2020 boards are working on the bench. Everything looks fine !