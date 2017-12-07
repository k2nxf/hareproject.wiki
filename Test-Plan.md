## Extensive Final Product Test Plan
Hareproject test plan can be found [here](https://github.com/k2nxf/hareproject/blob/master/documents/Team%2013%20-%20HW%207%20Test%20Plan.pdf)

## Module Testing
<br>
## LDR Resistance
### Test Case
* determine LDR resistance range using multiple color LEDs
* Vcc = 5V with max current of 30 mA

### Test Results 10/16/2017
| LED Color | Range (Ohms) | 
|-----------|--------------|
| Blue      | 380 - 100k   |
| Yellow    | 500 - 100k   |
| Red       | 600 - 100k   |
| White     | 280 - 1M     |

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
* Ideally -60dB at 32.5 kHz
* Input signal of 0.55 V @ 1 kHz

### Test Results
* Measured noise floor is -42.6 dB below the the input signal
* Most likely acceptable performance with added gain on input signal<br>

![](https://github.com/k2nxf/hareproject/raw/master/measurements/HARE_PWMDAC_20171105c.png)

## Analog Input/Output Circuitry 
### Test Case
* Input signal pass-through at unity gain or better

### Test Result 
* CH1: Input signal
* CH2: Output signal
* Added feedback capacitor to attenuate frequencies > 10 kHz
<br>

**ANALOG INPUT: Gain 4.05 @ 1 kHz**
![](https://github.com/k2nxf/hareproject/raw/master/measurements/HARE_Analog_input_20171105a.png)

**ANALOG OUTPUT: Gain 8.07 @ 1 kHz**
![](https://github.com/k2nxf/hareproject/raw/master/measurements/HARE_Analog_out_20171105a.png)

## Digital Signal Processor
### Test Case
* Input to output pass-through (ADC->DAC)

### Test Result 
**SPI COMMUNICATION TEST: SCK on CH1 / MOSI on CH2**
![](https://github.com/k2nxf/hareproject/raw/master/measurements/HARE_SPI_SCK_MOSI_20171115.png)

