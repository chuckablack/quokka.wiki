### Devices

Here's an example of the Devices table:

[[images/devices.png]]

The devices table, above, shows a list of the devices that quokka is monitoring. For every device, quokka is going out to the device, establishing a connection (SSH or NETCONF), gathering information from the device, and displaying it in this screen (and elsewhere). The fields in this table are:

* **Actions**: These are buttons that will cause quokka to display other data, such as status, or to execute some diagnostic function, such as packet capture, config diff, or traceroute.
* **Status**: This field displays a green check mark (device responded to most recent request), or a red X (device failed to respond to most recent request).
* **Name**: A friendly name given to the device, which must be unique.


***
### Hosts

Here's an example of the Hosts table:

[[images/hosts.png]]

***
### Services

Here's an example of the Services table:

[[images/services.png]]