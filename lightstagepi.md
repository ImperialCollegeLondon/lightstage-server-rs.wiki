# Raspberry Pi - `lightstagepi`

The Raspberry Pi 3B is running [OpenSUSE Leap Micro][leapmicro], a stable-release, immutable distro which should be familiar enough to anyone used to SLE/OpenSUSE Leap. It uses transactional-update and should be binary compatible with Leap, so you can install packages from the Leap repos too (but don't go crazy).

It was provisioned using ignition / combustion scripts from a USB stick on first boot.

## (Re)installation

Should anything break or a reinstall is required:

1. Grab an ISO from [get.opensuse.org/][leapmicro].
2. Flash ISO to SD card.
3. Use the [fuel-ignition editor][fuel-ignition-editor] to create the initial provisioning configuration
    - Upload [lightstagepi-fuel-ignition.json][lightstagepi-fuel-ignition.json] from this repo
      - TODO erm this has plaintext passwords so maybe we shouldn't commit this just yet
    - Hit `Download generated Image`
    - Flash this to a USB drive
4. Boot the pi for the first time with the SD card and USB drive inserted.
5. Navigate to <https://172.30.40.238:9090/> and log in with user `lsserver`.

You may want to do some other things too (this isn't an exhaustive list):

```shell
# add the leap oss repo for more packages than leap micro provides
sudo zypper ar https://cdn.opensuse.org/distribution/leap/16.0/repo/oss/ leap-16-oss
# Install some packages
sudo transactional-update pkg install glibc-locale nano libgpiod
# disable cockpit TOTP
mv ~/.pam_oath_usersfile{,.old}
# add your own ssh key(s)
echo "ssh-ed25519 AAAAxxxx me@mypc" >> ~/.ssh/authorized_keys
# install lsserver
mkdir /opt/lsserver
# scp the binary to /opt/lsserver/lsserver
sudo chown -R lsserver:lsserver /opt/lsserver
```

## Maintenance

[Cockpit][cockpit] is a web interface for doing basic sysadmin tasks, and even has a terminal. It is enabled and can be accessed at `https://IP:9090`.

Otherwise, SSH and SFTP work too. You may wish to add your own keys to `~/.ssh/authorized_keys`. The new (as of summer 2026) machine `LIGHTSTAGEPC` has WSL and has its keys added already.

## Networking

- 10.37.211.100 - static IP on usbc NIC (`enx...`) connected to PDSs.
- 172.30.40.238 - current DHCP lease on college LAN (onboard NIC `eno1`). May change I guess, although lease time seems to be **very** long.

### Predictable NIC naming

Predictable naming is enabled. The device `eno1` should be the onboard NIC, and all other devices should be named `enxabcdef123456`, as in their mac address.

The name `eno1` is not special and is also based off the mac address, as set by a custom rule `/etc/systemd/network/10-eno1.link`.
I couldn't think of a better way to do this, because the pi is stupid and onboard/slot/path naming doesn't work.
Yes, this will break if you replace the pi, however...

### DoC internet access

Internet access via the DoC network / college wide LAN is also based on mac address so you'd have to go through the prereg flow again anyway.
The easiest way to do that is to spoof your laptop's MAC to that of the new pi, plug in ethernet and follow the prereg prompt.

Alternatively, change the mac of the new pi to that of the old one (that being `b8:27:eb:a0:eb:5e`).
This should keep working as it's registered to my (Thomas Aldrian <thomas.aldrian24@imperial.ac.uk>) account.

## `lsserver`

There is a systemd service `lsserver.service` that runs the binary from `/opt/lsserver/lsserver`.

The service will restart the server if it quits. For example, if the PDSs aren't plugged in, `lsserver` will keep restarting until they are.

The binary will update itself in-place from GitHub releases every time it restarts. If it fails it's probably because GitHub has pretty low rate-limits on their API, or their API is just broken again. It should fix itself eventually.

## Permissions and groups and stuff

```
groupadd wheel
groupadd -r gpio
usermod -aG wheel,gpio lsserver
```

[lightstagepi-fuel-ignition.json]: https://github.com/lightstageurop/lightstage-server-rs/tree/master/dist/lightstagepi-fuel-ignition.json
[leapmicro]: https://get.opensuse.org/leapmicro/
[fuel-ignition-editor]: https://opensuse.github.io/fuel-ignition/edit
[cockpit]: https://cockpit-project.org/