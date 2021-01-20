In order to effectively test your IoT application, you should perform the following steps in sequence. To make the execution of the steps clearer to you, the creation and testing of an IoT application is shown using an example.

## 1. Consider and define a test case regarding your IoT application

<p align="center">
<img align="center" alt="Test case" src="https://user-images.githubusercontent.com/63781200/91657372-b5075b00-eac0-11ea-9363-f2b62c767578.png">
</p>

A **temperature decrease** in combination with an **outlier value** should be simulated by a **temperature sensor simulator**. With respect to the IoT application the following **rules** should be defined: 
* If the temperature is higher than 24°C &rarr; activate the air 
* If the temperature drops below 20°C &rarr; activate the heating

The test was **successful if only the heating is activated by the temperature drop**.


## 2. Register the extraction/control operators for the simulation of the Sensor and Actuator.

You can find the extraction/control operators for the [Sensor-](https://github.com/IPVS-AS/MBP/tree/master/resources/operators/extraction/simulators) and [Actuator](https://github.com/IPVS-AS/MBP/tree/master/resources/operators/control/simulators/actuator_adapter_testing)-Simulators in the linked links. 

Add them in `Main Navigation` &rarr; `Operators` &rarr; `Extraction/Control Operators` &rarr; press the `'+' button`.

<p align="center">
<img align="center" alt="Test case" src="https://user-images.githubusercontent.com/63781200/104938968-1b2d4580-59b0-11eb-83b9-79ccefd9d9db.PNG">
</p>
<p align="center">
<img align="center" alt="Test case" src="https://user-images.githubusercontent.com/63781200/104938977-1e283600-59b0-11eb-9541-63fe6cb5f3f8.PNG">
</p>

## 3. Register the Testing Device, Actuator-Simulator and the necessary Sensor-Simulators 
Register the Testing Device, Actuator-Simulator and the necessary Sensor-Simulators you need for the test of your IoT-Application within the settings of the Testing-Tool (`Main Navigation` &rarr; `Rules` &rarr; `Testing-Tool` &rarr; `Screwdriver` ).

For the example  the Testing-Device, Testing-Actuator and the Temperature Sensor simulator are required.

If the operators for the the specific component is registered, you just have to click on `Register Simulator` for an automatically registration.

<p align="center">
<img align="center" alt="Test case" src="https://user-images.githubusercontent.com/63781200/104939207-68111c00-59b0-11eb-9a50-076b934b2e4c.gif">
</p>


## 4. Define the rules that are necessary for the your IoT-Application

**Rule 1:**
- `event`:  One value of the temperature sensor simulator
- `condition`:  1 event > 23°C
- `action`:   activate the aircondition (actuator simulator)


**Rule 2:**
- `event`:  One value of the temperature sensor simulator
- `condition`:  1 event < 20°C
- `action`:   activate the heater (actuator simulator)

How exactly to create a rule can be found in the linked [How to](https://github.com/IPVS-AS/MBP/wiki/Rules).


## 5. Register the new test

`Main Navigation` &rarr; `Rules` &rarr; `Testing-Tool` &rarr; press the `'+' button` at the table.


<p align="center">
<img align="center" alt="Test case" src="https://user-images.githubusercontent.com/63781200/104939536-d3f38480-59b0-11eb-9e8d-8bd2fa333749.gif">
</p>

For the Test registration you have to give a unique name, choose the type of simulator of your IoT-Application to be tested and adjust the configurations for the simulation that should be generated. 
To define if the test is successful or not  in the end, you have to choose whether all the rules that should or should not be triggered through the test.

## 6. Start the Test and wait until the simulation is finished.
Once the test has been created, it can be started either in the table or on the details page, which can be accessed by clicking on the name of the test, by clicking the `start`-Button.

<p align="center">
<img align="center" alt="Test case" src="https://user-images.githubusercontent.com/63781200/104941646-9e03cf80-59b3-11eb-800f-206aa5d628ab.gif">
</p>

## 7. Download the test report to find out the result of the test.

After completion or stopping the test, the user has the possibility to view the test report created in the background. This report provides information on whether the created IoT application reacts as expected in the selected use case. To evaluate the success of a test, the comparison of expected and actual results is used. If these match, the test is considered successful. In the course of testing IoT applications, target results are defined by rules that are to be violated or not violated by the sensor simulation. The actual results to be compared refer to the actual violation of the rules of the IoT application by the sensor simulation. Additional detailed information is provided to help you understand the result of the test.

In the following you can see the test report for the example test case after running the test / simulation of the temperature sensor in combination with an outlier value. 
In this case the IoT application does not work as expected. Only the rule Temp<20°C should be violated, because a simulation of a temperature drop has taken place. However, the rule Temp>24°C was also violated, which means that the application does not work correctly and without errors in such a case. To prevent such a behavior, the rules can be adjusted to minimize the sensitivity for such outlier values.

<img align="center" alt="Test case" src="https://user-images.githubusercontent.com/63781200/105153016-37dc9100-5b08-11eb-8aec-bb1b44d49def.png">
<img align="center" alt="Test case" src="https://user-images.githubusercontent.com/63781200/105153019-390dbe00-5b08-11eb-80b8-a8f2c2defe51.png">
<img align="center" alt="Test case" src="https://user-images.githubusercontent.com/63781200/105153023-39a65480-5b08-11eb-93e5-6c6d2ef6c693.png">



