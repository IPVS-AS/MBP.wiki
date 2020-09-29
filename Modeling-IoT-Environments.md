Devices, sensors, and actuators can be modeled and registered to the MBP either separately or as part of a specific IoT environment. The second option additionally enables the user to model the connections among devices, sensors, and actuators in the IoT environment.
For this, the MBP provides a graphical, drag-and-drop tool for the modeling of IoT environments. To use the `MBP environment modeling tool`, go to `Main Navigation > Environment Models > + button`.

<p align="center">
<img src="https://github.com/IPVS-AS/MBP/wiki/images/environment-modeling-tool/IoTEM-modeling-tool.png" width="600">
</p>

In the `MBP environment modeling tool`, you can provide a name and a description for your IoT environment. Then you can drag elements from `Device types`, `Sensor types`, and `Actuator types` on the left and drop them onto the `modeling area` on the right. Press 💾 to save your current model.

<p align="center">
<img src="https://github.com/IPVS-AS/MBP/wiki/images/environment-modeling-tool/modeling-tool_toolbar.png" width="500">
</p>

* **Connecting devices to sensors/actuators in the environment model**: a connection can be created by clicking on the green square 🟩 of a device and draging a line to another sensor, actuator or device.

* **Editing properties of devices, sensors and actuators**: before you are enable to register your IoT environment, you need to provide property values describing your IoT objects, such as `Name`, and `IP address` of your device. For this, click on your device to select it (blue border shall appear), and click on ℹ️ (Open properties) to show the `Device settings` dialog. Do the same to edit the property values of your sensors and actuators. 

<p align="center">
<img src="https://github.com/IPVS-AS/MBP/wiki/images/environment-modeling-tool/device-properties.PNG" width="400">
</p>


* **Registering devices, sensors and actuators of your IoT environment model**: once your IoT environment is modeled and saved, it can automatically be registered with the MBP through the button `Register` ☁️ in the upper toolbar. Successfully registered components are marked with a yellow circle 🟡.
After registration, basic monitoring information about IoT objects can be already visualized in dashboards, such as network accessibility of IoT devices.

<p align="center">
<img width="200" src="https://github.com/IPVS-AS/MBP/wiki/images/environment-modeling-tool/registered-components.PNG">
</p>

* **Installing operators**: to install the operators for your sensors and actuators on the corresponding IoT devices, click the button for `Install` 🔽  on the upper toolbar. Upon successfull installation, sensors and actuators are marked with a blue circle 🔵. 
<p align="center">
<img width="200" src="https://github.com/IPVS-AS/MBP/wiki/images/environment-modeling-tool/installed-components.PNG">
</p>

* **Starting operators**: Finally, installed operators can be started by clicking the button ▶️. Successfully started sensors and actuators are marked with a green circle 🟢 and received sensor values are shown near the sensor from time to time.
<p align="center">
<img width="200" src="https://github.com/IPVS-AS/MBP/wiki/images/environment-modeling-tool/started-components.PNG">
</p>

***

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

