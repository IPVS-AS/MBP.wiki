Please checkout the MBP GitHub repository and run the [installation script](install.sh), which automatically installs the necessary software components. Once the installation is completed, the MBP UI will be accessible through your browser on the URL `http://[MBP-Host]:8080/MBP`.  

```
$ git checkout https://github.com/IPVS-AS/MBP.git
$ cd MBP/
$ sh install.sh
```

To update the version of your alredy installed MBP, fetch changes from the MBP GitHub repository and run the [update script](update.sh).
Once this is completed, the MBP UI will be accessible as before on the URL `http://[MBP-Host]:8080/MBP`.

```
$ cd MBP/
$ git pull
$ sh update.sh
```