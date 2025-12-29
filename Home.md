Welcome to the ASA-Firewall-clustering wiki!
**What is Clustering ?**
Clustering lets you group multiple ASAs together as a single logical device. A cluster provides all the convenience of a single device (management, integration into a network) while achieving the increased throughput and redundancy of multiple devices.
Clustering provides both high availability AND high performance.
**Why do we use Clustering if we already have HA?**
Key Reason: Performance & Scalability
Limitation of HA
* Only one firewall processes traffic
* Standby resources are wasted
* Throughput is limited to single ASA capacity
**When to Use Clustering?**
Data centers
ISPs
High-throughput environments
Millions of concurrent sessions
How The work Clustering?
 When you place the cluster in your network, the upstream and downstream routers need to be able to load-balance the data coming to and from the cluster using one of the following methods:
* Spanned EtherChannel (Recommended)—Interfaces on multiple members of the cluster are grouped into a single EtherChannel; the EtherChannel performs load balancing between units.

* Policy-Based Routing (Routed firewall mode only)—The upstream and downstream routers perform load balancing between units using route maps and ACLs.

* Equal-Cost Multi-Path Routing (Routed firewall mode only)—The upstream and downstream routers perform load balancing between units using equal cost static or dynamic routes.
