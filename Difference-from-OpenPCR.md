What's different from OpenPCR?

* **Supports most of LGA1156 side-fan CPU coolers**   
The box of NinjaPCR is designed to fit almost all models of CPU coolers and heat sinks.
You can assemble a Makers Toy PCR device with a cooler detached from a old-fashioned or junk PCs.

* **Supports ATX and SFX power supply units**   
Makers Toy PCR is designed to fit both ATX and SFX power supply units, while OpenPCR supports only SFX. ATX power supplies are more common and easy to purchase compared to SFX ones.You need to cut proper side board when you make your own NinjaPCR.

* **Available on more platforms, including Linux**   
The software of NinjaPCR is implemented as an App on Google Chrome which supports Windows, Mac OS X, Linux and Chrome OS.
OpenPCR's software is implemented as an Adobe AIR app but unfortunately the development of Adobe AIR platform is discontinued.
http://helpx.adobe.com/air/kb/install-32-bit-air-linux.html

* **Arduino and motor driver module can be reused**   
In OpenPCR, Arduino firmware was overwritten because it must work as USB memory on Adobe AIR and it cannot be reused as Arduino without special tool.We switched app to Google Chrome so that you can reuse Arduino after experiments.Powerful motor driver Pololu MD01B is also removable so you can use it for other purposes. 

* **The user interface is enhanced**   
Some features are added to the user interface of OpenPCR. 
    * Temperature meters
    * Temperature graph
    * CSV logs

* **Modules are easy to re-use**   
OpenPCR disables Arduino's feature in order to be used as a USB storage. However, Makers Toy PCR uses Arduino boards without disabling the basic features in order that users can easily update the firmware and reuse them for other purposes. The motor driver is separated from the main circuit board as a multi-purpose module.