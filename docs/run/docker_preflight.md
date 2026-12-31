# Docker network issue found

The docker VM is deployed with the Trixie iso.
Docker is installed via apt install.

The default network configuration found in /etc/network/interfaces 
includes the following definition
```
# The primary network interface
allow-hotplug ens18
iface ens18 inet dhcp
```
This configuration presents a boot-ordering race. allow-hotplug brings the guest’s virtual NIC up in response to device detection; an NFS mount from /etc/fstab is attempted before the guest has a usable network connection or can reach the NFS server.

The result is that nfs mounts specified in .etc.fstab always fail causing a failure of immich data base access and a web server hangup.

Changing allow-hotplug to 'auto', the interface is brought up during boot, which changes the timing enough for the mount to succeed. The key issue is when the mount is attempted—not a special incompatibility between Proxmox and NFS

This recomendation from chat GPT has not been followed yet;
```
For a NIC that is always present in the VM, keeping auto is a reasonable fix. To make the NFS mount more resilient to boot timing, check the mount’s systemd unit and logs (systemctl status <mountpoint>.mount and journalctl -b), and consider adding x-systemd.automount to the NFS entry in /etc/fstab. That makes the share mount when something first accesses its mount point, rather than requiring the server to be reachable at the exact moment of boot. nofail can prevent an unavailable share from disrupting boot, but it does not by itself solve the timing issue.
```
Reference given: [linuxize.com](https://linuxize.com/post/how-to-mount-an-nfs-share-in-linux/)

A little diagnostic from logs:
The output points to a specific startup race.
- ens18 is configured with allow-hotplug, not auto.
- networking.service runs ifup -a and reports completion at 21:53:26.
- The NFS mount also starts at 21:53:26 and fails because there is no route to 10.0.0.110.
- The generated NFS mount unit already has Wants=network-online.target and After=network-online.target.
So the NFS unit is waiting for network-online.target, but that target is being reached before the DHCP interface has a usable route.

allow-hotplug explains the behavior. On boot, ifup -a does not bring up interfaces marked only allow-hotplug. Those interfaces are brought up separately in response to a device event. That can happen after systemd has already considered networking ready.

```bash
systemctl cat networking.service
sudo journalctl -b 0 -u networking.service
journalctl -b -u mnt-nfs-images.mount
```
At this time I've manually edited the /etc/network/interfaces file in the docler vm. Changing "auto-hotplug' to 'auto'.

This change resolves the boot problem with the docker vm, now the nfs mounts succeed.

Future plans include bette automation for creating the docker VM.

