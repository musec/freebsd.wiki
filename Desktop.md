## Installation

When running the standard FreeBSD installer from a USB stick,
choose the `ZFS (Auto)` partitioning scheme, and add the
entire disk as a single stripe.
Enable the `Encrypt disks` option (this will require a strong passphrase).
**This is a mandatory requirement for Memorial-purchased machines in case they hold personally-identifying information**.

When adding the local user to the machine, add her/him
to the `operator` group (or `wheel` to make a full admin).
We will use the `operator` group to provide limited
privileges, such as the ability to suspend or mount USB devices.


## Firewall

A very simple (but effective) firewall can be created with:

`/etc/rc.conf`:
```sh
pf_enable="YES"
```

`/etc/pf.conf`:
```pf
# Default rules: block incoming, allow outgoing
block in on em0
pass out all keep state

# Allow SSH
pass inet proto tcp from any to any port ssh
```


## Local package cache

Create `/usr/local/etc/pkg/repos/allendale.conf` to point at the pkg cache on [allendale](allendale#Software):

```yaml
allendale: {
    url: "https://allendale.engr.mun.ca/pkg/${ABI}/latest",
    signature_type: "fingerprints",
    fingerprints: "/usr/share/keys/pkg",
    enabled: yes
}
```

Disable the (less local) standard repository by creating `/usr/local/etc/pkg/repos/FreeBSD.conf`:

```yaml
FreeBSD: {
    enabled: no
}
```

Then bootstrap the `pkg` tool itself:

```sh
# pkg update
```


## Admin access

Add any desired admin accounts to the `wheel` (or similar) group,
then create `/usr/local/etc/sudoers.d/localadmin`:

```
root ALL=(ALL) NOPASSWD: ALL
%wheel ALL=(ALL) NOPASSWD: ALL
```

Install the `sudo` package and enable the SSH server in `/etc/rc.conf`:

```sh
sshd_enable="yes"
```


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

## UTF-8 Support

As of FreeBSD 10.2 UTF-8 is not enabled by default. To enable it on a system-wide basis you need to make the following changes.

`/etc/login.conf`

In the `default:` append the lines:

```sh
:charset=UTF_8:
:lang=en_US.UTF-8:
```

and edit the `setenv` line to include:

```sh
LC_COLLATE=C
```

Rebuild the login class capabilities database by running:

```sh
sudo cap_mkdb /etc/login.conf
```