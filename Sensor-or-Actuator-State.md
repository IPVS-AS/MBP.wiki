<img src="https://github.com/IPVS-AS/MBP/wiki/images/sensor-states.PNG" width="600">

For better understanding, take a look at the following states of Sensor/Actuator and what they mean:

* **Unavailable**: the Sensor/Actuator cannot be installed (device unavailable, wrong configuration, ...).
* **Ready**: The Sensor/Actuator is ready for installation, device is available and correctly configured.
* **Installed**: Sensor/Actuator is already installed, but not running (e.g., stopped).
* **Running**: Sensor/Actuator is installed and running.
* **Unknown**: state of the Sensor/Actuator is not known, it was not recognize. Check all data you have inserted. 

You can click [here](https://github.com/IPVS-AS/MBP/blob/master/src/main/java/org/citopt/connde/service/deploy/ComponentState.java) to see the definitions in the source code.


