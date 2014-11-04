**Dependencies**
================

HaaS has several Python dependencies, listed in ``requirements.txt``.  These
can be installed with ``pip``.

Note particularly that HaaS depends on a helper library that we wrote, which
can be found at https://github.com/CCI-MOC/moc-rest .  ``moc-rest`` has
additional Python dependencies as well.

In addition, HaaS requires:

- ``libvirt``, for running "headnode" VMs
- ``bridge-utils``, for networking to VMs
- ``ipmitool``, for power cycling and monitoring physical nodes
- ``telnet``, for communicating with some switches
- ``sqlite``.  In future releases, other SQL databases will be supported, but
  right now this is your only option.
- ``apache``, and ``mod_wsgi``.  This is currently the only tested webserver
  setup.


**Installation**
================

First install the applications and Python packages, as well as the HaaS
package.  This can be done system-wide or in a Python virtual
environment---for details see the **Getting Started** section of
``README.rst``


**Configuration**
=================

HaaS is configured with the file ``haas.cfg``.  This file contains
configuration for both the CLI client and the server.  The provided file
``haas.cfg.example`` describes the relevant options in detail.


**Setup**
=========

All network traffic to headnodes in HaaS is routed through the ``trunk_port``
NIC chosen in ``haas.cfg``, on a tagged VLAN.  So, the port on the switch that
this NIC connects to must have all of HaaS's VLANS trunked to it.  This
configuration must currently be done manually.

HaaS uses ``bridge-utils`` to route the traffic from the trunk port to the
headnode.  Currently the bridges and taps for this must be created ahead of
time.  The provided script ``create_bridges`` will create bridges for all
VLANS in the allocation pool.  This pre-allocation is easier to reason about
than on-demand creation, but also causes some limitations.  For instance,
headnodes can only be connected to networks with allocated VLANs.  Note also
that this script must be re-run on reboot.

TODO: Putting in the headnode image?

Finally, initialize an empty database with::

  haas init_db


**Running**
===========

HaaS consists of two services: an API server, and a networking server.  The
former is a WSGI application, which we recommend running with Apache's
``mod_wsgi``.  Start the latter with::

  haas serve_networks

The API WSGI application currently requires root privileges, for VM
operations.  The networking server does not.  Both require read **and** write
access to the SQL database.

HaaS is configured with the file ``haas.cfg`` .  When running the ``haas``
executable, ``haas.cfg`` must be in your working directory.  (Note that ``haas
serve_networks`` runs the ``haas`` executable.)  When running the API server
as a WSGI application, ``haas.cfg`` must be at ``/etc/haas.cfg``.  (This is an
inconsistency that will be fixed in later versions of HaaS.  For now, we
recommend using symlinks to ensure consistency.)


**Further setup**
=================

For HaaS to do anything useful, you must now use the HaaS API to add nodes to
be allocated.  This is done with the following API calls:

- ``node_register``
- ``node_delete``
- ``node_register_nic``
- ``node_delete_nic``
- ``port_register``
- ``port_delete``
- ``port_connect_nic``
- ``port_detach_nic``
