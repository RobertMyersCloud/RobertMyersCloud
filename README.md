# Robert J. Myers

Navy veteran moving into **security operations and incident response**, with digital forensics as the long-term direction.

I spent 20 years in the Navy, most of it in supply, finance, and logistics, including about four years (2012–2016) running a command IT department and five years as Command Security Manager. A lot of that work was investigative: tracing transactions through supply-system records to find money that had gone missing, working fraud, waste, and abuse cases, and handling security investigations and insider-threat reporting. I'm now building the technical side of that work in my own lab, and every project here is backed by evidence I collected myself.

---

## Selected Work

### [PCAP Pattern Detector](https://github.com/RobertMyersCloud/pcap-pattern-detector) — scan, beacon, and DNS tunneling detection in Python

Three detectors that read a packet capture and flag port scanning, beacon-like traffic, and data tunneled out through DNS queries. I tested each one on traffic from my lab, including traffic built to get past them, then scored all three against a 12-hour capture of my own workstation's traffic with three attacks hidden in it.

- All three attacks were caught. The scan and DNS detectors raised no false alerts.
- The beacon detector flagged five legitimate scheduled services. I traced each one to its source, allowlisted it, and confirmed the attack was still the only alert.
- Testing found a fast scan hidden by one later connection and retried SYNs counted as new connections, both fixed. It also showed that tshark's DNS query filter overcounted my tunnel by 26%, because each ICMP error carries a copy of the query.
- Automated tests run on every push. I proved the DNS tests by breaking the code on purpose four ways, and each break was caught.

### [SOC Lab](https://github.com/RobertMyersCloud/soc-lab) — Splunk build and investigation

Security operations work on a Splunk server I built and run myself, segmented so the lab reaches the internet but not my household network. The first investigation is Splunk's Boss of the SOC v3 dataset: 1.9 million events from one day at a fictional company.

- Two findings: a subdomain brute-force (114,913 DNS lookups in 8 minutes), and an S3 bucket made writable by anyone, after which an outsider replaced the website's code package and a new production server deployed it. I reconstructed the timeline through containment and recovery.
- Ruled out three false leads, and traced 9,212 "missing" Sysmon events to a renamed sourcetype.
- Every claim is backed by the search that produced it.

### [Cyber Defense Labs](https://github.com/RobertMyersCloud/cyber-defense-labs) — SANS coursework rebuilt on my own lab

Hands-on labs I build and run on my own lab while working through the SANS Technology Institute program: my own setup, my own traffic, and my own results, with no course material reproduced.

- Zeek and Snort 3 on my own traffic: broke down a DNS volume spike, wrote and tested my own Snort rules, and found and closed an LLMNR exposure on a Windows host.
- Packet triage with tshark: found traffic the logs never show, identified devices from MAC vendors without sending a packet, and worked out why three tools disagreed about the same checksums.

### [Prove-It](https://github.com/RobertMyersCloud/prove-it) — network foundations

You can't spot abnormal traffic until you know what normal looks like. This repository is where I prove I know normal, from Ethernet and ARP up through routing, NAT, VLANs, and access control, all on a segmented lab range I built and tested.

- An isolated lab range behind a router trust boundary, with the egress policy tested
- Packet-level analysis of ARP, TCP/UDP, DNS, and HTTP/TLS
- Routing and path selection, including a test that showed my hypervisor was forwarding traffic it shouldn't, and the fix
- VLAN segmentation with inter-VLAN ACLs, verified on the wire
- A protected enclave with layered router and host firewall controls. A re-test found five gaps in my own design, and I documented each fix

Each project is one documented run. When a later test proves something wrong, the finding and the fix go into the same project.

### [Packet Analysis Lab](https://github.com/RobertMyersCloud/packet-analysis-lab) — traffic investigation

tcpdump and Wireshark analysis of normal traffic, failed connections, and controlled suspicious patterns: port enumeration and periodic beacon-like traffic. The focus is on what the packets actually support and where the evidence stops.

---

## How I Work

**Build -> Test -> Find what's wrong -> Fix -> Re-test -> Write it down**

Claims are limited to what the evidence shows. Raw captures and anything identifying stay off GitHub; screenshots are sanitized before they're published.

---

## Certifications

- GIAC Security Essentials (GSEC), GIAC Advisory Board
- GIAC Foundational Cybersecurity Technologies (GFACT)
- CompTIA Security+, CompTIA Network+
- Fortinet FortiGate 7.6 Operator, Fortinet Certified Associate Cybersecurity

**Next:** GIAC Certified Incident Handler (GCIH) through SANS SEC504

---

## Background

**U.S. Navy, 2001-2021**
- Command Security Manager: access and clearance actions, security investigations, insider-threat reporting
- Command IT department lead: Active Directory permissions, account provisioning, CAC/PKI
- Supply and finance: traced transactions through supply-system records to recover funds and support fraud, waste, and abuse cases
- Led teams of up to 78 people and held accountability for more than 25,000 assets

**After the Navy:** Federal Bureau of Prisons, then supply-chain management in aerospace production, where part of the job was vetting suppliers and catching false certification claims.

---

## Education

- **SANS Technology Institute** — B.S. Applied Cybersecurity, Cyber Defense (in progress)
- **University of the Incarnate Word** — MBA
- **Colorado Technical University** — B.S. Accounting

---

[LinkedIn](https://linkedin.com/in/robertjmyers5)
