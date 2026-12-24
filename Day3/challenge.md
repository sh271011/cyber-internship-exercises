## Day 3 – DNS Beacon Detection (Outbound Analysis)

### Scenario

You've been alerted to a rise in DNS queries from one of the internal endpoints, and there's suspicion that an attacker may be using **DNS tunneling or beaconing** to communicate with a command-and-control server.

In this challenge, you'll perform **outbound DNS log analysis** using **Security Onion** to detect suspicious domain requests that could indicate malware or staged payload callbacks.

### Objective

* Analyze **Zeek DNS logs** for patterns like:

  * Repeated requests to uncommon domains
  * Long subdomain structures (indicative of tunneling)
  * High frequency or entropy in FQDNs
* Identify the **internal IP** responsible
* Determine the **suspicious domain(s)** being queried

### Tools & Platform

* Security Onion Console: [192.168.10.5](https://192.168.10.5)
* Username: `labuser` | Password: `Lab@2025!SocAdmin`
* Interface: Hunt > Zeek > DNS logs

### What to Submit

In your `solution.md`, include:

* Internal IP(s) associated with suspicious DNS activity
* Domain(s) or FQDNs identified as potential indicators
* Justification for why the behavior is suspicious
* Screenshots or query examples used

### Bonus

* Try comparing these findings with connection logs (`conn.log`) to see if DNS was followed by IP-based communication
* Check if the queried domain was seen in **CrowdStrike Intel** or caused an alert in the Falcon Console

### Hints

* Use filters like `query: *.xyz` or regex-like patterns to catch encoded subdomains
* Sort by frequency or length of domain names
* Look for signs like `.top`, `.xyz`, or DGA-style domains

Refer to **Module 1 or Module 3** of the Intermediate Learning Path for DNS tunneling and threat intel correlation techniques.
