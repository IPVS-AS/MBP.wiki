To manage devices in the MBP, you will need to register them in the MBP and then you will be able to access values of your sensors and actuators in your network.

 :warning: ​**Important**: To enable the MBP to access your IoT devices, please configure them to be accessible by SSH through a private key or login. 

After logging in the MBP, press the `Devices`button in the dashboard to go to the devices view. Alternatively, you can reach the devices view through the navigation on the left: `Main Navigation > IoT Hardware > Devices`.  

<p align="center">
<img alt="press devices in the dashboard" src="https://github.com/IPVS-AS/MBP/wiki/images/quick-start/select-device.png" height="150">
</p>


In the devices view, press the :heavy_plus_sign: button to add a new device. Fill the properties of the IoT device and press `Register`. 

<p align="center">
<img src="https://github.com/IPVS-AS/MBP/wiki/images/devices/add-device.png" height="400">
<img src="https://github.com/IPVS-AS/MBP/wiki/images/devices/add-device-filled.png" height="400">
</p>

The following properties are required for a device registration:

* **Device name**: Choose a name so that you can easily know which device it is being registered and where it is. If you have more of the same type of device in your environment, it is important to know what exact sensor/actuator it has, for example, `raspberry-pi-camera-living-room`. A proper name will help you to bind the sensor/actuator in MBP easily.
* **Device type**: Choose the device type from the provided options, for example `Raspberry Pi`, `Computer`, etc.. If your device type is not yet provided in the options, you can add a new device type in `Main Navigation > Entity Types > Device types`.
* **IP address**: An Internet Protocol address is a numerical label assigned to each device connected to a computer network. An IP address is basically a name and an address where your device is located. When you send a letter, you need a name and a address, right? It is the same here, to connect the MBP to your IoT device, the MBP needs to have these data to “send letters” to the device and then receive information. As of now, only Ipv4 addresses are supported. Click [here](https://github.com/IPVS-AS/MBP/wiki/How-to-find-out-an-Device-IP-Address) for more information about how to find out an IP Address.
* **Credentials**: The credentials to remotely access the IoT device. They consist of (i) an user name and a password, or (ii) an user name and a private key.
  * **User name** and **password**: You can find this data in your device or in a tag on your device. The standard user name of a Raspberry Pi is for example "pi".
  * **User name** and **SSH key pair**: As an alternative to providing a password, you can select a SSH key pair instead. For this, you need to register a SSH key pair in `Main Navigation > IoT Hardware > Key Pairs`. Please see [How to register a SSH key pair](https://github.com/IPVS-AS/MBP/wiki/Register-SSH-Key-Pair) for a tutorial of how to register an existing key pair of your own or to generate it in the MBP . For details of how to configure your device to enable passwordless SSH access, take a look in the [raspberrypi.org tutorial](https://www.raspberrypi.org/documentation/remote-access/ssh/passwordless.md).

Optional properties:

* **Access control policies**: the access to IoT hardware can be controlled through policies. They are defined in the policies view `Main Navigation > Policies`. Please see [How to define policies]().

For a tutorial of how to register a Raspberry Pi in the MBP, see the [Quick start - registration of the raspberry pi](https://github.com/IPVS-AS/MBP/wiki/Quick-Start#1-registration-of-the-raspberry-pi).

After registering your devices, they should be visible as a list in the devices view, in which the state of devices are shown. If everything went fine, the devices should be in the state `Connected`.

 

<p align="center">
<img src="https://github.com/IPVS-AS/MBP/wiki/images/devices/devices-view.png" width="650">
</p>

## Device state

Registered devices can be in the following states:

- `Unavailable`: the device is offline, it might have been turned off or is not in the same network as the MBP.
- `Not connected`: the device is reachable, but no connection (e.g., via SSH) can be established.
- `Connected`: the device is reachable and a connection (e.g., via SSH) can be established successfully.
- `Unknown`: the state of the device is not known, an error might have occurred. Please click on `Unknown` to try to retrieve the state again, otherwise please check the properties values you have provided.

<p align="center">
    <img src="https://github.com/IPVS-AS/MBP/wiki/images/devices/device-states.png" width="400">
</p>

## Device detail view

To see more details about a device, click on the `name` of a registered device in the devices view. In the `device details view`, these aforementioned device states can be visualized as well. If any monitoring operators were registered for the device type, this will be shown on the right, in the card `Available monitoring operators`. To activate the monitoring operator for the device, which should be on the state `Ready`, click on the `Enable` switch.  See [How to register monitoring operators](https://github.com/IPVS-AS/MBP/wiki/How-to-register-operators#registering-monitoring-operators)  for more details about monitoring operators and [Monitoring IoT environments](https://github.com/IPVS-AS/MBP/wiki/Monitoring-IoT-environments) to see how to use them to monitor IoT environments.

Monitoring operators can be on the following states:

* `Not ready`: the monitoring operator is not ready, for example because the device is `Unavailable` or `Not connected`. 
* `Ready`: the monitoring operator is ready to be executed on the device, which has the state `Connected`.
* `Running`: the monitoring operator is currently running on the device.
* `Unknown`: the state of the monitoring operator is not known, an error might have occurred. Please click on `Unknown` to try again to retrieve the state, otherwise please check the properties values you have provided. 

<p align="center">
    <img src="https://github.com/IPVS-AS/MBP/wiki/images/devices/device-details-view.png" width="650">
</p>