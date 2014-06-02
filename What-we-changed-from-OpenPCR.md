What's different from OpenPCR?

* **Supports LGA1156 standard heat sinks**   
The box of NinjaPCR is designed to fit most of standard LGA1156 heat sinks like photo.
You can assemble NinjaPCR detaching from junk PCs.

* **Supports ATX and SFX power supply units**   
NinjaPCR is designed to fit both ATX and SFX power supply units, while OpenPCR supports only SFX. ATX is more popular than SFX.You need to cut proper side board when you switch from [ATX](https://github.com/hisashin/NinjaPCR/blob/master/cad/3d/BodyWood/n701_main_right_ATX.stl) to [SFX](https://github.com/hisashin/NinjaPCR/blob/master/cad/3d/BodyWood/n701_main_right_SFX.stl).

* **Available on many platforms, including Linux**   
Software of NinjaPCR is implemented as an application of [Google Chrome Packaged App](http://developer.chrome.com/apps/about_apps.html) supporting Windows, Mac OS X, Linux and Chrome OS.
OpenPCR's software is implemented as an Adobe AIR app but unfortunately the development of Adobe AIR platform is discontinued.
http://helpx.adobe.com/air/kb/install-32-bit-air-linux.html

* **The user interface is enhanced**   
LCD is removed and all parameters and new features are added to Chrome UI.
    * Temperature meters
    * Temperature graph
    * CSV logs

* **Modules are easy to re-use**   
OpenPCR disables Arduino's feature in order to be used as a USB storage by Adobe AIR.NinjaPCR uses Arduino without overwriting firmware so you can update easily and reuse Arduino for other purposes after class.Motor driver can also be separated from main board to reuse as a multi-purpose module.We expect them to be reused for many projects like cleaning water,emergency pump and so on.

* **Bending metal parts**   
We changed some designs of metal parts to decrease count and easy to build by bending instead of milling.