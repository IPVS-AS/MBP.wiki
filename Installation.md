The MBP can be installed on the following operating systems (OS) or it can be used within a Docker container. Please click on the links for detailed information about the corresponding installation.

  - [Windows](https://github.com/IPVS-AS/MBP/wiki/Windows-Installation-Step-by-Step)
  - [Linux](https://github.com/IPVS-AS/MBP/wiki/Linux-Installation-Step-by-Step)
  - [Mac OS](https://github.com/IPVS-AS/MBP/wiki/Mac-OS-Installation-Step-by-Step)
  - [Docker](https://github.com/IPVS-AS/MBP/wiki/Docker-Installation-Step-by-Step)

After installation, the MBP User Interface (UI) will be accessible through an internet browser on the URL `http://[MBP-Host]:8080/MBP`. These are the supported browsers: Chrome, Firefox, Opera, Vivaldi, and Safari.

## After-installation Tips
Please take a look on the following tips for running the MBP.

### Tip: Change default passwords
:warning: The MBP creates automatically an `admin` user with a default password. Please change the password before registering your devices. See [Create users](https://github.com/IPVS-AS/MBP/wiki/How-to-create-users).

### Tip: Cross-Origin Resource Sharing (CORS)

Make sure that [Cross-Origin Resource Sharing (CORS)](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS) is allowed for all origins. To do that, add the following filter to Tomcat's 'web.xml':

```xml
<filter>
  <filter-name>CorsFilter</filter-name>
  <filter-class>org.apache.catalina.filters.CorsFilter</filter-class>
  <async-supported>true</async-supported>
</filter>
<filter-mapping>
  <filter-name>CorsFilter</filter-name>
  <url-pattern>/*</url-pattern>
</filter-mapping>
```

### Tip: Improving startup time
After a reboot of the hosting system, in order to decrease the restart time that Tomcat takes to make the MBP application available again, it is helpful to adjust the `java.security` file of the JRE as suggested [in this post](https://stackoverflow.com/a/26432537). Otherwise it may take up to 30 minutes until the MBP can be accessed again. If you are using Linux, the provided [installation](https://github.com/IPVS-AS/MBP/wiki/Linux-Installation-Step-by-Step) takes care of this automatically.