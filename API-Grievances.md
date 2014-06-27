Let's collect all of the things that we'd like to change about the HaaS API.

- `Switch` and `Port` are not really used.
- Right now *all* labels are globally unique (per class). In some cases this really makes no sense. For example nics should be namespaced by a node.