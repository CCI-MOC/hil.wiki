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

# Other interesting cases of Federated HaaS

Suppose you have two HaaS setups:  Dell and Lenovo.  You want to be able to span a network across them, somehow.  Here are three ways they might be connected, and solutions for each one.

Case 1: You might use VPN termination.  Suppose Orran has allocated one machine on each HaaS, and is running some new VPN service there.  Then, on each HaaS, you would grant Orran access to your network, and tell Orran to create a new VPN to span them together.

Case 2: They both might be connected to an MOC switch, controlled by the MOC HaaS.  Then, you have the recusive HaaS case just above here, twice.  If you want a network to span, create the network in the MOC HaaS, grant both Dell and Lenovo access to it, and then import the network into both Dell and Lenovo.

Case 3: Maybe someone has strung an ethernet cable for the express purpose of connecting Dell and Lenovo's clusters.  Suppose we extend HaaS so that it has a kind of obkect where you can allocate to yourself individual VLANs on that object: on each end of the ethernet cable, represent the port as this kind of object.  Then, if you want your network to span, pick a VLAN, and allocate that VLAN of that link, on both sides of it.  Once you've done that, add it to your network.  Alternatively, you could do this case in the same way as Case 2, but with a dummy HaaS that doesn't control any networking.

Note that the three cases are less describing the hardware involved in the solution, and more involving the way that various services are connected.  In case 1, there's a meet-me service that has a project in each HaaS.  In case 2, there's a meet-me service, and each HaaS has a project in it.  In case 3, there's nothing in the middle, and there's a slightly awkward coordination problem.

I haven't thought too hard about how this would work for various drivers.  Having a Juniper-style driver, where you can connect any network to any port on any VLAN, makes them all nicer, because then VLANs don't have to be globally alocated.