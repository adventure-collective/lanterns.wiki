A string/strings of lights are driven by a network connected device.

Each device will have a hard coded identifier, which can be used to map light/lantern positions (IP addresses might change).

The device will connect to the network and open a udp server on port 80

Incoming messages will be handled:

* FILL rrggbb
* SETALL rrggbb rrggbb rrggbb 
* SET idx rrggbb idx rrggbb idx rrggbb
* FADEALL intensity
* MODE {PERSIST, FADE} 

Outgoing message to help with configuration (sent every 5s as multicast)

* HELLO {ID} {IP.ADDRESS}