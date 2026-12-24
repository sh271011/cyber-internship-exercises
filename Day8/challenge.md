## Day 8 – Alert Validation and Escalation

### Scenario

In any SOC environment, it’s easy to get overwhelmed by the volume of alerts. Today, your focus is on validating a real alert from Security Onion’s Hunt interface and deciding whether it’s a true positive (malicious) or a false positive (benign).

You will play the role of a Tier 1 SOC analyst. This is a triage exercise: not everything is a threat, and not everything should be escalated.

### Objective

* Access Security Onion > Hunt interface
* Locate an alert from Suricata or Zeek that seems interesting
* Investigate supporting evidence (packet info, conn logs, DNS logs, file logs)
* Determine if the alert is a true or false positive
* Document your reasoning and recommend whether to escalate or close the case

### Tools You May Use

* Security Onion > Hunt interface
* Zeek logs: conn.log, dns.log, http.log, files.log
* Suricata alert summary
* Wireshark (optional) for reviewing packet captures

### What to Submit

In your `solution.md`, provide:

* The alert you chose (include screenshot or alert metadata)
* Steps taken to validate the alert
* Conclusion: True or False Positive
* Justification for your decision
* Escalation recommendation and reasoning

### Bonus

* Correlate the alert with known threat actor TTPs using MITRE ATT\&CK or open-source threat intel
* Identify if a similar alert occurred earlier in the week (hint: check timestamps and alert descriptions)

### Hints

* Use filters like `event_type:alert` or `signature:*` in Hunt to narrow down alerts
* Don't jump to conclusions—trace the flow and analyze context
* Refer to **Module 2** from the Intermediate Threat Detection & IR Path for Tier 1 to Tier 2 escalation flow examples

---

**Every SOC needs great triagers. Show your analytical thinking today—it's not about being fast, it’s about being correct.**
