## Purpose
This is the master list of everything that Controls Team is in charge of writing drivers for.  


## Device List
* ICM-20948 Accelerometer
  * [Datasheet](https://www.invensense.com/wp-content/uploads/2016/06/DS-000189-ICM-20948-v1.3.pdf)
  * Protocol: I2C
  * Purpose: <todo/>
* CAT24C32 EEPROM
  * [Datasheet](https://www.onsemi.com/pub/Collateral/CAT24C32-D.PDF)
  * Protocol: I2C
  * Purpose: Contains a unique identifier for each board for programmatically identifying them
* SN65hvd255 CAN Transceiver 
  * [Datasheet](https://www.ti.com/lit/ds/symlink/sn65hvd255.pdf)
  * Protocol: CAN
  * Purpose: Facilitating control of the battery management system and the motor controller.
* NPP-301A-100A Pressure Sensor
  * [Datasheet](https://www.mouser.com/datasheet/2/18/AAS-920-297B-NovaSensor-NPP-301-031414-web-1315805.pdf)
  * Protocol: Analog Signal
  * Purpose: Measure the ambient pressure of the pod
* MCP9808 Temperature Sensor
  * [Datasheet](http://ww1.microchip.com/downloads/en/DeviceDoc/MCP9808-0.5C-Maximum-Accuracy-Digital-Temperature-Sensor-Data-Sheet-DS20005095B.pdf)
  * Protocol: I2C
  * Purpose: Measure the ambient temperature of the pod.


## Disclaimer
This page is most likely not a comprehensive list. If you find yourself working on a driver for a device not on this list, feel free to add it.