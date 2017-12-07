# [Gantt chart of project schedule](https://github.com/k2nxf/hareproject/blob/master/documents/Project_schedule_full.pdf)

## Week 1
* Form group

## Week 2
* Generate project ideas

## Week 3
* Decide on project
* discuss project requirements
* Create Wiki

### Weekly Progress Reports

**Abram Morphew: 10/15/2017** <br>
`--- Last Week ---`<br>
`* Revised proposal and graphic for consistency`<br>
`* Updated Resources page with external links`<br>
`* found potential VCA circuit`<br>
`* built current VCF design on breadboard`<br>
`* did initial LDR resistance test`<br>
`* started setup of Eclipse IDE for use with AVR`<br>
<br>
`--- Next Week ---`<br>
`* Finish testing of analog modules (VCA, VCF, DAC filter)`<br>
`* Develop routines for PWM output using AVR timers`<br>
`* Start schematics capture for in EagleCAD (at least power supply)`<br>
`* Order parts... lots and lots of parts pouring like waterfalls`<br>
<br>
`--- Issues ---`<br>
`* Addition of two analog pots (wet/dry and level) should be addressed`<br>
`* I would like to try using MV104 to improve frequency range of VCF`<br>

**Zachary Clark-Williams: 10/15/2017** <br>
`--- Last Week ---`<br>
`*Revise and update PDS for digital specs`<br>  
`*Research USB to Serial IC`<br>
`*Update Eagle CAD Version`<br>
`*Start PCB and schematic layout`<br>
`*Start to understand Eclipse IDE`<br>
<br>
`--- Next Week ---`<br>
`*Continue Eclipse IDE exploration`<br>
`*Finish rough draft PCB layout for digital`<br>
`*Order parts for digital side`<br>
<br>
`--- Issues ---`<br>
`*Need parts NOW.`<br>

**Adam Oester 10/17/2017** <br>
`--- Last Week ---`<br>
`* Research VCA and VCF`<br>
`* basic research on types of distortion and how they are achieved by altering waveforms`<br>
`* Setup EagleCAD and Eclipse IDE`<br>
`* Get familiarized with GitHub`<br> 
<br> 
`--- Next Week ---`<br>
`* Parts, Parts, Parts...Surface, Through-Hole, analog or digital`<br>
`* Complete block diagram of system`<br>
`* Schematics for several of the blocks`<br>
`* Start to collect CAD footprints for known parts`<br> 
`* Have bread-boarded versions of VCA and VCF`<br>
`* Start layout`<br>
<br>
`--- Issues ---`<br>
`* None yet :) `<br>

**Ryan Fallis 10/18/2017** <br>
`--- Last Week ---`<br>
`* Research VCA and VCF `<br>
`* Initial LDR and VCA test `<br>
`* Learn how to use Git`<br>
`--- Next Week ---`<br>
`* Make sure AVR toolchain plugin works in Eclipse IDE`<br>
`* Eagle CAD board layout`<br>
`* Test design blocks`<br>
`--- Issues ---`<br>
`* P.A.R.T.S. - Parts Anxiety Relief Through Selection`<br>

## Week 4
* Finalize project requirements 
* Begin researching parts 
* Create Schematic
* Begin board layout
* Begin prototyping

**Zachary Clark-Williams: 10/22/2017** <br>
`--- Last Week ---`<br>
`*Continue Eclipse IDE exploration`<br>
`*Finish rough draft PCB layout for digital`<br>
`*Order parts for digital side`<br>
<br>
`--- Next Week ---`<br>
`*Revise and Finish PCB schematic and digital section of board layout`<br>
`*Start working on code`<br>
<br>
`--- Issues ---`<br>
`*Need more time.`<br>

**Adam Oester 10/23/2017** <br>
`--- Last Week ---`<br>
`* Parts, Parts, Parts...Surface, Through-Hole, analog or digital`<br>
`* Complete block diagram of system`<br>
`* Schematics for several of the blocks`<br>
`* Start to collect CAD footprints for known parts`<br> 
`* Have bread-boarded versions of VCA and VCF`<br>
`* Start layout`<br>
<br> 
`--- Next Week ---`<br>
`* Write basic code to test VCF and VCA modules with PWM control`<br>
`* Finish schematics`<br>
<br>
`--- Issues ---`<br>
`* Work gets in the way `<br>

