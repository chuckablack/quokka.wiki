Before we begin looking at the quokka implementation:

> _The first thing to be aware of is that the basic quokka functionality was implemented by me in only three weeks. Admittedly I've been doing this all my life - however, the point to take away is that a huge amount of the code here comes from open source. So, do not worry that quokka is too much for you. Besides, **anything** you learn from this implementation, will help to bolster your knowledge and understanding of programming._

So without further ado, let's look at the implementation.

# Quokka Implementation

Quokka is implemented with two _main_ components. These are:

* **quokka**: Also sometimes referred to as the quokka server, this is the main quokka application, which monitors devices, hosts, and services, and initiates executions of functions such as packet capture, port scan, and traceroute. Quokka is implemented in Python, using the Flask web application framework.

* **quokka-ui**: This is the UI component of quokka, which utilizes the React Javascript framework, which serves up the quokka UI pages.

In addition to these two components, quokka may invoke various **worker** programs, written in Python, which perform various diagnostic functions.

Lastly, quokka stores data about devices, hosts, and services, and their status, in a **database**.

The following image shows the general design of quokka:

[[images/quokka-overview.png]]

As mentioned earlier, quokka benefits from open source software for much of its functionality. Below is a partial list of the open source code used by quokka:

* **Flask**: Flask is the main web application framework, in which quokka runs. That means that Flask provides the web server, and provides a framework for the implementation of REST APIs, that are used by the quokka UI, as well as by workers, and even by devices.
* **SQL Alchemy**: SQL Alchemy is the database framework used by quokka, which allows quokka to attach to an SQL database (we are using PostgreSQL). Information about devices, hosts, and services, status information, summaries, events, packet captures, etc. are all stored in the DB.
* **NAPALM**: For communication with certain devices, quokka uses NAPALM, which provides a higher-level abstraction of basic networking functions such as getting configs, ARP tables, traffic data, etc., using a single interface. NAPALM translates requests into the appropriate SSH or NETCONF requests and responses.
* **ncclient**: Sometimes NAPALM doesn't support NETCONF where it might be desired, so quokka has the ability to do certain things via the ncclient library.
* **scapy**: Fortunately, "scapy" is easier to use than pronounce (I'm still not sure which is correct). Scapy is a useful set of Python functions for doing things such as packet capture and traceroute (which quokka uses), and even goes so far as to allow injecting packets into the network.
* **nmap**: Nmap is a tool, like scapy, that allows quokka to perform functions very similar to what scapy does. For quokka, we are using nmap for port scanning.

The following image shows how some of these open source libraries are used in quokka:

[[images/quokka-open-source.png]]

There are a number of topics to be explored regarding quokka's implementation, such as:

* [Discovery](https://github.com/chuckablack/quokka/wiki/Discovery)
* Device communication (NAPALM, ncclient, HTTP)
* Device monitoring threads (device status and compliance)
* Host monitoring thread
* Service monitoring thread (HTTP, DNS, NTP)
* REST API (user interface, devices, workers)
* Database tables (devices, hosts, services, status, summaries, configurations, workers, diagnostics replies)
* Worker communication (messaging e.g. rabbitmq, HTTP)