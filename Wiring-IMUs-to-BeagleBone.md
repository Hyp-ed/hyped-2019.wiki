Connections needed:
* Clock: **SCL** - BeagleBone Port 22
* **D0** - BeagleBone Port 21
* **D1** - BeagleBone 18
* Ground: **DGND** - BeagleBone Port 1/2
* Power: **VDD 3.3V** - BeagleBone Port 3/4

Connect all IMUs with broadcasting wiring to IMU as follows:
* **SCL** of BeagleBone connects to **SCL** of IMUs
* **D0** of BeagleBone connects to **AD0** of IMUs
* **D1** of BeagleBone connects to **SDA** of IMUs
* **VDD** of BeagleBone connects to **VCC** of IMUs
* **DGND** of BeagleBone connects to **GND** of IMUs

Additionally each IMU needs an individual address (**(N)CS** on the IMUs).
These need to be connected to the **GPIO_XY** ports of the BeagleBone (first is GPIO_66 on port 7 of the second connector board). Each IMU needs its own GPIO port used to address the sensor in the code!

MPU object creation: `MPU9250(log, **66**, 0x08, 0x00)` e.g. to create MPU instance to address IMU connected at GPIO_66 port.

For entire visualisation of BeagleBone ports, see [BeagleBone Pinout](http://www.toptechboy.com/wp-content/uploads/2015/06/beaglebone-black-pinout.jpg).