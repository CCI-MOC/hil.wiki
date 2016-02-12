## Symptom
You wish to release a node back to HaaS. So you detach the node from the network of your project and then detach the node. 
Sometimes while releasing a node you might come across the following error:

```
Unexpected status code: 409h
Response text:
{"msg": "A networking operation is already active on the nic.", "type": "BlockedError"}
Unexpected status code: 409
Response text:
{"msg": "Node attached to a network", "type": "BlockedError"}
```

##Cause 1:
There are multiple reasons why this would happen.
Haas network server, queues all requests pertaining to network operations and executes them FIFO. 
The above error may happen simply because the queue is taking long to get cleared.

###Resolution:
Waiting for sometime and rerunning the operation should solve the problem


##Cause 2:
If it the error persists say after few minutes. Chances are that the haas network server is dead. 

###Resolution:
Restart the network server. The exact command is (will change in future)
```(cd /var/lib/haas && su haas_user -c 'haas serve_networks') &```

confirm the server is running 
```ps -aux |grep haas_user```
Sample output: (exact output may differ from your environment)
```
root      8057  0.0  0.0  78000  2248 pts/15   S    11:27   0:00 su haas_user -c haas serve_networks
```
If the haas network server fails to start, look here for possible resolution
[[HaaS network server fails to start]]
or go back to [[Index | Troubleshooting HaaS]]




 


