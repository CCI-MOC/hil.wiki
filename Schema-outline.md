# Group
* is the entity that holds each configuration
* 1 **Group** to Many **User**
 * **Foreign key User**: owner
 * For v1, all users in a group are administrators.  More complete authorization to come later.

# User
* A user

# Node
* A physical machine, or in the case of a management VM, a Virtual Machine
* Belongs to category _Physical_ or _Virtual_

# NIC
* A network interface.
* 0-Many **NIC** to 1 **Node**
 * **Foreign key Node**: the node on which this machine exists
* Has a MAC address; maybe other stuff.

# Port
* Abstract idea of something that NICs connect to
* Can either be a physical port on a switch or an openflow construct
* Many **Port** to 1 **Switch**
 * **Foreign key Switch**: the switch from which this port emanates

# Network
* A network to which Nodes are connected. Represents something conceptually similar to a VLAN (though other transports, such as OpenFlow, can be used)
* Many **Network** - Many **Group**
* **Foreign key Group**: The group(s) to which a network belongs
