The MBP can either be installed manually on the desired target platform (Windows, Linux, MacOS) or deployed with [docker compose](https://docs.docker.com/compose). This page describes the manual installation process. For the docker setup, please refer to the [Docker guide](https://github.com/IPVS-AS/MBP/wiki/Docker-Installation-Step-by-Step).

## Manual installation
TODO



### Tip: Improving startup time
After a reboot of the hosting system, in order to decrease the restart time that Tomcat takes to make the MBP application available again, it is helpful to adjust the `java.security` file of the JRE as suggested [in this post](https://stackoverflow.com/a/26432537). Otherwise it may take up to 30 minutes until the MBP can be accessed again. If you are using Linux, the provided [installation](https://github.com/IPVS-AS/MBP/wiki/Linux-Installation-Step-by-Step) takes care of this automatically.