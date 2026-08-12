wifi-man is a tool with a lot of capability, and some important use notes. This help below is extra detailed and contains more content.

```
Usage: wifi-man <interface> <task>
Portal for managing wireless devices
Tasks:
--managed (-f) | Set card into managed mode, use -f to force mode change, bypassing auto-mode detection, useful for forcing mode change if you think that the first one "registered" but didn't actually take place.
--monitor (-f) | Set card into monitor mode, use -f to force mode change, bypassing auto-mode detection, useful for forcing mode change if you think that the first one "registered" but didn't actually take place.
--mac | Bring up MAC changing options - Provides 4 options, that vary in capability
--name | Change interface name - This resets after reboot
--tx | Change TX Power - Don't crank it up **too** much!
--ccsp | Change country code - This can change a lot of stuff!
--promisc-on | Set promiscuous mode: On - What it sounds like.
--promisc-off | Set promiscuous mode: Off - What it sounds like.
--makevif <managed/monitor> | Make an interface (Virtual Interface), specify a mode as the second argument. - Does not support other modes, yet.
--delvif (Not working, under development) | Delete an interface (Virtual Interface) - This is still under development because an auto-catch feature needs to be implemented but hasn't been.
--info | Print card specific information - Print basic stats about a Wi-Fi card (tx power, mode, phy num., MAC address, etc.)
Running only wifi-man <interface> will bring up a selective menu. This let's you choose what you want to do.
---------------------------------------
Options/Non-Interface requiring tasks (these go in the place of interface.):
--help - Print this help screen
--info - Print project-relevant information
--print | Show all interfaces - This uses iwconfig (i know it's deprecated, just for pretty print) and prints all interfaces, keep in mind that these are ALL interfaces, ethernet and whatever else included.
--host | Change hostname (temporary and permanent) - These just use hostname and /etc/hostname (for permanent changes)
--listcc | Print all country codes that can be used with --ccsp - Useful for choosing what your country code should be.
--phyinfo | Print PHY information - PHY is the layer before the interface, the physical piece, and depending on the driver (that's very important to note.), you can create mutiple interfaces (because they are virtual.). Printing the PHY information can be very helpful in telling you what the driver and card combined can actually do.
--nlmon | Make NETLINK monitor interface - This is useful for observing internal card traffic - just run tcpdump with an nlmon (Netlink Monitor) interface
--lookup (Not working, under development) | Lookup MAC address manufacturer - Currently doesn't work because grep doesn't like large data-sets (10000-15000 chars) 
-----------------------------------------
Run all Options/Non-Interface requiring tasks in place of a normal task, see usage below:
Option usage: wifi-man <option> <NO INTERFACE!>
-----------------------------------------
```

An onboard manual page is underway, but this requires extra packaging, so this is the only more detailed use page for now.

