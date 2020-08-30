In order to effectively test your IoT application, you should perform the following steps in sequence. To make the execution of the steps clearer to you, the creation and testing of an IoT application is shown using an example.

## 1. Consider and define a test case regarding your IoT application

<p align="center">
<img align="center" alt="Test case" src="https://user-images.githubusercontent.com/63781200/91657372-b5075b00-eac0-11ea-9363-f2b62c767578.png">
</p>

A **temperature decrease** in combination with an **outlier value** should be simulated by a **temperature sensor simulator**. With respect to the IoT application the following **rules **should be defined: 
* If the temperature is higher than 24°C &rarr; activate the air 
* If the temperature drops below 20°C &rarr; activate the heating

The test was **successful if only the heating is activated by the temperature drop**.


