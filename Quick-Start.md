In this :rocket: quick start, we show how to connect an IoT device (Raspberry Pi) and a temperature sensor to  the MBP, in order to visualize temperature values in the MBP dashboard. The following steps will be executed:

> 1. Registration of the Raspberry Pi
>
> 2. Registration of the operator that extracts temperature sensor values and send it to the MBP
>
>    (As an alternative, it is possible to register an operator that simulates the extraction of temperature values)
>
> 3. Registration of the temperature sensor

Hardware setup:

> * a [Raspberry Pi 3](https://www.raspberrypi.org/products/raspberry-pi-3-model-b-plus). To enable the MBP to access the Raspberry Pi, it must be configured to be accessed by **SSH** through a private key or login
> * a [LK base board](http://www.linkerkit.de/index.php?title=LK-Base-RB_2) or an arbitrary AD converter
> * a [LK temperature sensor](http://www.linkerkit.de/index.php?title=LK-Temp) plugged to the `A0 analog input` of the LK base board

<p align="center">
<img alt="Raspberry Pi 3" src="https://github.com/IPVS-AS/MBP/wiki/images/quick-start/raspi-3.png" height="200">
<img alt="LK base board" src="https://github.com/IPVS-AS/MBP/wiki/images/quick-start/LK-Base-RB2.jpg" height="200">
<img alt="LK temperature sensor" src="https://github.com/IPVS-AS/MBP/wiki/images/quick-start/LK-Temp.png" height="200">
</p>


------

Once you [installed the MBP](https://github.com/IPVS-AS/MBP/wiki/Installation), please register a new user and log in in the MBP (see  [How to create users](https://github.com/IPVS-AS/MBP/wiki/How-to-create-users)).

## 1. Registration of the Raspberry Pi

:warning:**Important**: To enable the MBP to access the Raspberry Pi, configure it to be accessed by SSH through a private key or login. The private key and/or user credentials will be asked by the MBP during the registration of the Raspberry Pi.  

After logging in the MBP, press the `Devices`button in the dashboard to go the devices view. Alternatively, you can reach the devices view also through the navigation on the left: `Main Navigation > IoT Hardware > Devices`.  

<p align="center">
<img alt="press devices in the dashboard" src="https://github.com/IPVS-AS/MBP/wiki/images/quick-start/select-device.png" height="200">
</p>


In the devices view, press the :heavy_plus_sign: button (2) to add a new device. Fill the properties (inclusive private key or credentials) of the Raspberry Pi and press `Register`(3). 

![Device1](https://user-images.githubusercontent.com/44437898/98525225-7d631f00-2278-11eb-83b3-5e39a52efe5b.png)

After registering your device, the Raspberry Pi should be visible in the list of devices with the state <span style="background-color:green; color:white"> Connected </span>  (1). This means the Raspberry Pi can be found in the network and the MBP can connect to it with the provided private key/credentials. If the device has other state, take a look in the [device states](https://github.com/IPVS-AS/MBP/wiki/Device-State) documentation to find out more about it.

![Device2](https://user-images.githubusercontent.com/44437898/98526032-91f3e700-2279-11eb-81b7-9dd8c72360a4.png)



Here a short demonstration video summarizing the above instructions for you:



![device](https://user-images.githubusercontent.com/44437898/98524392-74258280-2277-11eb-8d8c-2d31efd51d6c.gif)



For more details, please see [How to register devices](https://github.com/IPVS-AS/MBP/wiki/How-to-register-devices).



## 2. Registration of the extraction operator

![operator](https://user-images.githubusercontent.com/44437898/98535833-0e40f700-2287-11eb-9930-c1ed951566cd.gif)


An extraction operator is the required software (e.g., python script) to bind sensors to the MBP.
Examples of such operators can be found in [the MBP Operators Repository](https://github.com/IPVS-AS/MBP/tree/master/resources/operators). In this example we use the operator provided in [MBP Operators Repository / extraction / LK-temperature_raspberry-pi](https://github.com/IPVS-AS/MBP/tree/master/resources/operators/extraction/LK-temperature_raspberry-pi), which contains a python script to read sensor values measured by the [LK temperature sensor](http://www.linkerkit.de/index.php?title=LK-Temp).

In the **Main Navigation**, select **Extraction/Control Operators** (1) and press the **'+' button** (2) to add the new operator. Fill the properties (inclusive example operator files) and press **Register** (3). After registration, the new operator should be visible in the list of registered operators.

![Operator](https://user-images.githubusercontent.com/44437898/98536221-b656c000-2287-11eb-8512-6f3c9f81ad38.png)

## 3. Registration of the temperature sensor

![sensor](https://user-images.githubusercontent.com/44437898/98554063-95e72f80-22a0-11eb-9d6a-791aa395482a.gif)

In this last step, go to **Main Navigation** and select **Sensors** (1), press the **'+' button** (2) to add a new sensor. Fill the properties, choose the previously created **Operator** (3) and **Device** (4)  and press **Register** (5).

![Screenshot 2020-11-09 at 15 39 17](https://user-images.githubusercontent.com/44437898/98555062-c085b800-22a1-11eb-8347-566662718a9e.png)


After registration, the Sensor should be visible in the list of registered sensor. Selected the **registered sensor** (6), to show the detailed view.

![Screenshot 2020-11-09 at 15 42 18](https://user-images.githubusercontent.com/44437898/98555398-2e31e400-22a2-11eb-9005-45064581e639.png)

In the sensor details view, press the **Install operator button** (7). 

![Screenshot 2020-11-09 at 15 45 53](https://user-images.githubusercontent.com/44437898/98555818-ab5d5900-22a2-11eb-84c0-85d761f0b794.png)

In the sensor details view, press the **Start operator button** (8). 

![Screenshot 2020-11-09 at 15 52 12](https://user-images.githubusercontent.com/44437898/98556692-9b924480-22a3-11eb-9ba6-a7c8ffea73bc.png)

Once it is started, the sensor values can be visualized in the diagrams **live values** and **historical values**.


![Screenshot 2020-11-09 at 15 48 38](https://user-images.githubusercontent.com/44437898/98556278-2757a100-22a3-11eb-8aa1-2af211b2dfb4.png)

![Screenshot 2020-11-09 at 15 48 55](https://user-images.githubusercontent.com/44437898/98556287-2a529180-22a3-11eb-9ec7-6ebdb7d50289.png)