**in progress...**

How should I proceed if I do not have an operator to my sensor/actuator included in MBP?
* You can give you a new challenge and try to learn how to do it.
* You can write in our Discussions about your sensor/actuator and let see if someone already created the operator and share it with you.

If you choose the first answer, let's start then!💪

The operator basically is a piece of software/code to extract data from a Sensor and handles the communication between the Device and MBP.

To start you need first learn a programming language: Python. Click [here](https://www.python.org/about/gettingstarted/) to learn it. 

The operator is a Python code following the below structure:
* ‘<sensor-type>_<IoT_device-type>.py`: This python script contains a MQTT client, which publishes sensor data to a configured topic on the MBP.  
* `install.sh`: This file installs the necessary libraries to run the python script. 
* `start.sh`: This file starts the execution of the python script. 
* `running.sh`: This file checks if the python script is running.  
* `stop.sh`: This file stops the execution of the python script.

You can find some code examples [here](https://github.com/IPVS-AS/MBP/tree/master/resources/operators/extraction).

Basically you will need to change the following files:
* ‘<sensor-type>_<IoT_device-type>.py`: update the MAIN code to your requirements and logical.
* `install.sh`: check if you have used any extra library and include in here.
* `start.sh`: update the .py file name.
* `running.sh`: update the .py file name.
* `stop.sh`: update the .py file name.

