# Network Devices

Opsmith manages firewalls, switches and routers over SSH using [Netmiko](https://github.com/ktbyers/netmiko).

## Supported device types
FortiGate and FortiSwitch, Cisco IOS/IOS-XE, NX-OS and ASA, Arista EOS, Juniper Junos, Palo Alto PAN-OS, MikroTik RouterOS, HP ProCurve/Comware, Aruba OS, Huawei, Extreme EXOS, Dell OS10, Ubiquiti EdgeSwitch, Ruckus FastIron, Check Point Gaia, VyOS, pfSense/OPNsense, and **Other** (set any Netmiko `device_type` in the host variables).

## Add a device
1. Create a credential (SSH password or key). For Cisco/Arista/ASA put the enable password in *become password*.
2. *Hosts → Add host*, OS **Network device**, choose the device type, address and credential.
3. *Network devices → Back up now*. The first backup also fills in model and firmware.
4. Set the schedule on the Network devices page (default every 24 hours).

The account needs permission to run the backup command: `show running-config`, `show full-configuration` (FortiGate), `/export` (MikroTik), `cat /cf/conf/config.xml` (pfSense). For other devices set `backup_command` in the host variables.

## Backups and diff
Configs are stored encrypted, and only when something actually changed (volatile lines such as timestamps are ignored). Open a device to see versions, compare any two side by side and download them. Change notifications use the notification channels set in Settings.

## Run commands on many devices
*Network devices → Run commands*: choose devices (names, group or type), enter commands one per line. Results are shown per device. Configuration commands follow the approval rules, and an automatic backup follows a configuration change.

## Compliance
Add rules (must contain / must not contain a pattern) per device type. Each device gets a score, and a failing rule can open a ticket. A starter rule set is included.

## Notes
Network devices are not part of Ansible runs. Backups, diff and compliance work without Ansible.
