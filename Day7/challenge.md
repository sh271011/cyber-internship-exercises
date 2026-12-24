## Day 7 – Malicious File Execution Forensics

### Scenario

A user on one of the internal endpoints reported unusual behavior and slow performance. Falcon XDR has flagged this system for suspicious file execution activity, and Security Onion has detected file download patterns followed by process creation.

Your role today is to simulate a SOC Tier 2 analyst conducting forensics around a potential malicious file execution event.

### Objective

* Identify the host involved in the execution
* Determine how the file was downloaded (e.g., browser, curl, certutil)
* Check what file was executed, and if it triggered a child process or made external connections
* Correlate evidence between Falcon XDR and Security Onion (Zeek/Suricata logs)

### Tools You May Use

* Security Onion > Hunt (Zeek: `files.log`, `http.log`, `dns.log`, `conn.log`, `process.log`)
* Falcon XDR > Detections > File Execution & Process Tree View
* Falcon XDR > Host Timeline or Search > `event_simpleName:ProcessRollup2`

### What to Submit

In your `solution.md`, include:

* The hostname and IP of the affected system
* Evidence showing how the file was downloaded (URL, process)
* Evidence of file execution and child process spawning
* Screenshots or timeline from Falcon XDR
* A short summary of findings: was this clearly malicious? Why or why not?

### Bonus

* Check whether the same hash of the downloaded file appears on other systems using Falcon search
* Use `file.log` in Zeek to extract the file metadata or hashes and research it on VirusTotal

### Hints

* Start with Zeek HTTP logs in Security Onion to see GET/POST requests
* Pivot to Zeek `files.log` for file hash and type
* Then search for the process execution chain in Falcon XDR

---

Think like an investigator. You’re not just confirming alerts — you’re uncovering the story behind them.