**Abram Morphew: 10/23/2017** <br>
`--- Last Week ---`<br>
`* VCF range extended in simulation by increasing feedback cap values`<br>
`* LED/LDR range tests successful (400-100k ohms w/ blue LED)`<br>
`* VCA bread board test with LED control successful (range 0.3 - 1 V out)`<br>
`* Finished schematic for analog modules`<br>
<br>
`--- Next Week ---`<br>
`* Finish up schematic for digital module and PSU`<br>
`* Update Documentation section of Wiki with schematic`<br>
`* Part order submitted for approval and placed with distributor`<br>
`* Develop firmware for PWM control of LED for testing`<br>
`* Start outlining Test Plan section of Wiki`<br>
`* Test VCA output under MCU control`<br>
<br>
`--- Issues ---`<br>
`* Need to re-configure AVR toolchain under Linux`<br>
<br>

**Ryan Fallis 10/23/2017** <br>
`--- Last Week ---`<br>
`* Make sure AVR toolchain plugin works in Eclipse IDE`<br>
`* Get more familiar with Eagle CAD and Git`<br>
`* Test design blocks`<br>
<br>
`--- Next Week ---`<br>
`* Test VCA and VCF with PWM control a la Arduino`<br>
`* Double check parts list`<br>
`* Schematics on lock`<br>
<br>
`--- Issues ---`<br>
`* Need to find sustainable method for less sleep`<br>
`* Haven't been listening to enough Metal lately`<br>
<br>

## Week 5
* Finalize Schematic and layout
* Order parts
* Send layout out for fabrication

**Abram Morphew: 10/30/2017** <br>
`--- Last Week ---`<br>
`* Performed initial tests of PWM DAC filter`<br>
`* Created DSP pass-through application for ATMega328`<br>
`* ordered first round of parts`<br>
`* finished first draft of analog modules in schematic`<br>
`* milled FT232 breakout board for breadboard testing of MCU flash ops`<br>
<br>
`--- Next Week ---`<br>
`* continued revision of PWM DAC for improved noise performance`<br>
`* start organizing code to include specific effect modules`<br>
`* adjust ADC input circuitry to prevent aliasing products`<br>
<br>
`--- Issues ---`<br>
`* DAC noise is an issue but seems manageable at this point`<br>
<br>

**Zachary Clark-Williams: 10/30/2017** <br>
`--- Last Week ---`<br>
`*Revise and Finish PCB schematic and digital section of board layout`<br>
`*Start working on code`<br>
<br>
`--- Next Week ---`<br>
`*Continue developing initialization script`<br>
`*R&D External SRAM Expansion`<br>
<br>
`--- Issues ---`<br>
`*Need more time`<br>

**Ryan Fallis 10/31/2017** <br>
`--- Last Week ---`<br>
`* Confirm BOM for parts ordered from Mouser `<br>
`* Troubleshoot Eclipse IDE AVR plugin issue `<br>
`* Initial Pot controlled PWM output test`<br>
<br>
`--- Next Week ---`<br>
`* Test VCA in/out with 0-5V stepped PWM LDR control`<br>
`* Test PWM DAC Filter`<br>
`* Test VCF / integrated VCF & VCA`<br>
<br>
`--- Issues ---`<br>
`* N/A `<br>

**Adam Oester 10/31/2017** <br>
`--- Last Week ---`<br>
`* Write basic code to test VCF and VCA modules with PWM control`<br>
`* Finish schematics`<br>
`* Layout FT232 Breakout board`<br>
`* Created detailed schedule and Gantt chart`<br>
<br> 
`--- Next Week ---`<br>
`* Test/breadboard Analog input`<br>
`* Test/breadboard PWM DAC Filter`<br>
`* Test/breadboard Analog output`<br>
<br>
`--- Issues ---`<br>
`* Still waiting on FT232 to arrive to solder breakout board `<br>

## Week 6
* Documentation recheck
* Control testing documentation for VCA, VCF, PWMDAC, PSU
* Testing for analog output
* Second design review
* Hardware initialization and DSP effect development

**Ryan Fallis 11/05/2017** <br>
`--- Last Week ---`<br>
`* Tested VCA with PWM control voltage`<br>
`* Got more familiar with Eagle CAD and Git`<br>
<br>
`--- Next Week ---`<br>
`* Test VCF and PWMDAC Filter `<br>
`* Test Analog In/Out Circuitry`<br>
`* Finalize LDR choice and build 12x`<br>
`* Design Review`<br>
<br>
`--- Issues ---`<br>
`* Need to reduce noise `<br>
<br>

**Abram Morphew: 11/05/2017** <br>
`--- Last Week ---`<br>
`* Tested PWMDAC filter and analog input/output circuitry`<br>
`* Made preparations for milling FT232 breakout board `<br>
`* Investigated noise sources in DAC output`<br>
`* Setup Autoleveller AE in order to ensure accurate milling with CNC machine`<br>
<br>
`--- Next Week ---`<br>
`* Make a complete prototype circuit on breadboard`<br>
`* Update schematic with minor changes needed after module testing`<br>
`* Organize code blocks for effects library`<br>
<br>
`--- Issues ---`<br>
`* Milling 16 mil traces for surface mount components is a challenge. `<br>
<br>

