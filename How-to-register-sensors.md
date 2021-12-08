To register a new sensor in MBP, you will need to create before an extraction operator suitable for the sensor, and a device to which the sensor is plugged to and where the operator will be executed to connect to the MBP.

In the MBP, press the `Sensors` button in the dashboard to reach the sensors view, then press the :heavy_plus_sign: `button`.

<p align="center">
<img alt="press sensors in the dashboard" src="https://github.com/IPVS-AS/MBP/wiki/images/quick-start/select-sensor2.png" height="150">
</p>
Fill the properties in the shown dialog, choose the previously created `Operator` and `Device`, and press `Register`.


<p align="center">
<img alt="register new sensor dialog" src="https://github.com/IPVS-AS/MBP/wiki/images/sensors/add-new-sensor.png" width="400">
</p>

The following properties are required for a sensor registration:

* **Name**: Choose a name so that you can easily know which sensor it is and where it is. If you have more of the same type of sensor in your home, it is important to know what exact it measures, for example, `temperature-living-room`.
* **Sensor type**: Choose the sensor type from the provided options: Temperature, Motion, Camera, Location, Gas, Sound, Touch, Humidity, Vibration, Gyroscope, Pressure, Proximity, Light. If your sensor type is not yet provided in the options, you can add a new type in `Main Navigation > Entity Types > Sensor types`.
* **Extraction operator**: Choose the corresponding operator for your sensor. See already provided [extraction operators](https://github.com/IPVS-AS/MBP/tree/master/resources/operators/extractionl).
* **Device**: Choose the device the sensor is plugged to.

Optional properties:

* **Access control policies**: the access to IoT hardware can be controlled through policies. They are defined in the policies view `Main Navigation > Policies`. Please see [How to define policies]().

For a tutorial of how to register a temperature sensor in the MBP, see the [Quick start - registration of the temperature sensor](https://github.com/IPVS-AS/MBP/wiki/Quick-Start#3-registration-of-the-temperature-sensor).

After registering your sensors, they should be visible as a list in the sensors view, in which their states are shown. If everything went fine, the sensors should be in the state `Ready`.

## Sensor state

Sensors can be in the following states:

* **Unavailable**: the sensor operator cannot be installed (device unavailable, wrong configuration, ...).
* **Ready**: the sensor is ready for installation, device is available and correctly configured.
* **Installed**: the sensor operator is already installed, but not running (that is, stopped).
* **Running**: the sensor operator is installed and running.
* **Unknown**: the state of the sensor is not known, it was not recognize. First, click in refresh in the sensor, if it does not change the state, then check all data you have inserted.

<p align="center">
	<img alt="sensor states" src="https://github.com/IPVS-AS/MBP/wiki/images/sensors/sensor-states.png" width="400">
</p>


## Sensor detail view

To see more details about a sensor, click on the `name` of a registered sensor in the sensors view. In the `sensor detail view`, these aforementioned states can be visualized as well.

To receive sensor values, we first need to install the corresponding operator in the connected device and start it.

Press the `Install operator` button. After this, the sensor should have the state `Installed`. Then, press `Start Operator`. If everything went fine, the sensor will be in the `Running` state and sensor values can be visualized using the chart options. Some statistics will be also shown, for example the last and first received sensor value.

<p align="center">
<img alt="press sensors in the dashboard" src="https://github.com/IPVS-AS/MBP/wiki/images/quick-start/result1.png" width="570">
</p>

Depending on the sensor data model various charts are available for visualizing the sensor data. Currently a line chart and a world map 
(for geographical data) are available. To configure which sensor data
should be visualized in the chart press the settings button in the right top
corner of one visualization module and specify the data fields.

<p align="center">
	<img alt="live chart" src="https://github.com/IPVS-AS/MBP/wiki/images/sensors/add_chart.png" width="500">
</p>


Example of a line chart displaying temperature data: 

<p align="center">
	<img alt="live chart" src="https://github.com/IPVS-AS/MBP/wiki/images/quick-start/result2.png" width="500">
</p>

Historical data can be also seen in the `historical chart` tab:

<p align="center">
	<img alt="historical chart" src="https://github.com/IPVS-AS/MBP/wiki/images/quick-start/result3.png" width="500">
</p>

Example of a map chart:

<p align="center">
	<img alt="live chart" src="https://github.com/IPVS-AS/MBP/wiki/images/sensors/map_result.png" width="500">
</p>

In the settings of the map chart different sensor value fields can be selected to decide which data should be how visualized:
<p align="center">
	<img alt="live chart" src="https://github.com/IPVS-AS/MBP/wiki/images/sensors/configure_map_chart.png" width="500">
</p>
