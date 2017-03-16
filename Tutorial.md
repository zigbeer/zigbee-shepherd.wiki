This tutorial will show you how to build a ZigBee IoT network with [`zigbee-shepherd`](https://github.com/zigbeer/zigbee-shepherd#readme). Let's control your ZigBee devices and do something fun!  

## Table of Contents  

1. [Hardware](#Hardware)
2. [How to use zigbee-shepherd?](#Usage)
3. [A simple application](#SimpleApp)
4. [Installing Node.js on a Raspberry Pi 3](#Rasp3)

<a name="Hardware"></a>
<br />
## 1. Hardware
Use CC2530 or CC2531 as the Coordinator.  

### Step1. Prepare your hardware  

* **SmartRF05EB + CC2530EM**  
![CC2530 DK](https://cloud.githubusercontent.com/assets/14177449/19920549/5fb77b48-a114-11e6-8c89-412de0cf9d61.png)

* **CC2531 USB Dongle**  
![CC2531 USB Dongle](https://cloud.githubusercontent.com/assets/14177449/19920475/c7e6ea92-a113-11e6-9736-31a4f44651a7.png)

### Step2. Connect your CC2530/31 to your PC  
![Connect to PC](https://cloud.githubusercontent.com/assets/14177449/19920601/b0b3a60c-a114-11e6-878e-e1f478a8d25b.png)

### Step3. Programming the SoC with ZNP image file  
**Download:**
* [TI SmartRF Flash Programmer : FLASH-PROGRAMMER](http://www.ti.com/tool/flash-programmer)
* [CC2530ZNP.hex](https://github.com/zigbeer/documents/blob/master/zigbee-shepherd/CC2530ZNP-Test.rar)
* [CC2531ZNP.hex](https://github.com/zigbeer/documents/blob/master/zigbee-shepherd/CC2531ZNP-Test.rar)

![Programmer](https://cloud.githubusercontent.com/assets/14177449/19922082/f4903884-a11b-11e6-8c03-0c7afe20a6ff.png)
