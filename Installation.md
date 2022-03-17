The MBP can either be installed manually on the desired target platform (Windows, Linux, MacOS) or deployed with [docker compose](https://docs.docker.com/compose). This page describes the manual installation process. For the docker setup, please refer to the [Docker guide](https://github.com/IPVS-AS/MBP/wiki/Docker-Installation-Step-by-Step).

## Manual installation

### Prerequisites
In order to be able to install and run the MBP, the following software components need to be available on the target platform:
* [Git](https://git-scm.com)
* [Java 8](https://openjdk.java.net) or higher
* [Apache Maven](https://maven.apache.org)
* Running instance of [MongoDB](https://www.mongodb.com/try/download/community)

### Installation
To install and run the MBP, please follow the subsequently described steps.
1. Clone the master branch of the MBP repository, e.g. by executing `git clone https://github.com/IPVS-AS/MBP` on the command line.
2. Build the project using maven, e.g. by executing 'mvn clean install' within the root directory of the project.
3. As a result of the previous step, a `target` directory was created, which contains a JAR file of the MBP. Switch into this directory, e.g. by executing `cd target'.
4. Finally, run the JAR file, e.g. by executing `java -jar MBP.war`.

### Accessing the frontend
If the installation was successful, the frontend of the MBP should now be accessible in your browser under the address [http://localhost:8080/mbp](http://localhost:8080/mbp).
As part of the installation process, a default administrator account was created. You can log in to it with the following credentials:
**User name**: `admin`
**Password**: `12345`

:warning: ​**Important:** Do not forget to change the password of the administator account in the [user management](http://localhost:8080/mbp/view/users) page.


### Tip: Improving startup time
After a reboot of the hosting system, in order to decrease the restart time that Tomcat takes to make the MBP application available again, it is helpful to adjust the `java.security` file of the JRE as suggested [in this post](https://stackoverflow.com/a/26432537). Otherwise it may take up to 30 minutes until the MBP can be accessed again. If you are using Linux, the provided [installation](https://github.com/IPVS-AS/MBP/wiki/Linux-Installation-Step-by-Step) takes care of this automatically.