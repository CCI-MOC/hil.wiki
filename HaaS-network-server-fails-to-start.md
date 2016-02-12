### Symptom:
While starting the HaaS network server, you may encounter the following error. 

```
ERROR: No network allocator registered; 
make sure your haas.cfg loads an extension 
which provides the network allocator.
```
### Cause 1: Indeed no network allocator is registered.

### Resolution: 
* Check the haas.cfg and confirm if network allocator is registered or not. 
* Sometimes having the option `dry_run` enabled (i.e. uncommented) may cause the same error. 

### Cause 2: Location of haas.cfg
* `haas.cfg` should be located at `/etc/haas.cfg` with the following ownership and permissions
```
-r--r-----. 1 haas_user backups 3134 Sep 11 14:55 haas.cfg
```
* Symlink of this file should be available at `/var/lib/haas`
```
lrwxrwxrwx. 1 haas_user haas_user 13 Feb 12 12:16 haas.cfg -> /etc/haas.cfg
```
#### Resolution:
Make sure that the file, symlink are in appropriate places with right ownership and permissions. 
Then try restarting the server. 





go back to [[Troubleshooting HaaS]]