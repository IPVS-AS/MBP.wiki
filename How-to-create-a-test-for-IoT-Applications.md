In order to effectively test your IoT application, you should perform the following steps in sequence. To make the execution of the steps clearer to you, the creation and testing of an IoT application is shown using an example.

## 1. Consider and define a test case regarding your IoT application

<p align="center">
<img align="center" alt="Test case" src="https://user-images.githubusercontent.com/63781200/91657372-b5075b00-eac0-11ea-9363-f2b62c767578.png">
</p>

A **temperature decrease** in combination with an **outlier value** should be simulated by a **temperature sensor simulator**. With respect to the IoT application the following **rules **should be defined: 
* If the temperature is higher than 24°C &rarr; activate the air 
* If the temperature drops below 20°C &rarr; activate the heating

The test was **successful if only the heating is activated by the temperature drop**.


## 2. Register the extraction/control operators for the simulation of the Sensor and Actuator.

You can find the extraction/control operators for the [Sensor-](https://github.com/IPVS-AS/MBP/tree/master/resources/operators/extraction/simulators) and [Actuator](https://github.com/IPVS-AS/MBP/tree/master/resources/operators/control/simulators/actuator_adapter_testing)-Simulators in the linked links. 

Add them in `Main Navigation` &rarr; `Extraction/Control Operators` &rarr; press the `'+' button`.

<img align="center" alt="Register Sensor" src="
https://user-images.githubusercontent.com/63781200/91657814-72478200-eac4-11ea-9237-421d57ac6964.png">

## 3. Register the Testing Device, Actuator-Simulator and the necessary Sensor-Simulators 
Register the Testing Device, Actuator-Simulator and the necessary Sensor-Simulators you need for the test of your IoT-Application within the settings of the Testing-Tool (`Main Navigation` &rarr; `Testing-Tool` &rarr; `Screwdriver` ).

For the example  the Testing-Device, Testing-Actuator and the Temperature Sensor simulator are required.

If the operators for the the specific component is registered, you just have to click on `Register Simulator` for an automatically registration.

<table><tr>
<td> <img src="https://user-images.githubusercontent.com/63781200/91657928-6f995c80-eac5-11ea-8701-f8b8de0cc9c9.png" alt="Drawing" style="width: 250px;"/> </td>
<td> <img src="https://user-images.githubusercontent.com/63781200/91657929-71fbb680-eac5-11ea-8af4-d02fc676927f.png" alt="Drawing" style="width: 250px;"/> </td>
</tr></table>

## 4. Define the rules that are necessary for the your IoT-Application

*** Rule 1:**
** `event`: > One value of the temperature sensor simulator
** `condition`: > 1 event > 23°C
** `action`: >  activate the aircondition (actuator simulator)


**Rule 2:**
- `event`: > One value of the temperature sensor simulator
- `condition`: > 1 event < 20°C
- `action`: >  activate the heater (actuator simulator)

<img align="center" alt="Test case" src="https://user-images.githubusercontent.com/63781200/91657957-b1c29e00-eac5-11ea-8732-be38afeb322a.png
">
