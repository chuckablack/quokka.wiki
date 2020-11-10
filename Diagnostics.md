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

There are some important points about packet capture to be aware of:

* The user must press the "START CAPTURE" button to initiate the capture. I.e. the capture doesn't start automatically, you must press the button.
* It will take a while for packets to begin to appear - remember that this is a web interface, and as you can see at the top of the screen, in the "Time until refresh", the screen is only updated every minutes.
* There may be limited packets captured - remember that quokka can only capture what it can see.

In addition, the specifics of what is captured depends on the place from where the capture was initiated:
* For devices, packets that match the IP address of the device are captured.
* For hosts, packets that match the IP address of the host are captured.
* For services, packets that match the service's TCP/UDP port are captured. Note that we don't also filter based on the 'target', since this may be either a hostname, or may not even apply.

Regarding the table itself, we display the time, Ethernet source/destination, IP source/destination, protocol, and source/destination port. You can click the arrow at the far left of the screen, to expand and see the details of the specific packet.

***

[[images/portscan-1.png]]
[[images/portscan-2.png]]


***

[[images/traceroute.png]]