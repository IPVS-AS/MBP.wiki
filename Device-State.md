<img src="https://github.com/IPVS-AS/MBP/wiki/images/device-states.PNG" width="600">

For a better overview of your registered devices, the MBP UI can show the following:

* **Unavailable**: the device is offline, it might be turned off or not connected to a network. 
* **Not connected**: the device is reachable, but no connection (e.g., via SSH) can be established.
* **Connected**: the device is reachable and a connection (e.g., via SSH) can be established successfully.
* **Unknown**: the state of the device is not known, an error might have occurred. Please click on `Unknown` to try again to retrieve the state, otherwise please check the properties values you have provided. 

To see the definitions in code, click [here](https://github.com/IPVS-AS/MBP/blob/master/src/main/java/org/citopt/connde/service/deploy/DeviceState.java).


In the detailed view of a device, these afomentioned states can be visualized as well.
'Available monitoring' operators for the device based on its type are also shown, which can be on the following states:

* **Not ready**: the monitoring operator is not ready, for example because the device is `Unavailable` or `Not connected`. 
* **Ready**: the monitoring operator is ready to be executed on the device, which has the state `Connected`.
* **Running**:the monitoring operator is running on the device.
* **Unknown**: the state of the monitoring operator is not known, an error might have occurred. Please click on `Unknown` to try again to retrieve the state, otherwise please check the properties values you have provided. 