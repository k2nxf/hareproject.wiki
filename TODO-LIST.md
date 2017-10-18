
## TODO Week 3:
* ~~Start firmware~~
* ~~find a mux and look into muxing ft260 into pins on atmega~~
* ~~finalize the VCA desgin~~
* ~~analyze and simulate the VCF~~
* ~~Start to Create a BOM~~
* ~~Submit our project proposal idea~~
* ~~email faust or greenberg about proposal~~

## TODO Week 4:
* ~~start breadboarding and testing modules~~
* ~~lock down analog hardware power/control voltage requirements~~
* ~~start layout designs in conjunction with enclosure~~

## TODO Week 5:
* order any additional parts
* build and test AVR uploading with FT232RL breakout board
* bread board entire prototype circuit with AVR
* create first effect(s) for testing with prototype
* create first draft of Eagle schematic and board layout
* mill proto-board for sizing within enclosure

## Module Notes

### Power Supply
* Flesh out PSU specs (e.g. Vcc = 9.6V, Vmcu = 5v, Vbias = 4.8V, Vd = 3.3V)
* Determine if additional regulators are needed. (at least 1x LM7805)

### MCU
* Develop routines for controlling PWM outputs w/ control registers
* Develop MCU to USB UART routines 
* MUX and digital circuitry layout

### VCA
* Design a number of sketches and simulate
* Possible IC solutions: [LM13700](http://www.ti.com/lit/ds/symlink/lm13700.pdf)
* The best likely solution is:
![LED VCA](http://sound.whsites.net/articles/vca-f6.gif)

### VCF
* Increase control voltage frequency range ( ~100 Hz < fc < 10 kHz)
* Determine ideal diode for control voltage (CV)

### Noise Filtration Technique
* LED under PWM control into a photocell?
* DC filters
* Timer manipulation on MCU

## Firmware 
* Devise a standard for initializing the hardware
* Develop LFO generation routines. 
