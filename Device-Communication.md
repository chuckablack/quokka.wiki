### Overview

Quokka communicates with devices using various mechanisms, depending on the setting of the 'transport' value in the 'devices.yaml' configuration file. There currently are three possible values:

* **napalm**: This indicates to quokka to use NAPALM to communicate with the device. NAPALM may use either SSH or NETCONF for the actual communication.
* **ncclient**: This indicates to quokka that it should use ncclient to communicate with the device.
* **HTTP-REST**: The intention of this setting is to indicate that the device will be sending heartbeat messages to quokka at regular intervals, which will be used to gather status information (currently), such as availability, response time, CPU and memorization utilization.

These communication mechanisms are described in more detail below.

### napalm

NAPALM is a handy python package that abstracts device communication, such that an application can do things like request device facts, environment, interfaces, arp table, etc., and NAPALM will actually perform the device communication. So, the application does not need to know about, or deal with, the nitty-gritty details of the communication process - NAPALM takes care of that.

Depending on the device type, NAPALM will get a "network driver", which is then used to communicate with the device. Examples of these driver types are "ios" and "nxos-ssh", which will use SSH for communication, and "nxos", which uses NETCONF. Juniper devices (which quokka does not address) use NETCONF.

NAPALM itself uses abstractions for it communication. E.g. it uses NetMiko for SSH communication in the examples I've seen. Of course, that is all hidden from us, we only need to access the NAPALM interface - that's the idea of having an abstraction layer.

### ncclient