**Adam Oester 11/06/2017** <br>
`--- Last Week ---`<br>
`* Test/breadboard Analog input`<br>
`* Test/breadboard Analog output`<br>
`* Research ATmega328p bare metal "analog read" function`<br>
<br> 
`--- Next Week ---`<br>
`* Design Review`<br>
`* Begin board Layout`<br>
`* Research ATmega328p bare metal "analog write" function`<br>
`* Write basic psuedo-code for DSP effects`<br>
<br>
`--- Issues ---`<br>
`* Still fighting with git `<br>

**Zachary Clark-Williams: 11/08/2017** <br>
`--- Last Week ---`<br>
`*Continue developing initialization script`<br>
`*R&D External SRAM Expansion`<br>
<br>
`--- Next Week ---`<br>
`*Build Memory access file to allow easy of use with external memory`<br>
<br>
`--- Issues ---`<br>
`*Need to more time to develop initialization script`<br>

## Week 7
* Layout board with completed modules
* Continue testing and debug
<br>

**Abram Morphew: 11/13/2017** <br>
`--- Last Week ---`<br>
`* Added first order low pass filter to PWM output to filter noise from control voltage`<br>
`* Created PWM and ADC control utilities for ATMega328P`<br>
`* Began working with MCP4921 12-bit DAC to improve audio fidelity`<br>
<br>
`--- Next Week ---`<br>
`* Finish any tweaks to improve noise floor on prototype`<br>
`* Get supplies for soldering SMT components`<br>
<br>
`--- Issues ---`<br>
`* PWM outputs are generate noise even through the LEDs. `<br>
<br>

**Zachary Clark-Williams: 11/13/2017** <br>
`--- Last Week ---`<br>
`*Build Memory access file to allow easy of use with external memory`<br>
`*Fix pcb schematic issues`<br>
<br>
`--- Next Week ---`<br>
`*Program the memory functions`<br>
`*Set up the bootloader program to work through USB-FT232R to the Atmega`<br>
<br>
`--- Issues ---`<br>
`*Need to create eagle model for the SRAM chip`<br>

**Ryan Fallis 11/15/2017** <br>
`--- Last Week ---`<br>
`* Ran PWMDAC filter test using Real-time Spectrum Analyzer`<br>
<br>
`--- Next Week ---`<br>
`* Work on effects code`<br>
`* Eagle CAD board layout`<br>
<br>
`--- Issues ---`<br>
`* Quantum Mechanics`<br>

**Adam Oester 11/16/2017** <br>
`--- Last Week ---`<br>
`* Design Review`<br>
`* Finish board Layout and send to OSHpark for Tapeout`<br>
`* Research ATmega328p bare metal "analog write" function`<br>
`* Write basic psuedo-code for DSP effects`<br>
<br> 
`--- Next Week ---`<br>
`* Get soldering supplies and polish up SMT skills `<br>
`* Ensure we have all the parts on the BOM `<br>
<br>
`--- Issues ---`<br>
`* Having some issues with eagle board and schematic getting out of sync `<br>

## Week 8
* Assembly of first prototype board
* Continue testing and debug
<br>

**Adam Oester 11/21/2017** <br>
`--- Last Week ---`<br>
`* Get soldering supplies and polish up SMT skills `<br>
`* Ensure we have all the parts on the BOM `<br>
<br> 
`--- Next Week ---`<br>
`* Take a few breaths before the boards arrive and madness begins`<br>
`* Make parts kits for each board `<br>
`* Begin HARE power on tests`<br>
`* Begin module by module bring up of HARE`<br>
<br>
`--- Issues ---`<br>
`* None so far this week! `<br>

**Abram Morphew: 11/21/2017** <br>
`--- Last Week ---`<br>
`* Updated ADC routines to meet preferred sampling rate on ATMega328`<br>
`* Updated values DAC output filter to concur match DNL and INL figures from DAC`<br>
`* Added PWM to DC converter to reduce noise on VCA controls`<br>
<br>
`--- Next Week ---`<br>
`* Build up boards`<br>
`* Prepare enclosures for setup`<br>
<br>
`--- Issues ---`<br>
`* None at the moment... calm before the storm. `<br>
<br>

**Ryan Fallis 11/21/2017** <br>
`--- Last Week ---`<br>
`* Board Layout design review`<br>
<br>
`--- Next Week ---`<br>
`* Bring up HARE PCBs`<br>
`* Test individual modules during bring up`<br>
`* Work on enclosure setup`<br>
`* Design and make enclosure stencils`<br>
<br>
`--- Issues ---`<br>
`* Winter is coming`<br>

