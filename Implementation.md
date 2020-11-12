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