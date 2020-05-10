# Different sources about making PCB stencils with Laser Cutter
[Adafruit DIY Solder Paste Stencils on Kapton](https://learn.adafruit.com/smt-manufacturing/laser-cut-stencils)


[Laser Etching SMT Stencils Tutorial](https://lowpowerlab.com/2015/03/27/laser-etching-smt-stencils-tutorial/)


And associated video: 

[Video Laser cutting/etching SMT stencils from mylar (How to)](https://www.youtube.com/watch?v=zyB-01p7AtI)


[Instructable Polyimide (Kapton) PCB Solder Paste Stencil](https://www.instructables.com/id/Polyimide-Kapton-PCB-Solder-Paste-Stencil/)

Parameters that seem to work:
* Adafruit: for a 35W or 45W epilog, 30% speed and 100% power at 600 dpi made for a nice clean edge
* LowPowerLab: speed 470 mm/s 25W
* TTT: on my 50W laser I set .3mm Y step, 200mm/s speed and 12.5% power
* Instructable: For the Trotec Speed 300, which is a 80Watt laser, ENGRAVE.  75% Power.  10% Speed.  500 PPI

At the end, the TAS3251 was not difficult to solder using a "mini stencil" I made using a laser cutter and transparency films (the mylar ones that go in laser printers, 0.1mm thick)

The parameters used for the Trotec 400 laser cutter are:
* pads: raster, laser CO2, P:40, V:8, Freq:1000 (other working values: gravure CO2 P:20, V:4 ou 5, Freq:1000)
* border: Cut CO2, P:11, V:6, Freq 1000 (a bit too weak)  
![mini stencil](https://github.com/jmf13/NeatAmpTAS3251/blob/master/Pictures/IMG_20200502_205909.jpg)

And at the end... it worked
