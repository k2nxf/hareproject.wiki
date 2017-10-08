# Product Design Specification (PDS)
## Authors: Abram Morphew, Adam Oester, Ryan Fallis, and Zachary Clark-Williams
## Date Last Revised: 10-08-2017

### This document contains requirements and specifications for the H.A.R.E. project.

### Design Requirements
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

