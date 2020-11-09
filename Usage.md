This section describes what quokka does, and how to use it.

***

## Overview of Features

Quokka does a number of things, primarily with the following entities:
* **Devices**: networking devices such as switches, routers, wireless devices, WAN devices, etc.
* **Hosts**: anything on the network with an IP address, such as laptops, desktops, phones, tablets, even WiFi doorbells, outlets, TVs, etc.
* **Services**: services such as HTTP, DNS, NTP, etc.

### Auto-discovery versus configuration
* **Devices** are configured by the user, and are monitored currently either through NAPALM or via NETCONF, using the ncclient library.
* **Hosts** are automatically discovered, using a simple ping-sweep, currently only for the local subnet (but configuration of subnets to be discovered will probably be added soon), and are monitored using ping.
* **Services** are configured by the user, and are monitored according to the service (e.g. HTTP is monitored by making an HTTP request, DNS via making a DNS request, etc.)

### Continuous monitoring
* **Devices** are continually monitored, currently on 5 minute intervals, for availability and response time. In addition, quokka examines compliance for the software version of the OS, and compliance for the standard configuration. (note that due to some issues with NAPALM, the configuration compliance is questionable, and requires some work).
* **Hosts** are continually monitored, currently on 5 minute intervals, for availability and response time. In addition to this, quokka summarizes these values hourly, and records the hourly average response time and availability. Quokka currently has arbitrary SLA values set, which are displayed, and events generated, for whether the SLA is being met or not.
* **Servcies** are continually monitored, currently on 5 minute intervals, for availability and response time. In addition to this, quokka summarizes these values hourly, and records the hourly average response time and availability. Quokka currently has arbitrary SLA values set, which are displayed, and events generated, for whether the SLA is being met or not.


