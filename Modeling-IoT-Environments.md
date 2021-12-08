Devices, sensors, and actuators can be modeled and registered to the MBP either separately or as part of a specific IoT environment. The second option additionally enables the user to model the connections among devices, sensors, and actuators in the IoT environment. For this, the MBP provides a graphical, drag-and-drop tool for the modeling of IoT environments. 

:warning: Important: operators are required to be already created, see [how to register operators.](https://github.com/IPVS-AS/MBP/wiki/How-to-register-operators)

---

To use the `MBP environment modeling tool`, press the `Environment Models`button in the dashboard and then the  :heavy_plus_sign: `button`. Alternative: `Main Navigation > Environment Models >` :heavy_plus_sign: `button`.

<p align="center">
<img alt="press environment models in the dashboard" src="https://github.com/IPVS-AS/MBP/wiki/images/environment-modeling-tool/select-environment-models.png" height="150">
</p>



<p align="center">
<img src="https://github.com/IPVS-AS/MBP/wiki/images/environment-modeling-tool/IoTEM-modeling-tool.png" width="650">
</p>


In the `MBP environment modeling tool`, you can provide a name and a description for your IoT environment. Then you can drag elements from `Device types`, `Sensor types`, and `Actuator types` on the left and drop them onto the `modeling area` on the right. Press 💾 to save your current model.

<p align="center">
<img src="https://github.com/IPVS-AS/MBP/wiki/images/environment-modeling-tool/modeling-tool_toolbar.png" width="500">
</p>

* **Connecting devices to sensors/actuators in the environment model**: a connection can be created by clicking on the green square 🟩 of a device and dragging a line to another sensor, actuator or device.

  <p align="center">
  <img width="250" src="https://github.com/IPVS-AS/MBP/wiki/images/environment-modeling-tool/connecting-components.png">
  </p>

* **Editing properties of devices, sensors and actuators**: before registering your IoT environment, you need to provide property values, such as `Name` and `IP address` of your device. For this, click on your device to select it (blue border shall appear), and click on :information_source: (Open properties) to show the `Device settings` dialog. Do the same to edit the property values of your sensors and actuators (:warning: operators are required to be already created, see [how to register operators](https://github.com/IPVS-AS/MBP/wiki/How-to-register-operators)). 

<p align="center">
<img src="https://github.com/IPVS-AS/MBP/wiki/images/environment-modeling-tool/device-properties.PNG" width="500">
</p>



* **Registering devices, sensors and actuators of your IoT environment model**: once your IoT environment is modeled and saved, it can automatically be registered with the MBP through the button `Register` ☁️ in the upper toolbar. Successfully  registered components are marked with a yellow circle 🟡.
After registration, basic monitoring information about IoT objects can be already visualized in dashboards, such as network accessibility of IoT devices.

<p align="center">
<img width="250" src="https://github.com/IPVS-AS/MBP/wiki/images/environment-modeling-tool/registered-components.PNG">
</p>


* **Installing operators**: to install the operators for your sensors and actuators on the corresponding IoT devices, click the button for `Install` 🔽  on the upper toolbar. Upon successful installation, sensors and actuators are marked with a blue circle 🔵. 
<p align="center">
<img width="250" src="https://github.com/IPVS-AS/MBP/wiki/images/environment-modeling-tool/installed-components.PNG">
</p>


* **Starting operators**: installed operators can be started by clicking the button ▶️. Successfully started sensors and actuators are marked with a green circle 🟢. 
<p align="center">
<img width="280" src="https://raw.githubusercontent.com/wiki/IPVS-AS/MBP/images/environment-modeling-tool/started-components.PNG">
</p>

* **Visualizing sensor values**: the most recent received value of a sensor (for example 20.5 °C in the above figure) can be visualized in the MBP environment modeling tool, which is updated from time to time to show newer sensor values.

  


***

For registering devices, sensors, and actuators individually, see: 

* [How to register devices](https://github.com/IPVS-AS/MBP/wiki/How-to-register-devices)
* [How to register sensors](https://github.com/IPVS-AS/MBP/wiki/How-to-register-sensors)
* [How to register actuators](https://github.com/IPVS-AS/MBP/wiki/How-to-register-actuators)