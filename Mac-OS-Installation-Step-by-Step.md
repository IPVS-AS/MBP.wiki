Please execute the following steps:
- Install [Homebrew](https://brew.sh/index_de),

- Install [Mosquitto MQTT Broker](https://mosquitto.org/download/), [mongoDB server](https://www.mongodb.com/download-center?jmp=nav#community), [InfluxDB](https://portal.influxdata.com/downloads/), [Tomcat8](https://tomcat.apache.org/download-80.cgi) and [Maven](https://maven.apache.org/).

    ```bash
    $ brew install mosquitto  
    $ brew install mongodb-community@4.2   
    $ brew install influxdb  
    $ brew install tomcat
    $ brew install maven3.6.3_1 #(verify Maven Version: $ mvn -version)
    ```
    
- Start Mosquitto, MongoDB, InfluxDB and Tomcat8.

    ```bash
    $ brew services start mosquitto
    $ brew services start mongodb-community
    $ brew services start influxdb
    $ brew services start tomcat
    ```
    You can check if all of them have started correctly with:
   ```bash
   $ brew services list 
   ```
   
- Create the `MBP.war` file by building the provided maven project
  ```bash
  $ mvn clean install
  ```
  
- Deploy the MBP application on Tomcat by moving the `MBP-0.1.war` from Target folder to the Tomcat `webapps` folder in the path:
  `usr/local/Cellar/tomcat/9.0.10/libexec/webapps`. Open the Finder and search for `/usr`.

- Restart Tomcat:
  ```bash
  $ brew services restart tomcat
  ```

Once the installation is completed, the MBP will be available on the URL `http://[MBP-Host]:8080/MBP-0.1`.