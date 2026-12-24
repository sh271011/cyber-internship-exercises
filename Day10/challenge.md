## Day 10 – Ransomware Lateral Movement Simulation

### Scenario

You’ve reached the final challenge of your internship series. In this exercise, you'll analyze a simulated ransomware event involving lateral movement, file encryption, and multiple detection points across the environment.

You are expected to act as a Tier 2 SOC Analyst reviewing telemetry from multiple sources, identifying the attacker’s steps, and piecing together the timeline of events.

This challenge ties together what you've learned so far: recon, privilege escalation, malware execution, and threat hunting.

### Objective

* Review Security Onion dashboards (Zeek, Suricata, Sysmon)
* Identify indicators of lateral movement and ransomware execution
* Document source and target IPs, techniques used, and payload behavior
* Summarize attacker timeline and provide detection/response recommendations

### Tools You May Use

* Security Onion (Hunt interface)
* Falcon XDR Console (Detections & Host Timeline)
* MITRE ATT\&CK Navigator (to map TTPs)
* Analyst Notebook (for documenting findings)

### What to Submit

In your `solution.md`, provide:

* A high-level timeline of attacker activity (initial compromise to ransomware detonation)
* Key detections from Security Onion and Falcon XDR
* List of techniques used (e.g., PsExec, LSASS Dump, SMB lateral movement, etc.)
* Mitigations you would recommend
* (Optional) MITRE map screenshot

### Bonus

* Correlate logs from multiple sources (Sysmon, Zeek, Falcon)
* Identify any evasion attempts (e.g., renamed executables, LOLBins)

### Hints

* Review **Module 5 and Capstone Lab** in the Intermediate Learning Path
* Pay attention to hostnames, timestamps, and recurring attacker behavior
* Use filters like `EventID:7045`, `network.protocol:dns`, `ImageLoaded`, `ransom*`, or unusual process trees

---

**Congratulations** – You’ve completed the 10-day challenge series. Take a breath, review your progress, and be ready to share your findings!
