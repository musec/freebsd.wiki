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

Create `/usr/local/etc/pkg/repos/allendale.conf` to point at our local
pkg cache:

```yaml
allendale: {
    url: "https://allendale.engr.mun.ca/pkg/${ABI}/latest",
    signature_type: "fingerprints",
    fingerprints: "/usr/share/keys/pkg",
    enabled: yes
}
```

This does not allow anyone at Memorial to serruptitiously add or replace
packages on your computer: the verification of the repository's contents is
still done end-to-end using fingerprints shipped with FreeBSD itself.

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
root ALL=(ALL) ALL
%wheel ALL=(ALL) ALL
```

Install the `sudo` package and enable the SSH server in `/etc/rc.conf`:

```sh
sshd_enable="yes"
```


## UTF-8 Support

As of FreeBSD 10.2 UTF-8 is not enabled by default. To enable it on a system-wide basis (**not recommended**) you need to make the following changes.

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
