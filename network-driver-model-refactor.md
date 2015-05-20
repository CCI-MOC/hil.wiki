This document describes a proposed change to the network driver model 
used by HaaS. The problems it is intended to address are:

* Right now, it is very difficult to get information from the database 
  within a driver. This is partially because `haas.model` imports the 
  drivers, and so importing `haas.model` from within a driver would 
  introduce a circular dependency.
* The current approach involves inserting structured data into an ini-like
  config file, which is unwieldy.
* The network driver model does not easily extend to non-network drivers
  (e.g. OBMs).

The first point has caused serious problems in the effort to get the cisco
nexus driver working. I have a functional implementation on a branch, but
George and myself are of the opinion that it isn't up to the standard we
need it to be to merge it into HaaS mainline. We may use it on the northeastern
gear as a stopgap, but want to avoid merging it into mainline until it can be
done cleanly.

# Summary of changes

The high level view of this change is as follows:

* Add an "extensions" section to the config file, which lists a set of python
  modules to import on startup. The extensions can initialize themselves as
  a side effect of being imported.
* Add a "Switch" database model, which will store the information about switches
  that is currently encoded in the config file, and a corresponding switch_regsiter
  API call (admin-only).
* Use SQLAlchemy's [joined table inheritance][jti] to make the Switch database
  model polymorphic. Extensions can define subclasses of Switch.
* Convert the `dell`, `nexus`, `simple_vlan`, and `complex_vlan` drivers 
  to subclasses of `Switch` (as needed, see below).

## Extension mechanism

A new, general purpose extension mechanism would be introduced, which 
works as follows:

There is a new section `extensions` in `haas.cfg`. The section would 
look like the following:

    [extensions]
    haas.ext.driver.switch.dell =
    haas.ext.driver.switch.complex_vlan =
    haas.ext.driver.obm.ipmi =
    some_3rd_party.haas.drivers.obm.robotic_power_button_pusher =

Admittedly, using the keys as a list like this is a bit awkward, but 
it's precedented; [mercurial does something similar][hg].

Each key in the section is the name of a module which should be imported 
on startup.  Giving the full path to the module means there is no 
requirement that we maintain every existent extension, since they can be 
provided by external packages.

At some point during startup (probably after most of the core haas modules
have been imported), HaaS will import each of the modules listed in the
extensions section of `haas.cfg`. These extensions can do whatever they need
to do to initialize themselves as a side effect of being imported. In the case
of switch drivers (see below), simply declaring a subclass of `Switch` will be
enough. I expect in most cases the amount of initialization needed will be
minimal.

Having this extension mechanism removes the requirement that the model module
imports the driver module directly, and so makes it possibly for drivers to
access the database without introducing dependency headaches.

A possible addition to this proposal would be to allow extension-specific
sections in `haas.cfg`, e.g.

    [extensions]
    my_package.haas_ext.my_extension
    ...

    [my_package.haas_ext.my_extension]
    ...

Though it isn't entirely clear to me in what cases this would be the right
mechanism; it amounts to a global variable, which should be avoided where
possible.

## Swtich database model

A new database model would be introduced to the haas core, `Switch`. `Switch`
will be a superclass for switch drivers, using [joined table inheritance][jti]
to implement inheritance at the database level.

The `Port` model will have an additional field, referencing the switch.

Extensions can add support for specific switches by subclassing `Switch`,
and implementing an `apply_networking` method, which takes a list of
(port, network, channel) tuples, each describing a change. (channel=None
can be used for a detach operation) the driver must not reorder the
operations, though it may execute adjacent operations in a single atomic
operation, if able.

A new api call, `switch_register` will be needed. It will require a `type`
parameter, which can be used to distinguish which subclass of switch to
instantiate. We can use `Switch.__subclasses__()` to discover valid
subclasses (probably building up a dictionary at startup). The subclass can
define a static `validate` method to verify that the remainder of the input
is appropriate for that type of switch.

The `serve_networks` daemon can apply networking operations by following
links from nics to ports to switches, and invoking the `apply_networking`
method on the correct switch.

## Porting existing drivers

The `nexus` and `dell` drivers can be each be modified to declare a subclass
of `Switch`, storing the information that was previously in `haas.cfg`
(e.g. host, password...) as instance variables/columns.

The `simple_vlan` and `complex_vlan` drivers, at least for present
functionality, are obviated by this change. The complex driver deals with
aggregating multiple switches and dispatching calls to the correct underlying
switch, but in the model described above, this "just works" --- simply
following the links from nics to ports to switches will yield the right result.
`simple_vlan` exists primarily as a way to provide the same abstraction as
`complex_vlan`, but without the aggregating implementation.

There are things to think about related to possible future network types.
In the section "Multiple network types" below, I address these, though
They need not be implemented along with this change --- it is sufficient
to convince ourselves that we can extend this model naturally when need be.

## Incorporating a recursive HaaS network driver

The recursive HaaS network driver could be implemented as a switch; the
database object would store:

* The API endpoint to the base HaaS
* The project name (and credentials) to use

Port labels for the recursive HaaS driver would be (node label, nic label)
pairs for the corresponding objects in the base HaaS.

`apply_networking` would forward calls to base HaaS.

Note that this proposal does not attempt to tackle the async-related
questions that this raises; we still need to figure out that design
problem.

# Multiple network types

We may eventually want to support not just different switches, but
different types of *network*. Right now the only type of network
is an 802.1q VLAN network, with the VLAN id allocated statically and
globally at network creation time.

In the future, we may want to add support for other things including:

* vxlans
* VLANs with ids allocated on a per-port basis (i.e. can be connected
  on any channel, and does not need to reserve the VLAN id globally).
  Juniper switches apparently are able to support this, though we can't
  transparently span multiple switches this way, like we can with the
  current network type.
* Entirely other network types, e.g. infiniband or fibrechannel.

When the time comes, we can break out the `Network` database model into
subclasses, much the way we have here. Instead of a network_id field,
we'd have a type, and the subclass's table would store any necessary
extra information. We're essentially already doing this with the VLAN id.

As of right now, the HaaS assumes all networking equipment forms a
fully-connected graph, which means that it must be possible to attach a given
network to any port in the network. This proposal does not provide a way to
remove that constraint, but it would still be possible to use e.g. the
non-global VLAN driver when you have a network that supports it. An
administrator would have to be sure to only enable network type drivers which
are compatible with their switches, but we could check the configuration up
front to make this less hazardous.

[jti]: http://docs.sqlalchemy.org/en/latest/orm/inheritance.html#joined-table-inheritance
[hg]: http://mercurial.selenic.com/wiki/UsingExtensions
