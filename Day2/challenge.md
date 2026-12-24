## Day 2 – Beaconing Behavior Analysis via Security Onion

### Scenario

You suspect that one of the endpoints in the Internal Workstation Zone is exhibiting early-stage command-and-control (C2) behavior. This could be part of an initial access or staging attempt.

Today, you will explore the **Security Onion Hunt interface** to identify beaconing patterns that indicate a compromised host calling back to an attacker-controlled server.

### Objective

* Use **Zeek logs** via Hunt to search for beaconing traffic.
* Identify any IP or domain that appears to communicate at regular intervals.
* Correlate the suspected beaconing host with its internal IP.

### Tools & Platform

* Security Onion Console: [192.168.10.5](https://192.168.10.5)
* Username: `labuser` | Password: `Lab@2025!SocAdmin`
* Interface: Hunt > Zeek > Connections or Notice logs

### What to Submit

In your `solution.md`, provide:

* The IP address of the internal host exhibiting beaconing behavior
* The external IP/domain it's connecting to
* The frequency/pattern of the connections
* A brief summary of your investigation steps
* Screenshots if necessary to support your findings

### Bonus

* Try to correlate this host activity with any other detections in **CrowdStrike**.
* Use the Google Chrome bookmark to access Falcon Console and check for any matching detections or alerts.

### Hints

* Use `conn.log` to look for recurring periodic connections
* Apply filters like `id.orig_h: 192.168.3.0/24` and sort by connection timestamps
* Refer to **Module 1** in the Intermediate Learning Path if you need help identifying beaconing behavior.
