Quokka provides a number of functions which may loosely be called 'diagnostic' in nature. These are:

* **Packet Capture**: Quokka will use the 'scapy' tool to capture packets to/from specific IP addresses or services. The result is a list of captured packets, which can be expanded to examine the specific contents of each packet.
* **Port Scan**: Quokka will use the 'nmap' tool to scan hosts, looking for open ports. Quokka uses either a simple TCP port scan, or an extended scan, which does deeper probing and analysis. The result is nmap output showing the host and port information.
* **Traceroute**: Quokka will perform a scapy traceroute to determine the layer 3 route between the source (the quokka server by default), and the specified destination. The result is an image showing the results.

> _Note that these diagnostic functions require sudo privileges, which should not be done directly from a web application (as is quokka), and thus are run as independent processes. And as such, these can be run remotely, called 'remote workers' in quokka, and described in detail elsewhere in this documentation._

Examples of each are shown below.

***

### Packet Capture

For devices, hosts, and services, quokka can perform packet captures. The following is such an example:

[[images/capture.png]]


***

[[images/portscan-1.png]]
[[images/portscan-2.png]]


***

[[images/traceroute.png]]