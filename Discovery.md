**Hosts** are discovered automatically by quokka. There are a number of ways that this might be accomplished - e.g. both _scapy_ and _nmap_ have various auto-discovery methods.

However, I chose to implement this discovery process as a simple ping through all IP addresses in the subnet (aka 'ping sweep').