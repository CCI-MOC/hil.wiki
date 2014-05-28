# First Sprint (May 26-30, 2014)

In this HaaS sprint, our goal is to implement the basic functionality of the new API. We are not worrying about an external interface (like REST of even CLI) at this point -- we are just looking  for the core logic to be implemented.

When you code these functions up, ignore all user authentication/authorization. Assume that there is only one superuser that is making all of these calls.

Don't worry about the higher level interface; just focus on getting the core logic for the API commands. The architecture is:

`User interfaces (REST, CLI, ...)`
`-------`
`**Core logic <what we are working on for this spring>**`
`-------`
`Database (model)`

# Development Tips

* Much of this can be developed and tested without deploying anything, and so can be done on your own machine.
* You need a valid `haas.cfg`. Start by copying `haas.cfg.example`, and just modify what you need (quite possibly nothing).
* Before invoking anything else, you need to call `haas.config.load()`.
* Before touching the database, you need to call `haas.model.init_db()`. If you want to create a new database, as opposed to using an existing one, call `init_db(create=True)`.
* read `doc/testing.md`

# Functions
This is taken, almost verbatim, from https://github.com/CCI-MOC/haas/blob/devel/docs/apidesc.md

* Please place your name next to a component if you are working on it, so that others don't try to implement the same stuff.

    group_add_network           \<group_label\> \<network_label\> 
    
    **Logan** project_create              \<project_label\> \<group_label\>
    **Logan** project_destroy             \<project_label\>
    
    # create and destroy logical networks
    **Logan** network_create              \<network_label\> \<group_label\>
    **Logan** network_destroy             \<network_label\>
    
    **Jonathan** headnode_create             \<hn_label\> \<group_label\>
    **Jonathan** headnode_destroy            \<hn_label\>
    project_connect_headnode    \<hn_label\> \<project_label\>
    project_detach_headnode     \<hn_label\> \<project_label\>
    
    # allocate/deallocate node to a project
    **Logan** project_connect_node        \<project_label\> \<node_label\> 
    **Logan** project_detach_node         \<project_label\> \<node_label\> 
    
    # networking operations on a project
    **Logan** project_connect_network     \<project_label\> \<network_label\>
    **Logan** project_detach_network      \<project_label\> \<network_label\>
    project deploy              \<project_label\>
    
    # networking operations on a physical node
    **Jason** node_connect_network        \<node_label\> \<nic_label\> \<network_label\>
    **Jason** node_detach_network         \<node_label\> \<nic_label\> 
    headnode_create_hnic        \<hn_label\> \<hnic_label\> 
    headnode_destroy_hnic       \<hn_label\> \<hnic_label\>
    headnode_connect_network    \<hn_label\> \<hnic_label\> \<network\>
    headnode_detach_network     \<hn_label\> \<hnic_label\> 
    show [ group | project | vm | port | nic | hnic | vlan | switch | node | user ] \<obj\> 
    
    **Logan** node_create                 \<node_label\>
    **Logan** node_destroy                \<node_label\>
    node_create_nic             \<node_label\> \<nic_label\> \<mac_addr\>
    node_destroy_nic            \<node_label\> \<nic_label\> 
    switch_create               \<switch_label\> \<script\> \<number_ports\>
    switch_destroy              \<switch_label\> 
    nic_connect_switch          \<node_label\> \<nic_label\> \<switch_label\> \<port\>
    
    # dump all information about the system
    show all
    
    #import a vlan (e.g., public VLAN) into the system
    import_vlan \<network_label\> \<vlan_id\>

