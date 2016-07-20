## Installation

Start by following the steps on the [Common Setup](Common setup) page.
These are applicable to all FreeBSD machines that we set up here: servers,
desktops and laptops.


## User control of ACPI features

Create `/usr/local/etc/polkit-1/rules.d/60-power.rules` with the content:

```javascript
polkit.addRule(function (action, subject) {
  if (action.id == "org.freedesktop.consolekit.system.restart" ||
      action.id == "org.freedesktop.consolekit.system.stop"
      && subject.isInGroup("operator")) {
    return polkit.Result.YES;
  }
});

polkit.addRule(function (action, subject) {
  if (action.id == "org.freedesktop.consolekit.system.suspend"
      && subject.isInGroup("operator")) {
    return polkit.Result.YES;
  }
});
```


## User mounting of USB sticks, etc.

`/etc/devfs.rules`:
```
[localrules=5]
add path 'da*' mode 0660 group operator
```

`/etc/rc.conf`:
```sh
devfs_system_ruleset="localrules"
```

`/etc/sysctl.conf`:
```sh
# Allow removed SHM segments (required by Chromium):
kern.ipc.shm_allow_removed=1

# Use HDMI audio output by default:
hw.snd.default_unit=1

# Allow users to mount USB sticks, etc.:
vfs.usermount=1
```

Note: These changes will not take effect until your machine is rebooted. You can apply them immediately by running:

```sh
sudo sysctl vfs.usermount=1
sudo service devfs restart
```

## X support

Install `xorg` and some display environments (`gnome3`, `kde`, `xfce`, etc.). Then add the following lines to some config files:

`/etc/fstab`:
```sh
fdescfs        /dev/fd       fdescfs   rw,auto,late  0 0
proc           /proc         procfs    rw            0 0
```

`/etc/rc.conf`:
```sh
dbus_enable="YES"
gdm_enable="YES"       # or kdm, or whatever
linux_enable="YES"
```

If using an NVidia card, install the `nvidia-driver` package and add the following:

`/boot/loader.conf`:
```sh
nvidia_load="YES"
```

`/etc/rc.conf`:
```sh
linux_enable="YES"
```

If using a Dell U2715H monitor with `nvidia-driver`, add the following:

`/usr/local/etc/X11/xorg.conf.d/10-monitor.conf`:
```
Section "Monitor"                                                               
    Identifier     "Monitor0"                                                   
    VendorName     "Dell"                                                       
    ModelName      "U2715H"                                                     
    #HorizSync       28.0 - 33.0                                                
    #VertRefresh     43.0 - 72.0                                                
    HorizSync       28.0 - 50.0                                                 
    VertRefresh     29.0 - 72.0                                                 
    Option         "DPMS"                                                       
                                                                                
    Modeline "2560x1440_40"  201.00  2560 2720 2984 3408  1440 1443 1448 1476 +hsync +vsync
EndSection                                                                      
```

`/usr/local/etc/X11/xorg.conf.d/20-driver-nvidia.conf`:                                                
```sh                                
Section "Device"                                                                
    Identifier     "Device0"                                                    
    Driver         "nvidia"                                                     
    VendorName     "NVIDIA Corporation"                                         
                                                                                
    Option "ModeValidation" "AllowNonEdidModes, NoVertRefreshCheck"             
EndSection
```
