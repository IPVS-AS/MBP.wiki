# UNDER CONSTRUCTION

**You have 3 ways to install MBP on your Windows PC :sunglasses::**

> ### [1. Install the MBP environment using an Installer](###1.-Install-the-MBP-environment-using-an-Installer)

> ### [2. Install the MBP environment using a Silent installer (A silent install is the installation of a software program that requires no user interaction)](#xxx)

> ### [3. Install all environment by yourself (download and install all applicantions)](#xxx) :metal:

**Once the installation is completed, you will need to open the application, follow the steps in:**

> ### [**How to use the MBP is explained in the following.**](###How-to-use-the-MBP-is-explained-in-the-following.**)


***

### 1. Install the MBP environment using an Installer
You can install MBP environment on your PC or Laptop just by running the Installer. 

Following requirement to start the installation: `Java 8`. If you do not have Java 8 installed, the installer can be found [here](https://java.com/en/download/help/download_options.xml).

The following software components are used in order to set up the MBP: [Mosquitto MQTT Broker](https://mosquitto.org/download/), [mongoDB server](https://www.mongodb.com/download-center?jmp=nav#community), [Tomcat8](https://tomcat.apache.org/download-80.cgi) and MBP code.

Run the installation script (MBPInstaller.bat), which automatically installs the aforementioned software components (Mosquitto MQTT Broker, mongoDB server, Tomcat8 and MBP code).  Download Installer here.

### [**2. Install the MBP environment using a Silent installer (A silent install is the installation of a software program that requires no user interaction)**](#Header2)

You can install MBP environment on your PC or Laptop just by running the Silent Installer. :+1: 

:point_right: When you run the Silent Installer indicates that you accept all terms and conditions of the End User License Agreement (EULA) for all software components required by MBP.  

Following requirement to start the installation: `Java 8`. If you do not have Java 8 installed, the installer can be found [here](https://java.com/en/download/help/download_options.xml).

The following software components are used in order to set up the MBP: [Mosquitto MQTT Broker](https://mosquitto.org/download/), [mongoDB server](https://www.mongodb.com/download-center?jmp=nav#community), [Tomcat8](https://tomcat.apache.org/download-80.cgi) and MBP code.

Run the installation script (MBPInstallerSilent.bat), which automatically installs the aforementioned software components (Mosquitto MQTT Broker, mongoDB server, Tomcat8 and MBP code). Download Installer here.

### [**3. Install all environment by yourself (download and install all applicantions)**](#Header3) :metal:

Following requirement to start the installation: `Java 8`. If you do not have Java 8 installed, the installer can be found [here](https://java.com/en/download/help/download_options.xml).

* Install [Mosquitto MQTT Broker](https://mosquitto.org/download/)

* Install [MongoDB server](https://www.mongodb.com/download-center?jmp=nav#community)

* Install [Maven](https://mkyong.com/maven/how-to-install-maven-in-windows/)

* Install [Tomcat8](https://tomcat.apache.org/download-80.cgi)

* Download `MBP` - `Unzip` MBP and save it in `C`

* Open `MBP`

  * Open a Command Prompt

  * Type `cd c:\MBP-master` and click ENTER

  * Type `mvn clean install` and click ENTER (This step creates for you a MBP.war)

  * Open folder `C:\MBP\target` and move the `MBP.war` to the Tomcat webapps folder `C:\Program Files\Apache Software Foundation\Tomcat 8.5\webapps`

  * Once the installation is completed, the `MBP `will be available on the URL `http://[MBP-Host]:8080/MBP-0.1`

### How to use the MBP is explained in the following.

Once the installation is completed, the MBP will be available on the URL `http://[MBP-Host]:8080/MBP`

To start using the `MBP`, please click [here](https://github.com/IPVS-AS/MBP/wiki/Quick-Start) to see our Quick Start.