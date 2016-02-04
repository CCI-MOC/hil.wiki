The doc `haas/docs/extensions.rst` describes the requirements and standards we need to adhere to while writing extensions for HaaS.

Following post is a hands-on approach describing which files and what code to modify in the existing HaaS code-base to include a new driver or extension. 

As an example, we are going to extend HaaS code-base to support an IPMI driver. 

Open the `haas.cfg` and look at the `[extensions]` section 
You may see entries like following.

```
[extensions]
# List of extensions to load. The values should all be empty. See
# ``docs/extensions.rst`` for more details.
    haas.ext.network_allocators.vlan_pool =
    haas.ext.driver.switch.dell =
    haas.ext.driver.switch.complex_vlan =

```
Every driver can be classified under some type, it is a good idea to group them together under generic name. Therefore:

* `vlan_pool` is an extension that resides under `haas/ext/network_allocator` 
* `switch` holds drivers each for each type of switch, which is placed under folder `driver`

IPMI is autonomous subsystem that helps to manage and monitor the host, independent of host's CPU, Bios (or Firmware) and OS 
([[click here|https://en.wikipedia.org/wiki/Intelligent_Platform_Management_Interface]], for details)

Generic name for such functionality is ***out of band management***. We can create a common folder `obm` under which we can add the ipmi driver. 

```
cd /haas/haas/ext/
mkdir obm
touch __init__.py
```
Under `obm` create a file named `ipmi.py` or any name that easily indicates its function.
Add your code in that file. 

The code will mostly start with a class_name same as the file name and will be polymorphic on its superclass `obm`. 

Sample Code:

```
 """IPMI driver for implementing out of band management."""

import ....
import .....

Class Ipmi(Obm):
<your code here>
```

## Making HaaS aware of your driver:

So, you have your driver/extension code and you placed at appropriate location in the source tree. 
This section will explain how HaaS can start using it. 

* Add `Obm` (superclass of `Ipmi`)  to `Model.py` :

```
Class Obm(AnonModel):
     """ All classes in model.py are inherited from either AnonModel or Model """

    def method1:
        """ doc string for method1 """
   
    def method2: 
        """ doc string for method 2 """

```
* Add methods that you want all children of this class to inherit. Exact implementation of which is left for individual driver. In essence this is similar to the interface class in Java.

*All tables in the HaaS database are created using the information from `model.py`. Adding the superclass here ensures that requisite tables are created when an extension is activated using haas.cfg.  

## Register the driver   

After we have the requisite interface class ( `Obm` superclass in `model.py` ) and specific implementation of it (like `ipmi.py`), we will also have to register it with ~HaaS. 

* This is done via making following changes in `server.py` located under `haas/haas/`
cat server.py:

```
""" Manage server-side startup"""

import ...
import ...

def register_drivers():
    """Put all of the loaded drivers somewhere where the server can find them.

    This must be run *after* extensions have been loaded.
    """
    build_class_map_for(model.Switch)
    build_class_map_for(model.Obm)
```

## Don't forget the users
If you driver has methods that users can use, please write appropriate api for them and include it in `api.py` and include its corresponding command line wrappers in `cli.py`.


## Finally
When you wish to activate your driver add the extension in the `haas.cfg` under section  `[extensions]`


## Wait, one last thing:
Test your code, before submitting. :-)

 
