# Group
* is the entity that holds each configuration
* **Foreign key User**: owner

# User
* A user

# Node
* A physical machine, or in the case of a management VM, a Virtual Machine
* Belongs to category _Physical_ or _Virtual_

# NIC
* A network interface.
* **Foreign key Node**: the node on which this machine exists
* Has a MAC address; maybe other stuff.

# Port
* Abstract idea of something that NICs connect to
* Can either be a physical port on a switch or an openflow construct
* **Foreign key Switch**: The Switch from which this port emanates

# Network
* A network to which Nodes are connected.