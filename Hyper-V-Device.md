This page shows how to set up a Hyper-V VM to simulated an IoT device that can be connected to the MBP installed in the host computer.

Requirements:
 - MBP installed and running on Windows 10 (Host OS)
 - Hyper-V installed and enabled in the Host OS
 - Guest image OS: Ubuntu 20.04 ([download ISO file](https://ubuntu.com/download/desktop))

# Steps
1. Activate Hyper-V `Windows feature` and restart your PC
> Go to "Systemsteuerung\Programme\Programme und Features"

<img src="https://github.com/IPVS-AS/MBP/wiki/images/vm-as-device/hyper-v-activate.png" width="600">

2. Start `Hyper-V-Manager` as administrator

3. Create a [Hyper-V virtual switch](https://docs.microsoft.com/en-us/windows-server/virtualization/hyper-v-virtual-switch/hyper-v-virtual-switch)
> Go to "Virtual Switch Manager..."

<img src="https://github.com/IPVS-AS/MBP/wiki/images/vm-as-device/hyper-v-create-virtual-switch.png" width="600">

> Set properties as above

<img src="https://github.com/IPVS-AS/MBP/wiki/images/vm-as-device/hyper-v-create-virtual-switch-properties.png" width="600">

4. Set static IP address of newly created switch
> Go to "Systemsteuerung\Netzwerk und Internet\Netzwerkverbindungen"

<img src="https://github.com/IPVS-AS/MBP/wiki/images/vm-as-device/hyper-v-net-adapter-ip.png" width="600">

5. In `Hyper-V-Manager`, create a VM and indicate the created switch and downloaded .iso image

<img src="https://github.com/IPVS-AS/MBP/wiki/images/vm-as-device/hyper-v-create-vm.png" width="600">

<img src="https://github.com/IPVS-AS/MBP/wiki/images/vm-as-device/hyper-v-create-vm-properties.png" width="600">

6. Start up the VM and install the OS

7. Configure VM static IP address and restart the VM

<img src="https://github.com/IPVS-AS/MBP/wiki/images/vm-as-device/hyper-v-configure-vm-IP.png" width="600">

8. Test if connection works by pinging the VM from the host machine
> `ping 192.168.10.60 -n 3`

9. Install `openssh-server` in the VM
```
sudo apt-get update
sudo apt install openssh-server
```
10. Enable `key login` in the VM

* Edit file `/etc/ssh/sshd_config`

* Add `public key` to `/.ssh/authorized_keys`

* Make sure the VM normal user is the owner of this file
> `ls -la`

* Change owner if necessary
> `sudo chown mbp authorized_keys`

11. Test ssh connection from host machine
> `ssh -i .\hyperv-vm mbp@192.168.10.60 -v`

12. If the connection don't work and the guest machine log in `/var/log/auth.log` shows the message `no matching key exchange method found`:

* Add at the end of file `/etc/ssh/sshd_config`:
```
#Legacy changes  
KexAlgorithms +diffie-hellman-group1-sha1
```

13. In the MBP, configure remote broker with IP address configured in step 4.



<img width="669" alt="Screenshot 2020-11-09 at 17 55 05" src="https://github.com/IPVS-AS/MBP/wiki/images/vm-as-device/brokerIP.png">



<img width="669" alt="Screenshot 2020-11-09 at 17 55 05" src="https://user-images.githubusercontent.com/44437898/98571349-c042e800-22b4-11eb-9f2f-d80240be2312.png">


14. In the MBP, add device using the hyper-v VM IP address

<img src="https://github.com/IPVS-AS/MBP/wiki/images/vm-as-device/mbp-add-hyper-v-device.png" width="600">

15. Create a sensor and connect it to this device. If installation of the operator is successful but starting is not, probably the windows firewall is blocking the port 1883. You can desactive the windows firewall or add to the windows firewall the mosquitto.exe as allowed application.

# Helpful Links
- [legacy key exchange algorithms](https://unix.stackexchange.com/questions/340844/how-to-enable-diffie-hellman-group1-sha1-key-exchange-on-debian-8-0)
- [getting host PC and guest Hyper-V VM connected](https://www.brentozar.com/archive/2017/06/hyper-v-getting-host-guest-connected/)
