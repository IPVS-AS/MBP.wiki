To manage devices in MBP, you will need to register them in MBP and then you will be able to access data of your sensors and actuators in your network.

<img src="https://github.com/IPVS-AS/MBP/wiki/images/add-new-device-form.PNG" width="600">

The following properties are required for a device registration:

* **Device Name**: Choose a name so that you can easily know which device it is being resgistered and where it is. If you have more of the same type of device in your home, it is important to know what exact equipment it has, for example, `Camera_Bosch_Kitchen`. A proper name will help you to bind the equipment in MBP easily.

* **Device Type**: Choose the device type from the provided options, for example `Raspberry Pi`, `Computer`, etc.  

* **IP Address**: An Internet Protocol address is a numerical label assigned to each device connected to a computer network. An IP address is basically a name and an address where your device is located. When you send a letter you need a name and a address, right? It is the same here, to MBP communicate with your device, it needs to have these data to “send letters” to the device and then receive information. As of now, only Ipv4 addresses are supported. Click [here](https://github.com/IPVS-AS/MBP/wiki/How-to-find-out-an-Device-IP-Address) to how to find out an Device IP Address.

* **User Name and Password**: This data you can find in your device manually or on a tag of your device.

* **SSH Key Pair**: As an alternative you can also select a SSH Key Pair. You need to define the SSH Key Pair in `Main Navigation > Devices > Kwy Pairs`. For details of how to configure your device to enable passwordless SSH access, take a look in the [raspberrypi.org tutorial](https://www.raspberrypi.org/documentation/remote-access/ssh/passwordless.md).


For a tutorial of how to register a Raspberry Pi in the MBP as an example, click [here](https://github.com/IPVS-AS/MBP/wiki/Quick-Start).