
    rm haas.db
    python haas_init.py #add users
    python haas_test.py #add nodes, switch, nic,etc
    python haas_shell.py #user is alice

    haas>group create alice_group
    haas>vlan create 400
    haas>vlan connect 400 alice_group pxe
    haas>node add 1 alice_group
    haas>node add 2 alice_group
    haas>node add 3 alice_group
    haas>headnode create
    haas>show vm
    haas>headnode attach <headnode_name> alice_group
    haas>group deploy alice_group

