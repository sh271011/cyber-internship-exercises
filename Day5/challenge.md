## Day 5 – Credential Hash Discovery and Cracking

### Scenario

Yesterday, you identified vulnerable internal hosts. Today, assume one of those hosts has been compromised via SMB relay or LLMNR spoofing (refer to earlier learning path steps).

A suspicious file containing NTLMv2 hashes was found on the Kali attacker machine in the following path:

```
/opt/intern-challenges/ntlm-hashes.txt
```

Your job is to identify the hash type, crack the password, and document any credentials recovered.

### Objective

* Identify the type of hash in the file
* Use a password cracking tool to recover plaintext credentials
* Validate the format and integrity of the hash prior to cracking

### Tools You May Use

* `hashid` or `hash-identifier`
* `john` with `rockyou.txt`
* Optional: `hashcat` if installed

### What to Submit

In your `solution.md`, provide:

* The type of hash identified
* Cracked username and password pair(s)
* Time it took to crack
* A short note on cracking strategy (e.g., rules used, wordlist)

### Bonus

* Try using the cracked credentials to log into one of the lab Windows endpoints via RDP or SMB (do not perform privilege escalation yet)
* Document whether the credentials worked, and if not, any error observed

### Hints

* The file contains NTLMv2 challenge-response hash pairs captured via Responder
* `john` requires hashes to be in proper NTLMv2 format (`USERNAME::DOMAIN:...`)
* You may use `sqlite3` to extract hashes from Responder's `.db` file if needed

Refer to **Step 1 in Module 1** of the Intermediate Threat Detection & IR Learning Path for an example of extracting and cracking captured hashes.
