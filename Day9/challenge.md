## Day 9 – Threat Hunting via Sigma-like Detections

### Scenario

You’ve been assigned to perform proactive threat hunting based on suspicious command-line activity and known LOLBins (Living Off the Land Binaries). These activities often fly under the radar of basic alerting systems, so your task is to manually hunt them using Security Onion logs.

The SOC has observed increased usage of dual-use tools like `certutil`, `bitsadmin`, and `mshta`. These are often abused for downloading payloads, staging malware, or executing code stealthily.

Your role today is to search through the logs for potential signs of these tools being misused and provide a short report of findings.

### Objective

* Hunt for suspicious use of LOLBins such as `certutil`, `bitsadmin`, `mshta`, `powershell -enc`, or `regsvr32`
* Document command-line activity, endpoint hostname, username (if visible), and timestamp
* Correlate your findings across at least two systems (e.g., attacker and victim)

### Tools You May Use

* Security Onion > Hunt Interface
* Zeek > `dns.log`, `conn.log`, and `notice.log`
* Sigma-style queries (mimicking Sigma rule logic)

Example query:

```
winlog.event_data.CommandLine:(*certutil* OR *bitsadmin* OR *mshta*)
```

### What to Submit

* Screenshots of logs or filtered query results
* Summary of each suspicious activity: Tool used, system, user, time
* A short explanation of why the command was suspicious

### Bonus

* Identify if the observed behavior matches any MITRE ATT\&CK techniques (e.g., T1105, T1218)
* Propose a basic detection logic or Sigma rule based on your findings

### Hints

* Refer to **Module 5** of the Intermediate Learning Path for examples of Sigma-style detection tuning
* Use timestamps and hostnames to cross-reference with your earlier findings from Day 7 and 6
* Some suspicious activity may occur shortly after credential abuse or malware drop events

---

This challenge builds your ability to detect subtle but d
