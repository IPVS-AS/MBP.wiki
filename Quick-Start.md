In this quick start, we show you how to register in the MBP a Raspberry Pi, connected to a temperature sensor. The following steps are realized:

 1. Registration of the Raspberry Pi  
 2. Registration of the operator that extracts temperature sensor values and send it to the MBP  
 3. Registration of the temperature sensor  

## 1. Registration of the Raspberry Pi

![device](https://user-images.githubusercontent.com/44437898/98524392-74258280-2277-11eb-8d8c-2d31efd51d6c.gif)

To enable the MBP to access the Raspberry Pi, it must be configured to be accessed by SSH through a private key or login. Therefore, the private key and/or user credentials need to be provided to the MBP during the registration of the Raspberry Pi.  

In the **Main Navigation**, select **Devices** (1), and press the **'+' button** (2) to add a new device. Fill the properties (inclusive private key) of the Raspberry Pi and press **Register** (3). 

![Device1](https://user-images.githubusercontent.com/44437898/98525225-7d631f00-2278-11eb-83b3-5e39a52efe5b.png)

After registration, the Raspberry Pi should be visible in the list of registered devices with the **State Available** (1), which means the Raspberry Pi can be found in the network and the MBP can access it with the provided private key.

![Device2](https://user-images.githubusercontent.com/44437898/98526032-91f3e700-2279-11eb-81b7-9dd8c72360a4.png)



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

In the sensor details view, press the **Start operator button** (7). 

![Screenshot 2020-11-09 at 15 48 15](https://user-images.githubusercontent.com/44437898/98556256-21fa5680-22a3-11eb-98ec-83b5bf6208dd.png)

Once it is started, the sensor values can be visualized in the diagrams **live values** and **historical values**.


![Screenshot 2020-11-09 at 15 48 38](https://user-images.githubusercontent.com/44437898/98556278-2757a100-22a3-11eb-8aa1-2af211b2dfb4.png)

![Screenshot 2020-11-09 at 15 48 55](https://user-images.githubusercontent.com/44437898/98556287-2a529180-22a3-11eb-9ec7-6ebdb7d50289.png)