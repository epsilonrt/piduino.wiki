**What was done ?**

* GPIO modeling, GPIO connectors and pins  
* Creation of database model and addition of all variants of Raspberry Pi, Nano Pi Neo, Neo2, Neo Plus 2, M1, M1 Plus.  
* Creation of SoC access layers for Broadcom BCM283X and AllWinner Hx.  
* Creating `pido` and `pinfo` utilities  
* Switching iomap in C++  
* Creating virtual classes IoDevice and FileDevice
* analogWrite() with GPIO software PWM feature (Polling with thread) 
* Emulate setup() and loop() for Arduino compatibility (in Arduino.h)
* Cleaning the architecture detection  
* I2C Bus API  
* SPI Bus API  
* Serial Port API  
* Arduino Classes (String, Print, Stream....)  
* Update README  
* Man Pages for pido and pinfo  
* Hardware PWM Pin support for BCM2835
* Hardware PWM Pin support for AllWinnerH

**The rest of the things to do**:

* Creating a web page
* `pidbman` for managing the database of boards with Qt (in development [pidbman](https://github.com/epsilonrt/piduino/tree/dev-pidbman/database/pidbman)) 
* Enabling daemon mode for loop()
* analogWrite() with Software PWM feature (Kernel driver module)
* analogWrite() with external DAC ([IIO](https://01.org/linuxgraphics/gfx-docs/drm/driver-api/iio/intro.html))  
* analogRead() with external ADC or Sensor ([IIO](https://01.org/linuxgraphics/gfx-docs/drm/driver-api/iio/intro.html))  
* Database Doxygen Documentation (English)  
