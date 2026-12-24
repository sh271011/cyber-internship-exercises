## Day 6 – Account Persistence Investigation

### Scenario

An alert from Falcon XDR flagged a suspicious scheduled task on one of the victim machines in the Internal Workstation Zone. Persistence is a common tactic attackers use to maintain long-term access to compromised systems.

Your goal today is to investigate the endpoint for persistence techniques like scheduled tasks, registry run keys, or startup folder artifacts. You will use both endpoint access and telemetry data from Security Onion and Falcon XDR.

### Objective

* Identify any suspicious scheduled tasks or startup scripts
* Investigate common persistence mechanisms on Windows endpoints
* Review relevant logs in Falcon XDR and Security Onion
* Summarize your findings, including IOC details if applicable

### Tools You May Use

* `schtasks /query /fo LIST /v`
* `reg query HKLM\Software\Microsoft\Windows\CurrentVersion\Run`
* `Autoruns` (Sysinternals)
* Falcon XDR console (Detections/Host timeline)
* Security Onion > Hunt > Sysmon logs

### What to Submit

In your `solution.md`, include:

* Any suspicious tasks or registry entries you found
* Steps taken to identify them (commands, screenshots, etc.)
* Telemetry correlation with Falcon or Security Onion
* A short paragraph on how such persistence can be mitigated or remediated

### Bonus

* Correlate timestamps from `schtasks` and `Sysmon` TaskCreation events in Hunt
* Compare with scheduled tasks visible in Falcon Host timeline

### Hints

* Check for oddly named or hidden scheduled tasks
* Look for registry entries pointing to unusual file paths or encoded scripts
* Use **Module 2** of the Intermediate Learning Path for real-world examples of persistence mechanisms

---

This challenge builds your forensic mindset and helps you think like a Tier 2 analyst examining post-compromise behavior. Let me know when you're ready to proceed to Day 7!
