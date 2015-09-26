A work in progress on how to set this up on windows (10).

USB access
==========

Follow these steps after putting the new firmware on the drone, and letting windows recognize it as a mass storage device.

Open device manager, and find a device called "RNDIS" in the unknown devices section.

* Right click on this, select "Update driver software"
* Then "Browse my computer"
* Then "Let me pick from a list"
* Then select "Microsoft" in the first column, and "Remote NDIS compatible device" in the right column

Using Putty, you should be able to telnet into the drone to get the same view you get from linux!