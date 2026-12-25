# Day 1: Internal Network Reconnaissance

## 1. Objective

Starting from the Kali VM (`192.168.1.2`), identify the live hosts in the Internal Workstation Zone (`192.168.3.0/24`) and document their IP addresses, hostnames, open ports and services.

## 2. Summary

- Four hosts responded: `192.168.3.1`, `.2`, `.3` and `.4`. Three had resolvable hostnames.
- `nmap` gave the most accurate results. `arp-scan` could not find a host that was confirmed to be alive, because the target is behind a router.
- Victim 1 (`192.168.3.2`) is the first host I would review. It has the most open ports (9) and exposes a web server and a database to another subnet.
- The scans were clearly visible in Security Onion.

## 3. Environment and scope

| Item | Value |
| --- | --- |
| Source | Kali, `192.168.1.2/24` |
| Target | `192.168.3.0/24` |
| Router on the Kali side | `192.168.1.1` |
| Dates | December 24 and 25, 2026 |

This was discovery only. I did not attempt to log in to or exploit any target.

## 4. Methodology

| Step | Question | Command |
| --- | --- | --- |
| 1 | Where am I, and how do I reach the target? | `ip addr show`, `ip route show` |
| 2 | Can traffic cross the router? | `ping -c 3 192.168.3.3` |
| 3 | Can ARP find a host behind the router? | `arp-scan 192.168.3.3` |
| 4 | Which hosts are alive? | `nmap -sn 192.168.3.0/24` |
| 5 | What are they called? | `nmap -sn` (reverse DNS), `nslookup 192.168.3.2`, `dig -x 192.168.3.2` |
| 6 | Which ports are open? | `nmap 192.168.3.0/24` |
| 7 | Which services are running? | `nmap -sV 192.168.3.1-4` |
| 8 | Was the activity visible to a defender? | Security Onion Hunt |

Commands, in the order of the steps above:

```bash
ip addr show
ip route show
ping -c 3 192.168.3.3
arp-scan 192.168.3.3
nmap -sn 192.168.3.0/24
nslookup 192.168.3.2
dig -x 192.168.3.2
nmap 192.168.3.0/24
nmap -sV 192.168.3.1-4
```

Options used:

- `-c 3`: send three pings, then stop
- `-sn`: discover live hosts without scanning ports
- `-sV`: identify the service and version behind each open port
- `-x`: perform a reverse DNS lookup (IP address to name)

## 5. Findings

### 5.1 Position and route

Kali has the address `192.168.1.2/24`. Only `192.168.1.0/24` is directly connected, so traffic to `192.168.3.0/24` goes through the default gateway, `192.168.1.1`.

![Kali address and route](images/01-kali-address-and-route.png)

### 5.2 Live hosts and hostnames

| IP address | Hostname (DNS) | Computer name (nmap -sV) | OS family (nmap -sV) |
| --- | --- | --- | --- |
| `192.168.3.1` | None returned | None returned | Linux |
| `192.168.3.2` | `victim01.threathunt.org` | `M4-VIC01-618767` | Windows |
| `192.168.3.3` | `linux-victim.threathunt.org` | None returned | Linux |
| `192.168.3.4` | `victim02.threathunt.org` | `M4-VIC02-618767` | Windows |

![Live hosts](images/04-nmap-live-hosts.png)

I confirmed the name of `192.168.3.2` with `nslookup` and `dig -x`. The DNS server that answered `dig` was `192.168.2.3`.

![nslookup result](images/05-nslookup-192.168.3.2.png)

![dig reverse lookup](images/05c-dig-x-192.168.3.2.png)

My first `dig` command returned `NXDOMAIN` because I left out `-x`, so it treated the IP address as a hostname.

### 5.3 Open ports and services

