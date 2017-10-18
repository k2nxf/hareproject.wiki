## Product Design Specification
Authors: Abram Morphew, Adam Oester, Ryan Fallis, and Zachary Clark-Williams<br>
Team: #13<br>
Date Last Revised: 10-08-2017<br>

![](https://raw.githubusercontent.com/k2nxf/hareproject/master/documents/feature%20layout.jpg)

## Description
The H.A.R.E project is a digitally-controlled, hackable audio effect platform in a stompbox-style enclosure that allows performing musicians the ability to upload a desired effect to the hardware. This allows for an interface that's simple enough for use in a live environment but still provides a wide selection of possible audio effects. An ATMega328P 8-bit microprocessor in a dual in-line package (DIP) acts as a controller for analog voltage-controlled hardware providing very natural and musical tonal control without requiring full digital signal processing (DSP) capability. Socketed DIP integrated circuits (ICs) also allow users to change out operational amplifiers (opamps) quickly without having to solder components. 

## Key Features 
* No confusing and complicated digital menus
* User can choose desired effect and upload via USB from a personal computer
* Simple interface eliminates steep learning curve
* Musicians with programming skills can create their own effects

## Design Requirements
### Must
- 5-12V power supply
- Analog signal input from musical instrument.
- Analog output of modified signal.
- USB programmable on-board.
- Resolution must be greater than or equal to 10 bits.
- Greater than or equal to 32 kHz.
- 1 Effect programmed and available for pedal.
- 1 VCA - Controllable 4V range falling between 0 - 5V (approximately 20mV steps).
- 1 VCF - Capable of filtering signals below 16Hz and greater than 20kHz.
- Micro-Controller must be used.
- Must use 75% SMT devices and hand soldered.
- PCB must be a minimum of 2 layers and between 1 - 16 in^2 in area.

### Should
- 2 Loadable effects.
- MC Should be an Atmega328P.
- USB plug should be Molex USB shielded IO type B receptacle.
- Program-ability should utilize USB to TWI using FT260.
- Atmega328P Pins 28 and 27 should be MUXed to allow for FT260 input for programming and ADC IO capabilities.
- When in program mode, i.e. loading a new effect to the pedal, the USB connection to the port should disable all output pins placing the board in a program-only stasis. This will be accomplished by taping into the Molex to FT260 lines and routing the input verification signal to a system interrupt pin.

### May
- 4 Loadable effects.
- RGB LED's EVERYWHERE!
- Battery operate-able.
- Expertly designed graphics.
- STM32F4 processor upgrade.

