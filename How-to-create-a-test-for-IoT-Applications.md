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

Add them in `Main Navigation` &rarr; `Extraction/Control Operators` &rarr; press the `'+' button`.

<table><tr>
<td> <img src="https://user-images.githubusercontent.com/63781200/91712282-b94a7b80-eb87-11ea-969c-f36c2a803f09.png" alt="Drawing" style="width: 250px;"/> </td>
<td> <img src="https://user-images.githubusercontent.com/63781200/91712286-bc456c00-eb87-11ea-8f6e-c3cf92aecf22.png" alt="Drawing" style="width: 250px;"/> </td>
</tr></table>

Operators: 

![Screenshot 2020-11-09 at 17 23 47](https://user-images.githubusercontent.com/44437898/98567740-94bdfe80-22b0-11eb-8b65-54a7be2fee49.png)

## 3. Register the Testing Device, Actuator-Simulator and the necessary Sensor-Simulators 
Register the Testing Device, Actuator-Simulator and the necessary Sensor-Simulators you need for the test of your IoT-Application within the settings of the Testing-Tool (`Main Navigation` &rarr; `Testing-Tool` &rarr; `Screwdriver` ).

For the example  the Testing-Device, Testing-Actuator and the Temperature Sensor simulator are required.

If the operators for the the specific component is registered, you just have to click on `Register Simulator` for an automatically registration.

<table><tr>
<td> <img src="https://user-images.githubusercontent.com/63781200/91657928-6f995c80-eac5-11ea-8701-f8b8de0cc9c9.png" alt="Drawing" style="width: 250px;"/> </td>
<td> <img src="https://user-images.githubusercontent.com/63781200/91657929-71fbb680-eac5-11ea-8af4-d02fc676927f.png" alt="Drawing" style="width: 250px;"/> </td>
</tr></table>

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

![Screenshot 2020-11-09 at 17 23 54](https://user-images.githubusercontent.com/44437898/98568108-04cc8480-22b1-11eb-84df-89ecde6553ab.png)


## 5. Register the new test

`Main Navigation` &rarr; `Testing-Tool` &rarr; press the `'+' button` at the table.

<p align="center">
<img align="center" alt="Register Test" src="https://user-images.githubusercontent.com/63781200/91658128-ca7f8380-eac6-11ea-8899-8ff4bf6f73c2.png" height="450">
</p>

For the Test registration you have to give a unique name, choose the type of simulator of your IoT-Application to be tested and adjust the configurations for the simulation that should be generated. 
To define if the test is successful or not  in the end, you have to choose whether all the rules that should or should not be triggered through the test.

## 6. Start the Test and wait until the simulation is finished.
Once the test has been created, it can be started either in the table or on the details page, which can be accessed by clicking on the name of the test, by clicking the `start`-Button.
<p align="center">
<img src="
https://user-images.githubusercontent.com/63781200/91710890-45a76f00-eb85-11ea-9eac-f2dfc4ecc630.png" alt="StartTest" style="width: 250px; height: 400px"/>
</p>
<img src="https://user-images.githubusercontent.com/63781200/91710892-46d89c00-eb85-11ea-9633-29857113087d.png" alt="Start Test" style="width: 250px; height: 400px"/>


<img width="1024" alt="Screenshot 2020-11-09 at 17 31 45" src="https://user-images.githubusercontent.com/44437898/98568538-7d334580-22b1-11eb-9b5a-f768f91286dc.png">

![Screenshot 2020-11-09 at 17 24 40](https://user-images.githubusercontent.com/44437898/98568533-7ad0eb80-22b1-11eb-8a37-46e989ca6ae9.png)


## 7. Download the test report to find out the result of the test.

After completion or stopping the test, the user has the possibility to view the test report created in the background. This report provides information on whether the created IoT application reacts as expected in the selected use case. To evaluate the success of a test, the comparison of expected and actual results is used. If these match, the test is considered successful. In the course of testing IoT applications, target results are defined by rules that are to be violated or not violated by the sensor simulation. The actual results to be compared refer to the actual violation of the rules of the IoT application by the sensor simulation. Additional detailed information is provided to help you understand the result of the test.

In the following you can see the test report for the example test case after running the test / simulation of the temperature sensor in combination with an outlier value. 
In this case the IoT application does not work as expected. Only the rule Temp<20°C should be violated, because a simulation of a temperature drop has taken place. However, the rule Temp>24°C was also violated, which means that the application does not work correctly and without errors in such a case. To prevent such a behavior, the rules can be adjusted to minimize the sensitivity for such outlier values.

<img align="center" alt="Test case" src="https://user-images.githubusercontent.com/63781200/91710026-e72dc100-eb83-11ea-8451-c5cfeeb02e7a.png">
<img align="center" alt="Test case" src="https://user-images.githubusercontent.com/63781200/91710030-e85eee00-eb83-11ea-8e3c-6d1555db9fd5.png">
<img align="center" alt="Test case" src="https://user-images.githubusercontent.com/63781200/91710032-e85eee00-eb83-11ea-809c-af1b9887833d.png">



