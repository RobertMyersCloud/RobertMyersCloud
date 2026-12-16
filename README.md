# Robert J. Myers

**SOC analyst and security investigator: Splunk, Windows event logs, packet analysis and Active Directory.**

I work security alerts the way an investigator works a case: what happened, how do we know, and what do we do next.

In the Navy, as Assistant Security Manager (2016–2021), I managed the day-to-day security program for 1,687 people across 42 commands and investigated about eight computer-misuse cases from Windows event logs and browser history. I also led IT for two commands with about 1,300–1,500 users (2013–2018). Today I run my own Splunk server, Windows domain and segmented network on Proxmox, and every project here is backed by evidence I collected myself.

### Start here

1. **[SOC Lab](https://github.com/RobertMyersCloud/soc-lab)**: a Splunk investigation of 1.9 million events, with a SOC handoff, a timeline and the search behind every finding
2. **[PCAP Pattern Detector](https://github.com/RobertMyersCloud/pcap-pattern-detector)**: Python detectors for port scans, beaconing and DNS tunneling, tested against traffic built to evade them
3. **[AD Infrastructure Lab](https://github.com/RobertMyersCloud/ad-infrastructure-lab)**: a Windows Server 2025 domain, with an account lockout traced to its source through the event logs

---

## Detection and Investigation

### [SOC Lab](https://github.com/RobertMyersCloud/soc-lab): Splunk investigation of BOTSv3

I built a Splunk Enterprise server on Ubuntu and used it to investigate Splunk's Boss of the SOC v3 dataset: one day at a fictional company, 1.9 million events from 30 hosts.

- Found a public S3 bucket that let an anonymous outsider replace the website's code, followed it to the production web server that installed it, and rebuilt the timeline through containment and recovery
- Found a subdomain brute force: 114,913 DNS lookups in 8 minutes
- Ruled out three false leads, each checked against a second source
- Wrote a SOC handoff with the disposition, priority, next action and what the logs can't prove

### [PCAP Pattern Detector](https://github.com/RobertMyersCloud/pcap-pattern-detector): scan, beacon and DNS tunnel detection

- Caught all three attacks hidden in a 12-hour capture of my own workstation's traffic
- Traced all five beacon false alerts to legitimate scheduled services, then tuned them out with an allowlist
- Found and fixed two detection flaws by testing against evasive traffic
- Automated tests run on every push

### Packet and network analysis

- [Packet Analysis Lab](https://github.com/RobertMyersCloud/packet-analysis-lab): tcpdump and Wireshark analysis of normal and failed traffic
- [Cyber Defense Labs](https://github.com/RobertMyersCloud/cyber-defense-labs): SANS coursework rebuilt on my own lab with Zeek, Snort 3 and tshark

---

## Systems and Identity

Knowing how these systems work is what makes their logs readable.

- **[AD Infrastructure Lab](https://github.com/RobertMyersCloud/ad-infrastructure-lab)**: a Windows Server 2025 domain with Group Policy and Windows LAPS. Traced an [account lockout](https://github.com/RobertMyersCloud/ad-infrastructure-lab/tree/main/04-break-fix#break-1-account-lockout) through events 4740 and 4771, after turning on the failure auditing the domain didn't have
- **[Entra Identity Lab](https://github.com/RobertMyersCloud/entra-identity-lab)**: a Microsoft 365 tenant. Found four standing Global Administrators, and showed that a "50% sign-in failure rate" was really 7 failures
- **[Entra Access Governance](https://github.com/RobertMyersCloud/entra-access-governance)**: joiner-mover-leaver, access review, PIM activation and report-only Conditional Access
- **[Prove-It](https://github.com/RobertMyersCloud/prove-it)**: VLAN segmentation, routing and firewall rules. A re-test found five gaps in my own design, and each fix is documented

---

## How I Work

**Question -> Evidence -> Second source -> Conclusion**

Facts, theories and unknowns stay apart. When a re-test shows I got something wrong, the fix goes into the same project. These are independent lab projects, separate from my employment, and anything identifying is sanitized before it's published.

---

## Certifications

- GIAC Security Essentials (GSEC)
- GIAC Foundational Cybersecurity Technologies (GFACT)
- CompTIA Security+ and Network+
- Microsoft Applied Skills: Get started with identities and access using Microsoft Entra

**In progress:** GIAC Certified Incident Handler (GCIH), expected January 2027

---

## Background

**U.S. Navy, 2001–2021**
- **Assistant Security Manager (2016–2021):** insider-threat reporting, about eight computer-misuse cases, 55+ investigations affecting clearance eligibility, and evidence transferred under documented chain of custody
- **IT Department Lead (2013–2018):** Active Directory, Group Policy and CAC/PKI for about 1,300–1,500 users
- **Command Career Counselor (2013–2021):** led 58 unit career counselors supporting 1,600 Sailors, with 98% retention
- **Supply and logistics (2001–2013):** documented and referred four fraud, waste and abuse matters

**After the Navy:** reviewed financial transactions and communications at the Federal Bureau of Prisons, then identified 16 aerospace suppliers with false, expired or unsupported certifications.

---

## Education

- **SANS Technology Institute**: B.S. Applied Cybersecurity, Cyber Defense (expected September 2027)
- **University of the Incarnate Word**: MBA
- **Colorado Technical University**: B.S. Accounting

---

[LinkedIn](https://linkedin.com/in/robertjmyers5)
