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


## Local DNS resolver

FreeBSD ships with the `unbound` caching resolver, but Memorial doesn't participate in DNSSEC as `unbound` would expect. To disable DNSSEC (I know, terrible!), comment out the `auto-trust-anchor-file` entry in `/etc/unbound/unbound.conf`.  You may then need to restart the name server:

```sh
# service local_unbound restart
```


## Local package cache

We have a local Varnish cache of the FreeBSD packages to speed up downloads.
This does not allow anyone at Memorial to serruptitiously add or replace
packages on your computer: the verification of the repository's contents is
still done end-to-end using fingerprints shipped with FreeBSD itself.

This cache requires HTTPS, which uses a TLS certificate that the base system doesn't know anything about.
Before using our cache, therefore, first install the CA certs (which will bootstrap the `pkg` tool itself):

```sh
# pkg install ca_root_nss
```

Then, you can create `/usr/local/etc/pkg/repos/allendale.conf` to point at our local
pkg cache:

```yaml
allendale: {
    url: "https://allendale.engr.mun.ca/pkg/${ABI}/latest",
    signature_type: "fingerprints",
    fingerprints: "/usr/share/keys/pkg",
    enabled: yes
}
```

Finally, disable the (now-slower) standard repository by creating `/usr/local/etc/pkg/repos/FreeBSD.conf`:

```yaml
FreeBSD: {
    enabled: no
}
```


## LDAP integration

Install the `pam_ldap` and `nss_ldap` packages. Edit `/usr/local/etc/openldap/ldap.conf` to read:

```
BASE	dc=wds,dc=mun,dc=ca
URI	ldap://memadc01.wds.mun.ca
```

Edit `/usr/local/etc/ldap.conf` (used by PAM-LDAP) to read:

```
host memadc01.wds.mun.ca
base dc=wds,dc=mun,dc=ca

#binddn cn=proxyuser,dc=padl,dc=com
#bindpw secret

# RFC 2307 (AD) mappings
#nss_map_objectclass posixAccount user
#nss_map_objectclass shadowAccount user
nss_map_attribute uid sAMAccountName
#nss_map_attribute homeDirectory unixHomeDirectory
#nss_map_attribute shadowLastChange pwdLastSet
#nss_map_objectclass posixGroup group
nss_map_attribute uniqueMember member
pam_login_attribute sAMAccountName
pam_filter objectclass=user
pam_password ad
```

Test with a simple query such as:

```sh
$ ldapsearch -D "your_username@mun.ca" -W -x "(sAMAccountName=your_username)"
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
