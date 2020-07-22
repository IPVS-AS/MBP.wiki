For better understanding, look the following states of Sensor/Actuator and what they mean:

* **Unknown**: State of the Sensor/Actuator is not known, it was not recognize. Check all data you have inserted. 
* **Not Ready**: The Sensor/Actuator cannot be installed (device unavailable, wrong configuration, ...).
* **Ready**: The Sensor/Actuator is ready for installation, device is available and correctly configured.
* **Deployed**: Sensor/Actuator is already installed, but not running (e.g. paused).
* **Running**: Sensor/Actuator is installed and running.

You can check [here](https://github.com/IPVS-AS/MBP/blob/master/src/main/java/org/citopt/connde/service/deploy/ComponentState.java) the code.


