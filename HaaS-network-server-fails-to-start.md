
ERROR: No network allocator registered
Issue was, that the haas network server was down and was not starting up.
It was complaining about 'network resource allocator not available'

The root cause was that the configuration file of haas.cfg






go back to [[Troubleshooting HaaS]]