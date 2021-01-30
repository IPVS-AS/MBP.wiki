You have 3 ways to install the MBP on your Windows PC :sunglasses::

> 1. Install the MBP using an installer

> 2. Install the MBP using a silent installer

> 3. Install the MBP manually :metal:



`Java 8` is required to be already installed before starting the MBP installation. If you do not have Java 8 installed, its installer can be found [here](https://java.com/en/download/help/download_options.xml). 

In all of the 3 ways, the following software components will be installed, in order to set up the MBP: [Mosquitto MQTT Broker](https://mosquitto.org/download/), [mongoDB server](https://www.mongodb.com/download-center?jmp=nav#community), and [Tomcat8](https://tomcat.apache.org/download-80.cgi). 

Once the installation is completed, the MBP will be available on the URL `http://[MBP-Host]:8080/MBP`. To start using the `MBP`, please click [here](https://github.com/IPVS-AS/MBP/wiki/Quick-Start) to see our Quick start.

***

### 1. Install the MBP using an installer
You can install MBP on your PC or Laptop just by running the installer provided in the [GitHub project](https://github.com/IPVS-AS/MBP/releases). 

Once you downloaded the installer, run the installation script  `MBPInstaller.bat`, which automatically installs the external software components of the MBP.  

### 2. Install the MBP using a silent installer

A silent install is the installation of a software program that requires no user interaction.

You can install MBP environment on your PC or Laptop just by running the silent installer. Download Installer [here](https://github.com/IPVS-AS/MBP/releases/tag/25.09.2020).

:point_right: When you run the silent installer, you automatically **accept all terms and conditions** of the End User License Agreement (EULA) for all software components required by MBP.  

Run the installation script `MBPInstallerSilent.bat`, which automatically installs the external software components of the MBP.

### 3. Install the MBP manually :metal:

In this case you will need to download an install the external software components manually.

Execute the following steps:

* Install [Mosquitto MQTT Broker](https://mosquitto.org/download/)

* Install [MongoDB server](https://www.mongodb.com/download-center?jmp=nav#community)

* Install [Maven](https://mkyong.com/maven/how-to-install-maven-in-windows/)

* Install [Tomcat8](https://tomcat.apache.org/download-80.cgi)

* Download the `MBP` as a `.zip` file or check out the MBP GitHub repository
```bash
$ git checkout https://github.com/IPVS-AS/MBP.git
```

*  `Unzip` the MBP archive if applied and save it for example in the `C:`directory

* Build the `MBP` binaries and start the MBP

  * Open a Command Prompt

  * Type `cd C:\MBP-master` and click ENTER

  * Type `mvn clean install` and click ENTER. This step creates for you a `MBP.war`file (binaries).

  * Open folder `C:\MBP\target` and move the `MBP.war` to the Tomcat `webapps` folder located in`C:\Program Files\Apache Software Foundation\Tomcat 8.5\webapps`

  * After a couple of seconds/minutes, the `MBP `will be available on the URL `http://[MBP-Host]:8080/MBP`