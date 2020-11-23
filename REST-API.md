The quokka server presents a REST API for communication from other entities, to quokka. These REST APIs include:

* **UI**: There are a number of APIs - the bulk of them, actually - which serve to support communication between the quokka UI and the quokka server.
* **Device**: Quokka has a couple APIs for 'heartbeat' style communication, from devices that must use alternate means of communication with quokka. I.e. quokka normally initiates requests via SSH or NETCONF, but if that is impossible (e.g. SDWAN devices communicating via the public Internet), then this HTTP-based communication via the Device API can be used.
* **Capture/Portscan/Traceroute**: For the implementation of diagnostic functions such as packet capture, port scanning, or traceroute, a remote worker (i.e. not the quokka server) performs the task. The results of such functions - e.g. captured packets, or portscan/traceroute results - are communicated to the quokka server via these REST APIs.
* **Worker**: Quokka keeps track of the status of remote workers mentioned above, via the remote workers sending heartbeat REST API requests (not unlike devices) to the quokka server. In addition, the 'commands' for remote workers to perform capture, portscan, or traceroute, _may_ be communicated via these heartbeats.

The following image shows the REST APIs, also called "views" in software development terminology:

[[images/rest-apis.png]]