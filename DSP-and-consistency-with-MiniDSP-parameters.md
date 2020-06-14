When configuring the DSP for my LX-Minis, I noticed that I had not the same effect for Peak EQ from:
- configuration for MiniDSP,
- configuration for STM32 code, TI PPC3, or Charlie Laub tools (see DIYAudio and [Charlies audio pages ](http://audio.claub.net/index.html)

Except for the Peak EQ, other things I was using where fine. For my first project, trying to use LAPSDA, I worked by trial and errors to find a set of parameters that fitted. For the Stm32 DSP code implementation, I copy pasted directly the Biquad parameters from the MiniDSP Excel sheet from [MiniDSP Advanced Biquad Filter Programming](https://www.minidsp.com/applications/advanced-tools/advanced-biquad-programming).

The came the TAS3251, I encountered the same situation. More confident, I digged in the implementation of the equations, and especially the TI implemention as described in [slaa447 - Configure the Coefficients for Digital Biquad Filters in TLV320AIC3xxx Family](http://www.ti.com/lit/an/slaa447/slaa447.pdf) 

Equations are the same for MiniDSP spreadsheet and TI application note. But finally I spotted the difference.

In the equations, when Q appears, it is the Q you see in the interface or that you set.

In other implementations, including TI, when Q appears, it is in fact QxA which is used, with A = 10^(Gain/40)

From slaa447: Q - Quality factor (except in peaking EQ, A·Q is the qualify factor)

From : [Audio Cookbook](http://shepazu.github.io/Audio-EQ-Cookbook/audio-eq-cookbook.html)
the EE kind of definition, except for peakingEQ in which A*Q is the classic EE Q. That adjustment in definition was made so that a boost of N dB followed by a cut of N dB for identical Q and f0/Fs results in a precisely flat unity gain filter or "wire".

**So, if you have parameters F, positive Gain, Q for the miniDSP, on some other systems (like TAS3251), you need to apply F, Gain and Q.A (with A = A = 10^(Gain/40))**

**If negative Gain, Q for the miniDSP, on some other systems (like TAS3251), you need to apply F, Gain and Q/A**

Edit: Looks like it gets quite near from the rights values, but not exactly spot on for hih Q values (at least negative) 

It happens that the TI PPC3 software, and its graphical interface does not allow to program all required Biquads fior the LX-Mini:
* Q is limited to 10, where higher numbers are required for the LX-Mini
* The shelf filters don't have a Q parameter

So the option will be to enter Biquads values manually. Important: for TAS3251, the biquads coefficients have to be scaled so that no coeff is greater than 1, using the process described in section 6 of [slaa447 - Configure the Coefficients for Digital Biquad Filters in TLV320AIC3xxx Family](http://www.ti.com/lit/an/slaa447/slaa447.pdf)

I developped an Excel sheet for that. What is not well explained in this slaa447 TI app note, is that this scaling of the coefficients have an affect on the gain (obvious when you think to it), which has to be compensated somewhere, for ex in the Gain stage of the signal processing branch. Looking at how PPC3 implements this, it looks like:
- if "gain" is selected and a value given < 0db => this is in b0 biquad value (b1, b2, a1, a2 =0)
- if "gain" is > 0db, then it is done "somewhere" else (not identified yet)

Best option will be to compute the factors in the excel sheet, combine them, stranslate them in dB and push that in one of the filters. 