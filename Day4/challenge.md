## Day 4 – Internal Vulnerability Assessment

### Scenario

Now that you have identified reachable systems inside the internal network, it's time to shift from reconnaissance to vulnerability enumeration.

Today, you will simulate the work of an attacker or red teamer trying to find weak or outdated services running in the Internal Workstation Zone (`192.168.3.0/24`).

Your job is to run an internal vulnerability scan using tools available on the Kali VM and document potential targets for privilege escalation or lateral movement.

### Objective

* Identify services running on live hosts in the internal network
* Use vulnerability scanning tools to assess known CVEs or weak configurations
* Prioritize 2–3 hosts that look most exploitable and justify why

### Tools You May Use

* `nmap` with scripts: `nmap -sV --script vuln`
* `nikto` for HTTP service enumeration
* `enum4linux` for SMB enumeration
* Optional: `searchsploit` to correlate service versions with known exploits

### What to Submit

In your `solution.md`, provide:

* List of scanned hosts and open services
* Any identified CVEs or weak services (e.g., anonymous FTP, open SMB shares)
* Screenshots or sample commands used
* A summary of top 2–3 vulnerable hosts and justification

### Bonus

* Cross-reference services you see in Security Onion > Zeek > conn.log with your nmap findings
* Check if any of the vulnerable hosts also show up in Falcon XDR detections

### Hints

* Use `nmap -Pn -p-` to identify all open ports before running service/version detection
* If scan results are noisy, use `grep` or `awk` to filter key findings
* Refer to **Module 1 and 2** from the Intermediate Learning Path for examples on enumeration and early threat detection

---

**Keep it legal** – you are scanning your lab network only. Never run these tools outside the lab environment.
