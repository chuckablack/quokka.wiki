Quokka monitors devices in two ways:

* **Availability/Response Time**: Quokka goes out to the configured devices and polls them using the appropriate device communication mechanism, e.g. NAPALM or ncclient.
* **Compliance**: Quokka attempts to read the device's software version, and configuration, and compares these against a stored 'standard' value for each. If they match, quokka considers it to be compliant, and if not, quokka considers that it is out of compliance.

### Availability

If the device replies, it is considered to be 'available'. Further analysis could be done, e.g. a heuristic considering memory or CPU utilization, perhaps the state of forwarding buffers, etc., but quokka does not attempt to do this, at this time.

### Response time

Quokka times how long it takes from initiating the request for information from the device, e.g. via NAPALM, to the time the response is received, and the difference is the "response time". Note that this number if going to be way larger than the response time for hosts, where only a ping is done, or services, where only a brief request (e.g. grabbing an HTTP web page) is executed.

In comparison, for devices using NAPALM, the elapsed time from initiation until completion will involve establishing a connection to the device (e.g. SSH login handshake), gathering of information (e.g. CPU and memory), and returning those values to quokka. This is why response times e.g. to the default Cisco sandbox devices takes exceptionally long. With your own device locally, it should be much faster.

### CPU and memory utilization

Some devices are able to provide information about CPU and memory utilization, and NAPALM makes this available when you get the 'facts' for a device. So when monitoring with NAPALM, quokka is able to get this information. Also, in the simulated "SDWAN" devices, I have implemented the random values for cpu and memory, and return those in the "heartbeat" message. Using ncclient, I was unable to figure out how to parse the XML to get those values, and so they are not available.