**Zachary Clark-Williams: 11/21/2017** <br>
`--- Last Week ---`<br>
`*Set up the bootloader program to work through USB-FT232R to the Atmega`<br>
`*Program the memory functions`<br>
<br>
`--- Next Week ---`<br>
`*Solder components to board`<br>
`*Finish SRAM communication function`<br>
<br>
`--- Issues ---`<br>
`*Need to drill and test parts of PCB for correct working`<br>

## Week 9
* Finish assembly of all boards
* Final testing and debugging
* Send off boards to Oshpark

**Ryan Fallis 11/28/2017** <br>
`--- Last Week ---`<br>
`* HARE PCB bring up`<br>
`* Last minute part order`<br>
<br>
`--- Next Week ---`<br>
`* Complete PCB bring up`<br>
`* MCU test`<br>
`* Work on enclosure setup`<br>
`* Design and make enclosure stencils`<br>
<br>
`--- Issues ---`<br>
`* Finals are coming`<br>

**Abram Morphew: 11/29/2017** <br>
`--- Last Week ---`<br>
`* Received boards from OSHPark`<br>
`* Built-up board and tested power plane`<br>
<br>
`--- Next Week ---`<br>
`* Finish board bring up procedures and test digital comm systems`<br>
`* Prepare enclosures for drilling`<br>
<br>
`--- Issues ---`<br>
`* Some parts hadn't been ordered. Waiting on those to arrive.`<br>
<br>

**Adam Oester 11/30/2017** <br>
`--- Last Week ---`<br>
`* Take a few breaths before the boards arrive and madness begins`<br>
`* Make parts kits for each board `<br>
`* Begin HARE power on tests`<br>
`* Begin module by module bring up of HARE`<br>
<br> 
`--- Next Week ---`<br>
`* Finish Bring up/power on tests`<br>
`* Verify bootloader and rom burn functionality`<br>
`* Verify firmware performs correct functions`<br>
<br>
`--- Issues ---`<br>
`* FT232RL's are confusing...`<br>

**Zachary Clark-Williams: 11/30/2017** <br>
`--- Last Week ---`<br>
`*Finalize digital parts of schematic and layout`<br>
`*Reacquaint with avrdude and how to boot load`<br>
<br>
`--- Next Week ---`<br>
`*Solder parts to board and test each module`<br>
<br>
`--- Issues ---`<br>
`*No time for SRAM communication function!`<br>

## Week 10
* Integrate hardware
* Complete final builds
* Final documentation review

**Adam Oester 12/5/2017** <br>
 
`--- Last Week ---`<br>
`* Finish Bring up/power on tests`<br>
`* Verify bootloader and rom burn functionality`<br>
`* Verify firmware performs correct functions`<br>
<br>
`--- Final Items ---`<br>
`* finish modding boards for bootloader buring functionality`<br>
`* create slides for presentation`<br>
`* drill holes and polish enclosure for hare`<br>
`* Final review of all documentation`<br>
`--- Issues ---`<br>
`* I've got a guitar pedal...Now I need to buy an electric guitar and amp.`<br>

**Zachary Clark-Williams: 11/30/2017** <br>
`--- Last Week ---`<br>
`*Solder Components to board and test each step and part/module`<br>
<br>
`--- Next Week ---`<br>
`*Enclosure drilling and mounting`<br>
`*Finalize board build and start testing`<br>
<br>
`--- Issues ---`<br>
`*No time for SRAM communication function!`<br>
`*Boot loader not working as pre-set!`<br>

**Abram Morphew: 12/05/2017** <br>
`--- Last Week ---`<br>
`* Serial communication debugging`<br>
`* Performed initial DC checks for devices on both power planes`<br>
`* Continued firmware development for effects and SRAM functionality`<br>
<br>
`--- Next Week ---`<br>
`* Drill and mount the circuit boards in the enclosures`<br>
`* Improve ADC noise cancellation if possible`<br>
<br>
`--- Issues ---`<br>
`* Just needs to be gussied up for the ball`<br>
<br>

**Ryan Fallis 12/6/2017** <br>
`--- Last Week ---`<br>
`* Solder all parts to board`<br>
`* Test DC power planes `<br>
`* Mod the hell outta the board`<br>
`--- Next Week ---`<br>
`* Make enclosure drill template`<br>
`* Complete build`<br>
`* Play guitar through the HARE beast`<br>
`--- Issues ---`<br>
`* My board is being a baby about it`<br>

## Week 11
* Present and Demo Project


***

