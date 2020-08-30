IoT applications usually consist of a large number of different IoT-Devices, which can violate the requirements of a stable and secure application by their respective misbehavior. Sensors are the main cause of incorrect behavior of an IoT application. Their data extracted from the external environment are analyzed and actuators are used to react to them. As a consequence of such a misbehavior, due to an anomaly within the sensor values, communication problems between the IoT devices can occur - in the worst case, the analysis triggers an action by actuators that does not fit the context. This can have fatal consequences, especially in safety critical applications (e.g. autonomous vehicles).

For this reason, the test platform was developed with different sensor simulators to effectively test the behavior of IoT applications for sensor anomalies and to provide a basis for taking action by means of a detailed test report.

# Testing-Tool
<img  alt="Testing-Tool" src="https://user-images.githubusercontent.com/63781200/91656509-820d9900-eab9-11ea-9726-89d39c800430.png">

The test platform can be found within the MBP under the menu item "Testing-Tool" **(1)**. Here you will find a short introduction to the correct handling of the testing tool **(2)**.

Below this you will find a table in which the tests are managed. You can find out if and which sensor and actuator simulators and the test device have already been registered by clicking on the tool icon in the upper right corner of the table **(3)**. Once the respective operators have been created, one click is enough to automatically register the desired components. 

With the plus sign **(4)** you can create a new test. Besides the name of the test you have to enter the type of sensor and other settings specific to the type of sensors. You can also select the rules you want to observe within the test and if they should or should not be violated.  

Once the test has been created, it can be managed either in the table or on the details page which can be accessed by clicking on the name of the test **(5)**. 

The management within the table includes starting and stopping the test, the setting for reusing already generated data, downloading the last generated test report (if available) and deleting the test.

# Test-Details Page
<img  alt="Testing-Tool" src="https://user-images.githubusercontent.com/63781200/91656878-9ef79b80-eabc-11ea-97c8-5e68b17440a9.png">

