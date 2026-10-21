# Switch Ports and MAC Finder

Open a switch under *Network devices* and click **Ports** to see interfaces (status, VLAN, speed, duplex), VLANs and the MAC address table. Data is collected with each backup and can be refreshed with **Refresh now**.

**Find a MAC address** (*Network devices → Find a MAC*): enter a MAC address or a host name and Opsmith shows which switch and port it was last seen on. Host names are matched through the MAC stored on the host or collected in its facts.

Port collection needs the account to run the vendor's "show interfaces status / vlan / mac address-table" commands. Turn collection off in *Network devices* settings if you don't want it.
