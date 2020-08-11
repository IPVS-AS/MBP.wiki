

To install the MBP in Windows, please Java is required. [How to install?](https://java.com/en/download/help/download_options.xml) 

* Install [Mosquitto MQTT Broker](https://mosquitto.org/download/)
  * Choose the Installer according to your computer
      ![Capture](https://user-images.githubusercontent.com/44437898/88513605-e2a44480-cfe8-11ea-88ce-ef355a98a82b.PNG)
  * Start Mosquito
    * Open the folder: `C:\Program Files\mosquitto`
    * Double click on `mosquitto.exe` to start it

* Install [mongoDB server](https://www.mongodb.com/download-center?jmp=nav#community)
  - It is not needed registration to download mongoDB
  * In [mongoDB server](https://www.mongodb.com/download-center?jmp=nav#community) click on 'On-Premisses'
  * Choose your Platform and Package as bellow

  ![MongoDB](https://user-images.githubusercontent.com/44437898/88514373-42e7b600-cfea-11ea-9e50-6076b5590ae7.PNG)

  * Click on `Download`
  * Double click on `mongodb.msi`to install it 

* Install [InfluxDB](https://portal.influxdata.com/downloads/)
  - It is not needed registration to download InfluxDB
  * Click on last InfluxDB version and download it. Do not choose any Beta version!

  ![Inluxdb](https://user-images.githubusercontent.com/44437898/88514737-dfaa5380-cfea-11ea-9ede-ee4fef16b5f5.PNG)

  * Unzip file and move it to `C:\Program Files\`
  * Open the folder:  `C:\Program Files\influxdb-version` 
  * Double click on `influxdb.exe` to start it
  * This software does not start by itself, every time your computer is turned off, it is necessary to start it again

* Install [Maven](https://maven.apache.org/download.cgi)
  * Download `Binary zip archive`
  * Unzip file and move it to `C:\Program Files\`
  * [Configure the Windows environment variables](https://mkyong.com/maven/how-to-install-maven-in-windows/)

* Install [Tomcat8](https://tomcat.apache.org/download-80.cgi)
  * In Binary Distributions -Core, download file '32-bit/64-bit Windows Service Installer'
  * Double click on `apache-tomcat-version.exe` to install it
  * Use a browser to check whether Tomcat is running on URL `http://localhost:8080`. If Tomcat is running properly, the browser displays the Tomcat homepage.

* Download [MBP](https://github.com/IPVS-AS/MBP)
  * Click on `Code` and `Download Zip`
  * Unzip MBP and save it in `C:`
  * Open a [Command Prompt](https://www.howtogeek.com/235101/10-ways-to-open-the-command-prompt-in-windows-10/)
  * Type `cd c:\` and click `ENTER`
  * Type `$ mvn clean install` and click `ENTER` (This step creates for you a MBP.war)
  * Open `C:\MBP\target' and move the 'MBP.war` to the Tomcat `webapps` folder (`C:\Program Files\Apache Software Foundation\Tomcat 8.5\webapps`)
  * Once the installation is completed, the MBP will be available on the URL `http://[MBP-Host]:8080/MBP-0.1`.