| Host | Port (TCP) | Service and version reported by nmap |
| --- | --- | --- |
| `192.168.3.1` | 22 | OpenSSH 5.5p1 Debian 6+squeeze8 |
| `192.168.3.2` | 22 | OpenSSH for_Windows_9.5 |
| `192.168.3.2` | 80, 443 | Apache httpd 2.4.58 (Win64), OpenSSL 3.1.3, PHP 8.2.12 |
| `192.168.3.2` | 135 | Microsoft Windows RPC |
| `192.168.3.2` | 139 | Microsoft Windows netbios-ssn |
| `192.168.3.2` | 445 | Microsoft Windows SMB (workgroup `THREATHUNT`) |
| `192.168.3.2` | 3306 | MariaDB 10.4.32 |
| `192.168.3.2` | 3389 | Remote Desktop (probable, not confirmed by nmap) |
| `192.168.3.2` | 5357 | Microsoft HTTPAPI httpd 2.0 |
| `192.168.3.3` | 22 | OpenSSH 8.9p1 Ubuntu |
| `192.168.3.3` | 80 | Apache httpd 2.4.52 (Ubuntu) |
| `192.168.3.3` | 111 | rpcbind |
| `192.168.3.3` | 3389 | xrdp |
| `192.168.3.3` | 5901 | VNC (protocol 3.8) |
| `192.168.3.3` | 6001 | X11 (access denied) |
| `192.168.3.4` | 22 | OpenSSH for_Windows_9.5 |
| `192.168.3.4` | 135 | Microsoft Windows RPC |
| `192.168.3.4` | 139 | Microsoft Windows netbios-ssn |
| `192.168.3.4` | 445 | Microsoft Windows SMB (workgroup `THREATHUNT`) |
| `192.168.3.4` | 3389 | Remote Desktop (probable, not confirmed by nmap) |
| `192.168.3.4` | 5357 | Microsoft HTTPAPI httpd 2.0 |

![Open ports](images/06-nmap-open-ports-subnet.png)

![Service versions](images/06b-nmap-service-versions.png)

## 6. Which tool was most accurate, and why?

| Tool | Protocol | Result in this lab |
| --- | --- | --- |
| `ping` | ICMP | Worked across the router, but I tested only one host |
| `arp-scan` | ARP | 0 responses from `192.168.3.3`, although that host answered ping |
| `nmap` | Several, including ICMP and TCP | Found 4 hosts, 3 hostnames, open ports and service versions |

**`nmap` was the most accurate.** ARP works only inside the local subnet, and routers do not forward ARP broadcasts. Kali and the target are in different subnets, so `arp-scan` could not see the target. `nmap` can use traffic that crosses the router. `netdiscover` also depends on ARP, so I would expect the same limit, but I did not test it.

![Ping result](images/02-ping-192.168.3.3.png)

![arp-scan result](images/03-arp-scan-192.168.3.3.png)

## 7. Visibility in Security Onion

I searched Security Onion Hunt for traffic from Kali over the last 24 hours:

```text
source.ip:192.168.1.2 | groupby destination.ip
source.ip:192.168.1.2 | groupby event.module event.dataset
```

| Destination | Log records |
| --- | --- |
| `192.168.3.2` | 2,220 |
| `192.168.3.4` | 2,142 |
| `192.168.3.3` | 2,124 |
| `192.168.3.1` | 2,051 |

Most records were Zeek connection logs (`zeek.conn`: 11,245). Suricata also recorded 129 alerts, which I did not investigate. Kali also contacted addresses where no host was found, such as `192.168.3.64`. One source contacting a whole subnet and many ports is a typical sign of a network scan.

![Destinations contacted by Kali](images/07-security-onion-scan-visible.png)

![Log types](images/07b-security-onion-log-types.png)

## 8. Security analysis

I would check **Victim 1** first. It has the most open ports (9), and it runs an Apache web server and a database. I would not expect that on a normal employee's computer.

Other things I noticed:

- I could reach the database port (3306) from Kali. Only the applications that use the database should be able to reach it.
- Port 80 uses HTTP, which is not encrypted. Someone watching the network could read that traffic.
- `192.168.3.1` reports a very old version of OpenSSH (5.5p1).
- I could reach remote access services (SSH, RDP and VNC) from the Attacker Zone.

This shows what is exposed. It does not prove that any of these services are vulnerable, because I did not test that.

## 9. Conclusion and lessons learned

I found four live hosts and documented their names, open ports and services. The main lessons were:

- Check the network path before choosing a tool. A tool that depends on ARP cannot see past a router.
- "No response" does not mean "no host". `arp-scan` returned nothing for a machine that was alive.
- Scanning is noisy. The same activity that gave me a map also left thousands of records for the defender.
