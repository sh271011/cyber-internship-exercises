## Day 1 – Internal Network Recon (Attacker Zone)

### Scenario

You’ve just gained a foothold inside the attacker VM (Kali Linux at `192.168.1.2`). From here, your first goal is to map the internal workstation network segment.

Understanding internal visibility is a crucial first step for any adversary. Today, you'll simulate basic reconnaissance to discover reachable systems inside the Internal Workstation Zone.

### Objective

* Identify live hosts in the `192.168.3.0/24` range
* Document their IP addresses, hostnames (if resolvable), and open ports/services

### Tools You May Use

* `netdiscover`
* `arp-scan`
* `nmap`
* `ping`, `nslookup`, `dig`

### What to Submit

In your `solution.md`, provide:

* A list of live IPs discovered
* Any resolved hostnames
* List of open ports and identified services
* A brief note on which tool(s) gave you the most accurate results and why

### Bonus

Cross-check if any of these hosts are generating traffic visible in Security Onion. You may refer to Zeek connection logs to correlate observations.

### Hints

Refer to **Module 1** of the Intermediate Threat Detection & IR Learning Path if you need inspiration.
