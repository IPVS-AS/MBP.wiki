Devices, sensors, and actuators can be modeled and registered to the MBP either separately or as part of a specific IoT environment. The second option additionally enables the user to model the connections among devices, sensors, and actuators in the IoT environment.
For this, the MBP provides a graphical, drag-and-drop tool for the modeling of IoT environments. To use the `MBP environment modeling tool`, go to `Main Navigation > Environment Models > + button`.

<p align="center">
<img src="https://github.com/IPVS-AS/MBP/wiki/images/environment-modeling-tool/IoTEM-modeling-tool.png" width="400">
<img src="https://github.com/IPVS-AS/MBP/wiki/images/environment-modeling-tool/modeling-tool_toolbar.png" width="300">
</p>

In this tool, you can provide a name and a description for your IoT environment. Then you can drag elements from `Device types`, `Sensor types`, and `Actuator types` on the left and drop them onto the `modeling area` on the right. Press 💾 to save your current model.

## Connecting devices to sensors/actuators
A connection can be created by clicking on the green square 🟩 of a device and draging a line to another sensor, actuator or device.

## Editing properties of devices, sensors and actuators

In order to register your IoT environment, you need to provide the properties describing specific information of your IoT objects, such as `Name`, and `IP address`. For this, click on your device to select it (blue border shall appear), and click on ℹ️ to open the properties dialog. 

<p align="center">
<img src="https://github.com/IPVS-AS/MBP/wiki/images/environment-modeling-tool/device-properties.PNG" width="500">
</p>

Once an IoT environment is modeled and saved, it can automatically be registered with the MBP through the `upper toolbar`. 
To Register the whole environment, click the button for `Register` ☁️. After registration, basic monitoring information about IoT objects can be already visualized in dashboards, such as network accessibility, CPU usage, and CPU temperature of IoT devices.

# Devices
The following shows how to model a device.

[[gifs/device-registration.gif | Modeling and registering a device]] 

# Operators
The following shows how to register an extraction operator.
[[gifs/extraction-operator-registration.gif | Modeling and registering an extraction operator]] 

# Sensors
The following shows how to model and register a sensor.

[[gifs/sensor-registration-and-deployment.gif | Modeling and registering a sensor]] 

# Actuators
The modeling of actuators is similar to the modeling and registering a sensor.

