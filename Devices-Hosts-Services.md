### Devices

Here's an example of the Devices table:

[[images/devices.png]]

The devices table, above, shows a list of the devices that quokka is monitoring. For every device, quokka is going out to the device, establishing a connection (SSH or NETCONF), gathering information from the device, and displaying it in this screen (and elsewhere).

_Note: The devices named "SDWAN-..." is the table are simulating remote devices that are using HTTP to communicate with the quokka server, rather than the 'normal' method of quokka using SSH or NETCONF to communicate with the device_

The fields in this table are:

* **Actions**: These are buttons that will cause quokka to display other data, such as status, or to execute some diagnostic function, such as packet capture, config diff, or traceroute.
* **Status**: This field displays a green check mark (device responded to most recent request), or a red X (device failed to respond to most recent request).
* **Name**: A friendly name given to the device, which must be unique. (configured)
* **Hostname**: This is the hostname used to communicate with the device. (configured)
* **Vendor:OS**: This is the device vendor and OS. (configured)
* **IP Address**: This is the IP address that was discovered for the device.
* **CPU%**: This is the most recent CPU utilization retrieved or sent from the device.
* **Memory%**: This is the most recent Memory utilization retrieved or sent from the device.
* **Rsp Time**: This is the response time, in seconds, that it took to for communication with the device to occur.
* **Last Checked**: This is a timestamp when the device was last heard from.


***
### Hosts

Here's an example of the Hosts table:

[[images/hosts.png]]

***
### Services

Here's an example of the Services table:

[[images/services.png]]