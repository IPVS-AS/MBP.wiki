In this quick start, we show you how to register in the MBP a Raspberry Pi, connected to a temperature sensor. The following steps are realized:

1. Registration of the Raspberry Pi
2. Registration of adapter software that extracts temperature sensor values and send it to the MBP
3. Registration of the temperature sensor

## 1. Registration of the Raspberry Pi
To enable the MBP to access the Raspberry Pi, it must be configured to be accessed by SSH. Therefore, a public RSA key needs to configured on the target Raspberry Pi. The corresponding private key needs to be provided during the registration of the Raspberry Pi on the MBP.  

In the **Main Navigation**, select **Devices** (1), and press the **'+' button** (2) to add a new device. Fill the properties (inclusive private key) of the Raspberry Pi and press **Register** (3). 

[[images/add-new-device.png | Registering new Raspberry Pi]]

After registration, the Raspberry Pi should be visible in the list of registered devices with the **State Available** (1), which means the Raspberry Pi can be found in the network and the MBP can access it with the provided private key.

[[images/add-new-device-list.png | Registered Raspberry Pi]]

## 2. Registration of adapter software

## 3. Registration of the temperature sensor
