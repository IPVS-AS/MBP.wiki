Please checkout the MBP GitHub repository and run the [installation script](https://github.com/IPVS-AS/MBP/blob/master/install.sh).
Alternatively, you can just download the installation script and run it.

The installation script provides a fully automated installation of the MBP. It requires `systemd` as the running init system. It installs `Java`, `Mosquitto`, `MongoDB` and `Tomcat8` to run the MBP. Moreover, it installs `git` and `maven` to build the necessary files.

Once the installation is completed, the MBP UI will be accessible through your browser on the URL `http://[MBP-Host]:8080/MBP`.  

```bash
$ git checkout https://github.com/IPVS-AS/MBP.git
$ cd MBP/
$ sh install.sh
```

To update the version of your already installed MBP, fetch changes from the MBP GitHub repository and run the [update script](https://github.com/IPVS-AS/MBP/blob/master/update.sh).
Once this is completed, the MBP UI will be accessible as before on the URL `http://[MBP-Host]:8080/MBP`.

```bash
$ cd MBP/
$ git pull
$ sh update.sh
```