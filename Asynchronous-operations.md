# Overview

HaaS network operations are currently asynchronous: users request that a node's NIC be {dis}connected, and sometime later it does it. Currently, users have no way to see if there was an error with that operation or if it completed (short of constantly querying the operation to see if it happened, assuming it's exposed).

This page proposes an interface and implementation for accomplishing these. It brings the API closer to a UUID-type (via the `GET /status/<id>` operation) while maintaining user-friendliness via the show_nic() interface.

# Interface

* Each async operation returns an opaque `id` that can be queried for status.
* Do a GET on `/status/<id>` to get the status of a particular operation
* `/status/<id>` returns the status of that particular 
* A list of recent statuses are also shown in `GET /<node>/<nic>`, aka show_nic().
* \[optional\] show information about what the operations was (like 'Connect port 10 to VLAN 20')

The advantage of having the information in both places is that:
a. Scripts that want to do a simple "poll until done" can always use /status. If we add other async operations (like OBM or others), the interface will be consistent for each async operation.
b. Interactive users that want to see the status of NICs can look at show_nic().

* Error information accompanying an error state would be only be presented to administrators, since it could contain sensitive pexpect output (like the attempted switch username/password or the switch port name)

# Internals

* A UUID should be used for `id` so that users can't get other users' statuses
* The Network Action Queue should add a `status` enumerated column which is either `PENDING`, `ERROR` or `DONE`. Each operation that currently checks the queue should add `AND status = PENDING`.
* The Operation Engine should periodically delete the `status = DONE` entries that are older than a tunable amount of time (like 1 hour or day)

# CLI

Optional is whether to expose this in the CLI. Maybe via a --wait flag, once we have argparse integrated (#431)?
