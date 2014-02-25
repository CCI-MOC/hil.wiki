The haas cluster currently conists of two machines, one which runs the haas, the other which runs several vms, each hooked hooked up to one of its nics. The vms are used as nodes for testing.

The haas master has four nics, three of which are in use:

* The onboard nic is hooked up directly to BU's public network
* The topmost pci card is hooked up to port 1 on the dell switch
* The next topmost card is hooked up to port 2

The other machine has four nics as well. One of these is hooked up to the outide world. The other three are attached to ports 21-23 on the dell switch. Each of those three nics is attached to a virtual machine running on the host. There is also a management nic, which is on port 7.