# Project Specific
[Project Design Specification](https://github.com/k2nxf/hareproject/wiki/Product-Design-Specification)  
[Bill of Materials](https://docs.google.com/document/d/1LwoUheSsrTmCxnvpKU2BBQXkDIldlElFblJ_o4rkGsc/edit#)

# Datasheets
Atmel Atmega328P [DataSheet](http://www.atmel.com/Images/Atmel-42735-8-bit-AVR-Microcontroller-ATmega328-328P_Datasheet.pdf)   
FTDI FT232R [DataSheet](http://www.ftdichip.com/Support/Documents/DataSheets/ICs/DS_FT232RL.pdf)  
Molex USB Shielded IO Type B Receptacle [Datasheet](http://www.mouser.com/ds/2/276/0670689000_IO_CONNECTORS-172150.pdf)  
TI 6:2x1 MUX [Datasheet](http://www.ti.com/lit/ds/symlink/ts3a27518e.pdf)  

# Schematics
[Initial EagleCAD Schematic](https://github.com/k2nxf/hareproject/blob/master/schematics/HARE_schematic_10172017.sch)

# Hardware Module Test Cases
## Voltage-controlled Amplifier (VCA)
### Test Case
* Unity gain
* Control voltage range 0-5V 
* 0.2V per step with 1V input @ frequency of 1kHz

### Test Results 10/16/17 (Pass)
* Gain: 0.992
* 0.14V per step

## Voltage-controlled Filter (VCF)
### Test Case
* Cutoff frequency of < 100 Hz and > 10 kHz over control voltage range
* Control voltage range (0-5V)

### Test Results 10/31
* Not yet performed

## PWM DAC Filter
### Test Case
* -60dB at 32.5 kHz

### Test Results
* Not yet performed