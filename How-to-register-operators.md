An extraction/control operator is the required software (e.g., python script) that is executed on a device in order to connect their sensors/actuators to the MBP.
Examples of ready-to-use extraction and control operators in the form of scripts can be found in the [MBP Operators Repository](https://github.com/IPVS-AS/MBP/tree/master/resources/operators). 

## Registering ready-to-use MBP operators

Go to `Main Navigation > Extraction/Control Operators` and press the `+ button` to add the new operator. Fill the properties inclusive operator scripts. If the operator takes input parameters, such as in [this example](https://github.com/IPVS-AS/MBP/tree/master/resources/operators/extraction/temperature_stub_param), press the `+ button` in the `Parameters area`, and fill out the name, type, unit and if it is a mandatory parameter. Finally, press `Register`. 
After registration, the new operator should be visible in the list of registered operators.

<p align="center">
<img src="https://github.com/IPVS-AS/MBP/wiki/images/add-new-operator-form.PNG" height="550">
<img src="https://github.com/IPVS-AS/MBP/wiki/images/add-new-operator-form-filled.PNG" height="550">
</p>

***
## Registering your OWN operators

How should I proceed if I do not have yet an operator for my sensor/actuator included in the `MBP Operators Repository`?
* You can embrace a new challenge and learn how to do it.
* You can write in our `discussions/issues` about your sensor/actuator, see if someone already created the operator and can share it with you.

If you choose the first answer, let's start then! 💪

The operator basically is a piece of software/code to extract data from a sensor and to handle the communication between the device connected to sensor and the MBP. In order to facilitate the development of such operators, we provide the [mbp_client](https://github.com/IPVS-AS/MBP/tree/master/resources/operators/mbp_client), a python-based library, which provide functions to connect and communicate to the MBP in a simple manner. 

<p align="center">
<img src="https://github.com/IPVS-AS/MBP/wiki/images/operators/mbp_client-folder-structure.png" width="400">
</p>

To start creating your own operator, we recommend to first learn the basics of Python. Click [here](https://www.python.org/about/gettingstarted/) for a getting started manual. 

The MBP enables users to provide their own operators, which can be implemented in any programming language.
The MBP requires, however, to be provided with specific lifecycle management scripts for the operator (i.e., `install.sh`, `start.sh`, `running.sh`, and `stop.sh`), in order to be able to automate the deployment of the user-defined operators.
The application logic of these management scripts can, however, still be defined by the user, e.g., by specifying necessary software that needs to be installed. 


Within the MBP, an operator is a set of Python and Shell scripts code in the following structure:

 - `mbp_client.py`: This python script contains the logic to connect and to communicate with the MBP. It abstracts a MQTT client and further configuration steps.  
 - `entry-file-name`: This file contains solely the name of your **main python script** including its extension.  
 - `<sensor-type>_<IoT_device-type>.py`: This is your **main python script**, which contains the logic for your own sensor/actuator and uses the `mbp_client` to send these data to the MBP.  
 - `install.sh`: This file installs the necessary libraries to run the `mbp_client` and the main python script.  
 - `start.sh`: This file starts the execution of the main python script, the one indicated in the `entry-file-name`.  
 - `running.sh`: This file checks if the main python script is running.  
 - `stop.sh`: This file stops the execution of the main python script.  

You can find some code examples in the [MBP Operators Repository](https://github.com/IPVS-AS/MBP/tree/master/resources/operators/extraction).
Note that operators using the `mbp_client` contain symbolic links in their folders to the files in the `mbp_client folder` as shown in the figure below.
<p align="center">
<img src="https://github.com/IPVS-AS/MBP/wiki/images/operators/operator-folder-structure.png" width="400">
</p>

On `Windows OS`, if you cannot access the linked files by clicling on the symbolic links, you can still access the files directly in the `mbp_client folder`. Otherwise, you can also create symbolic links on Windows by executing the following command in the operator folder:
> mklink install.sh ..\..\mbp_client\install.sh

Basically you can copy [an operator](https://github.com/IPVS-AS/MBP/tree/master/resources/operators/extraction/temperature_stub) from the MBP Operator Repository and change the following files:
* `<sensor-type>_<IoT_device-type>.py`: update name, **main** code to your requirements.
* `entry-file-name`: update with above name.
* `install.sh`: check if you have used any extra library and include in here.
