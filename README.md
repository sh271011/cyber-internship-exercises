## Cybersecurity Intern Challenge 

Welcome to your two-week cybersecurity challenge journey at **Northbridge Biologics**. Over the next 10 days, you will face a series of real-world security scenarios that test your foundational skills, tool knowledge, problem-solving, and analytical thinking.

You are encouraged to document your process clearly, use any tools or approaches you deem fit, and commit daily updates to this repository. Submit your solutions by creating a branch for each day (e.g., `day1`), add your work in the `solution.md`, and open a Pull Request for review.

Let this challenge be a supportive and empowering experience — not a test, but a growth journey. You're not alone, and this is your space to explore, experiment, and learn. You've got this!

---

### 🧭 Lab Credentials

> ⚠️ Each machine has its own credentials for realism. Use the correct login for each host.

| Host                        | IP           | Username                 | Password            | Notes                             |
| --------------------------- | ------------ | ------------------------ | ------------------- | --------------------------------- |
| Kali Attacker               | 192.168.1.2  | `labuser`                | `Go2atc4labs!`      | Attacker VM                       |
| Windows Victim 1            | 192.168.3.2  | `victim01`               | `Lab@2025!User01`   | Domain-joined                     |
| Windows Victim 2            | 192.168.3.4  | `victim02`               | `Lab@2025!User02`   | Domain-joined                     |
| Linux Host                  | 192.168.3.3  | `labuser`                | `Go2atc4labs!`      | Internal Workstation Zone         |
| AD Server (threathunt-dc01) | 192.168.2.3  | `admin`                  | `Go2atc4labs!`      | Domain Controller                 |
| Security Onion (SO-PROD)    | 192.168.10.5 | `labuser`                | `Lab@2025!SocAdmin` | Management Access                 |
| Security Onion Sniffer      | 192.168.5.5  | —                        | —                   | No login, sniffing only           |
| CrowdStrike Console         | —            | `wwt.xdr.lab@wwtatc.com` | `Labpass01!`        | Access via Google Chrome bookmark |

---

### 🌐 Lab Topology Overview

![lab_topology](./images/threat_detection_intermediate_Kali.png)

**Zones & Key Hosts:**

* **Attacker Zone:** Kali Linux Attacker – `192.168.1.2`
* **Internal Workstation Zone:**

  * Windows 10 Victim 1 – `192.168.3.2`
  * Windows 10 Victim 2 – `192.168.3.4`
  * Linux Host – `192.168.3.3`
* **Internal Server Zone:**

  * AD Domain Controller (threathunt-dc01) – `192.168.2.3`
* **Security Monitoring:**

  * Security Onion (SO-PROD)

    * Management: `192.168.10.5`
    * Sniffing/Mirroring: `192.168.5.5`
* **CrowdStrike Console:** Accessible via browser (external NAT). Bookmarked in Chrome.

---

### 📁 Repository Structure

```
cyber-internship-challenge/
├── README.md
├── WELCOME.md
├── .gitignore
├── Day1/
│   ├── challenge.md
│   └── solution.md
├── Day2/
│   ├── challenge.md
│   └── solution.md
├── Day3/
│   ├── challenge.md
│   └── solution.md
├── Day4/
│   ├── challenge.md
│   └── solution.md
├── Day5/
│   ├── challenge.md
│   └── solution.md
├── Day6/
│   ├── challenge.md
│   └── solution.md
├── Day7/
│   ├── challenge.md
│   └── solution.md
├── Day8/
│   ├── challenge.md
│   └── solution.md
├── Day9/
│   ├── challenge.md
│   └── solution.md
├── Day10/
│   ├── challenge.md
│   └── solution.md
└── .github/
    └── ISSUE_TEMPLATE/
        └── day_challenge_template.md
```

Each `challenge.md` contains the task description. You will add your responses in the corresponding `solution.md`.

---

### 🔧 Daily Workflow

1. Clone the repository:

   ```bash
   git clone git@github.com:wwt/cyber-internship-challenge.git
   ```
2. Navigate to the directory:

   ```bash
   cd cyber-internship-challenge
   ```
3. Create a new branch for the day:

   ```bash
   git checkout -b day1
   ```
4. Add your work in `Day1/solution.md`
5. Commit and push:

   ```bash
   git add Day1/solution.md
   git commit -m "Add Day 1 solution"
   git push origin day1
   ```
6. Open a Pull Request for review.

Repeat this for each day with a new branch.

---

### ✅ Expectations

* Complete each day’s task by EOD
* Document steps, tools, reasoning, and findings clearly
* Participate in reviews if requested
* Ask questions when blocked — initiative matters

You've got this, graci — take your time, be curious, and enjoy the process!

---

### 📅 Daily Challenge Briefs

#### 📘 [Day 1 – Internal Network Recon (Attacker Zone)](Day1/challenge.md)

Identify reachable hosts in the Internal Workstation Zone from the Kali VM. Use `nmap` or `netdiscover`.

#### 📘 [Day 2 – Beaconing Behavior Analysis via Security Onion](Day2/challenge.md)

Investigate suspicious beaconing or staging traffic via Security Onion Hunt interface.

#### 📘 [Day 3 – DNS Beacon Detection (Outbound Analysis)](Day3/challenge.md)

Use Zeek logs in Security Onion to analyze DNS-based C2 patterns.

#### 📘 [Day 4 – Internal Vulnerability Assessment](Day4/challenge.md)

Scan the Internal Workstation Zone for vulnerable or misconfigured services.

#### 📘 [Day 5 – Credential Hash Discovery and Cracking](Day5/challenge.md)

Analyze and crack NTLMv2 hashes found via Responder from earlier lab activities.

#### 📘 [Day 6 – Account Persistence Investigation](Day6/challenge.md)

Investigate suspicious scheduled tasks or registry persistence on endpoints.

#### 📘 [Day 7 – Malicious File Execution Forensics](Day7/challenge.md)

Trace user-initiated downloads and executions of a suspicious file.

#### 📘 [Day 8 – Alert Validation and Escalation](Day8/challenge.md)

Pick any alert from Hunt and validate if it is a true or false positive.

#### 📘 [Day 9 – Threat Hunting via Sigma-like Detections](Day9/challenge.md)

Hunt for use of LOLBins like `certutil`, `bitsadmin`, and flag anomalies.

#### 📘 [Day 10 – Ransomware Lateral Movement Simulation](Day10/challenge.md)

Summarize attacker behavior and response tactics from ransomware simulation.

---

Let’s connect at the end of the challenge and review your experience, findings, and learning goals moving forward.
