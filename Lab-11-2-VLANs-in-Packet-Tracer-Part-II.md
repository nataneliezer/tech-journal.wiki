# Summary
In this lab we built off of the previous lab. We expanded on the separate vlans by allowing them to ping each individual pc. We did this by adding a separate router and using the following commands.
## What is required for devices on different VLANs to ping each other?
One switch must be connected to a separate router and you must input the following commands
Interface "port"
switchport trunk native vlan 10
switchport nonegotiate
exit
