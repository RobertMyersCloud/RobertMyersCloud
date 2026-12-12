# Robert J. Myers

**Systems administration and identity: Windows Server, Active Directory, Microsoft 365 / Entra ID, and Linux.**

I ran a command IT department in the Navy: Active Directory, account provisioning, and CAC/PKI for about 2,150 people, in a two-person shop. Later I ran the command's security program day to day: access and clearance actions for 1,687 people across 42 commands. Since then I've rebuilt those skills on my own hardware. I run a Proxmox hypervisor, a segmented VLAN network behind an edge firewall, a Windows Server domain, and a Microsoft Entra ID tenant. Every project here comes from that lab and is backed by evidence I collected myself.

---

## Systems Administration

### [AD Infrastructure Lab](https://github.com/RobertMyersCloud/ad-infrastructure-lab): Windows Server 2025 Active Directory

A new forest, `lab.internal`, built on my Proxmox host and recorded phase by phase. Each phase shows the command output, what went wrong, how I found the cause, and how I proved the fix.

- Promoted the first domain controller, then verified DNS, the DC locator records, dcdiag, SYSVOL, the RID pool and the time source
- Traced an unexplained reboot during promotion to the license monitor, through the event log. The evaluation had never activated, because the server had no DNS server
- Found the domain controller running two hours off real time with nothing flagging it, and set it up as the domain's external time source
- Built the OUs, groups, users and a separate admin account with a PowerShell script that's safe to rerun. Fixed it after it reported "created" for 11 accounts a rejected password had left half-built

### [Prove-It](https://github.com/RobertMyersCloud/prove-it) — network and server infrastructure

The network my lab runs on, built and tested in steps: Ethernet and ARP, routing, NAT, VLAN segmentation with inter-VLAN ACLs, and a protected enclave with router and host firewall rules.

- Designed a VLAN layout on a TP-Link ER605 and managed switch, with ACLs verified on the wire
- Hardened a Fedora host with firewalld, closed listening services it didn't need, and patched it through a controlled maintenance window
- A re-test found five gaps in my own design; each fix is documented with before and after evidence

### [SOC Lab](https://github.com/RobertMyersCloud/soc-lab) — Linux server build and Splunk

Built an Ubuntu Server VM on Proxmox, installed and configured Splunk Enterprise, and segmented it so the lab reaches the internet but not my household network. Then used it to work through 1.9 million events from Splunk's Boss of the SOC v3 dataset.

- Traced 9,212 "missing" Sysmon events to a renamed sourcetype, which was a data-onboarding problem rather than a security one
- Every finding is backed by the search that produced it

---

## Identity and Access (Microsoft Entra ID)

### [Entra Identity Lab](https://github.com/RobertMyersCloud/entra-identity-lab) — Microsoft 365 tenant, end to end

A Microsoft 365 Business Premium tenant I built and administered: users, groups, roles, and licensing; SSPR and authentication methods; Conditional Access; Intune enrollment and compliance; PIM; access reviews; enterprise apps and SSO; and hybrid sync planning. Changes were exported with Microsoft Graph PowerShell before and after, so each one is backed by data.

- Ran Conditional Access in report-only mode and confirmed from the sign-in logs that enforcing MFA would not have locked out the pilot users
- Found that a "50% sign-in failure rate" was really 7 failures: 43 of the 50 error codes were normal interrupt prompts
- Traced a noncompliant Intune device to one invalid compliance setting, fixed it, and confirmed the device went compliant
- Found four standing Global Administrators, one an external account holding 22 roles, and wrote the plan to cut that to two break-glass accounts

### [Entra Access Governance](https://github.com/RobertMyersCloud/entra-access-governance): governance flows, start to finish

Four flows carried out by hand in a second tenant, each walked through screenshot by screenshot and ending with where the evidence stops.

- A joiner-mover-leaver run: account created, access granted through a group, moved from Finance to HR, then disabled with sessions revoked
- A quarterly access review on a finance group, where I denied an inactive user with a written reason
- A PIM activation for Security Reader that required MFA, justification and approval, and went to pending approval

---

## Security Work

My SANS degree is in cyber defense, and that work stays here because it makes me a better administrator.

- [PCAP Pattern Detector](https://github.com/RobertMyersCloud/pcap-pattern-detector): Python detectors for port scans, beaconing, and DNS tunneling, with automated tests on every push
- [Cyber Defense Labs](https://github.com/RobertMyersCloud/cyber-defense-labs): SANS coursework rebuilt on my own lab (Zeek, Snort 3, tshark)
- [Packet Analysis Lab](https://github.com/RobertMyersCloud/packet-analysis-lab): tcpdump and Wireshark analysis of normal and failed traffic

---

## How I Work

**Baseline -> Change -> Verify -> Document**

I record the state before a change, make it, then prove it worked. When a re-test shows I got something wrong, the fix goes into the same project. Tenant names, account names, and anything identifying are sanitized before they're published.

---

## Certifications

- Microsoft Applied Skills: Secure identities and access with Microsoft Entra ID
- Microsoft SC-900, AZ-900
- CompTIA Security+, Network+
- GIAC Security Essentials (GSEC), GIAC Foundational Cybersecurity Technologies (GFACT)
- ITIL 4 Foundation

**Next:** MD-102 Endpoint Administrator, then SC-300 Identity and Access Administrator

---

## Background

**U.S. Navy, 2001-2021**
- Command IT department lead: Active Directory, account provisioning, CAC/PKI for about 2,150 people
- Assistant Security Manager: ran the security program day to day for 1,687 people across 42 commands, including access and clearance actions and insider-threat reporting
- Supply and finance: traced transactions through supply-system records to recover funds and support fraud, waste, and abuse cases
- Led teams of up to 78 people and held accountability for more than 25,000 assets

**After the Navy:** Federal Bureau of Prisons, then supply-chain management in aerospace production.

---

## Education

- **SANS Technology Institute**: B.S. Applied Cybersecurity, Cyber Defense (expected September 2027)
- **University of the Incarnate Word**: MBA
- **Colorado Technical University**: B.S. Accounting

---

[LinkedIn](https://linkedin.com/in/robertjmyers5)
