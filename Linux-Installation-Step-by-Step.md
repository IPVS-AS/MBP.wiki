Please checkout the MBP GitHub repository and run the [installation script](https://github.com/IPVS-AS/MBP/blob/master/install.sh), which automatically installs the necessary software components. Once the installation is completed, the MBP UI will be accessible through your browser on the URL `http://[MBP-Host]:8080/MBP`.  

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