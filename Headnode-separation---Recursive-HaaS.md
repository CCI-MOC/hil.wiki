We had a meeting, and came up with this method for separating out the Headnode service, and in general allowing people to set up complex services underneath HaaS. 


# Separating the headnode service

There are three services: Keystone, HaaS, and Headnode.
Both HaaS and Headnode are using Keystone for auth.

There are two projects: George and Orran.

Orran allocates a node from HaaS, and sets up the Headnode
service on it.

George creates a network in the HaaS, called ``george_provisioning``,
and puts his nodes on that network.  He then modifies the ACLs
for that network, to give the project Orran access to it.  Now
Orran can connect nodes in his project to the network
george_provisioning.

George talks to Orran's headnode service and says: Please create
a headnode for me, connected to george_provisioning.  Orran's
headnode service checks that George really has has access to
george_provisioning, then connects its machine to
george_provisioning, with packets tagged.  Finally, it makes a
bridge and routes those packets to the VM.

# A HaaS service underneath

One of the ports of the HaaS switch goes to another switch, that Orran owns.  Orran sets up HaaS on this switch.

When creating a network on Orran's HaaS, Orran's HaaS must create a network in the upper HaaS, to make sure the VLAN number doesn't clash.

When creating a network with a specific VLAN in Orran's HaaS, Orran's HaaS must check that the network exists in the upper HaaS, and check that the user has rights to that network.

Note that this is a special case of recursive HaaS.  I'll expand this comment later.
