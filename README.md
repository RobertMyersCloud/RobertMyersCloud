# Robert J. Myers

**Microsoft IT support, systems administration and identity: Active Directory, Microsoft 365, Entra ID, Intune and Windows Server.**

In the Navy, alongside my primary role as Command Career Counselor, I led IT for an aviation squadron and a Navy Reserve center (2013–2018): Active Directory, Group Policy, account provisioning, and CAC/PKI for about 1,300–1,500 users. As Assistant Security Manager (2016–2021), I ran the security program day to day for 1,687 people across 42 active and reserve commands. Since then I've rebuilt those skills on my own hardware. I run a Proxmox hypervisor, a segmented VLAN network behind an edge firewall, a Windows Server domain, and a Microsoft Entra ID tenant. Every project here comes from that lab and is backed by evidence I collected myself.

### Support cases

These are controlled lab cases, written from the evidence collected during the test. They show the checks, fix and verification; no production ticket or end-user interaction is implied.

- **[Account lockout](https://github.com/RobertMyersCloud/ad-infrastructure-lab/tree/main/04-break-fix#break-1-account-lockout):** Event 4740 identified WS01 as the source; 4771 events showed five wrong-password attempts. After confirming retries had stopped, I unlocked the account and verified `LockedOut` and `badPwdCount` returned to their baseline values.
- **[GPO stopped applying](https://github.com/RobertMyersCloud/ad-infrastructure-lab/tree/main/04-break-fix#break-2-a-gpo-that-silently-stops-applying):** `gpupdate` reported success, but `gpresult` showed the policy filtered out. I restored the missing Apply permission, refreshed policy on WS01, and verified both `gpresult` and the registry settings.
- **[Intune device noncompliance](https://github.com/RobertMyersCloud/entra-identity-lab/blob/main/14-security-operations-iam-support/investigations/INV-03-pilot-laptop-went-noncompliant.md):** Per-setting results isolated an invalid password-policy value. I changed only that value, synced the pilot laptop, and verified the setting and overall device state became compliant.

### Start here

1. **[AD Infrastructure Lab](https://github.com/RobertMyersCloud/ad-infrastructure-lab)**: a Windows Server 2025 domain built from scratch, with Group Policy, Windows LAPS and three break-and-fix cases traced through the event logs
2. **[Entra Identity Lab](https://github.com/RobertMyersCloud/entra-identity-lab)**: Microsoft 365 tenant administration, including finding four standing Global Administrators and writing the plan to cut that to two break-glass accounts
3. **[Entra Access Governance](https://github.com/RobertMyersCloud/entra-access-governance)**: joiner-mover-leaver, access review, PIM activation and report-only Conditional Access, each shown up to where the evidence stops

---

## Systems Administration

### [AD Infrastructure Lab](https://github.com/RobertMyersCloud/ad-infrastructure-lab): Windows Server 2025 Active Directory

A new forest, `lab.internal`, built on my Proxmox host and recorded phase by phase. Each phase shows the command output, what went wrong, how I found the cause, and how I proved the fix.

- Promoted the first domain controller, then verified DNS, dcdiag, SYSVOL, the RID pool and the time source
- Traced an unexplained reboot during promotion to the license monitor, through the event log. The evaluation had never activated, because the server had no DNS server
- Found the domain controller running two hours off real time with nothing flagging it, and set it up as the domain's external time source
- Built the OUs, groups, users and a separate admin account with a PowerShell script that's safe to rerun. Fixed it after it reported "created" for 11 accounts a rejected password had left half-built
- Joined a Windows 11 workstation directly into its OU and set a CIS-aligned password and lockout policy. Before that, the domain never locked an account
- Deployed Windows LAPS: the local admin password rotates into AD, is stored encrypted, and only Domain Admins can read it. The event log shows AD written before the local account
- Traced a user lockout to its source machine and every attempt through events 4740 and 4771, after turning on the failure auditing the domain didn't have
- Diagnosed a GPO that silently stopped applying while everything reported success, down to its permissions
- Restored a deleted user, OU and GPO, each verified identical to a reading taken before the delete: same SIDs, group memberships, links and permissions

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

### [Entra Identity Lab](https://github.com/RobertMyersCloud/entra-identity-lab) — Microsoft 365 tenant build

A Microsoft 365 Business Premium tenant I built and administered: users, groups, roles, and group-based licensing; SSPR and authentication methods; Conditional Access; Intune enrollment and compliance; PIM; and an enterprise app with group-based assignment. Changes were exported with Microsoft Graph PowerShell before and after, so each one is backed by data. The repo separates what was tested from what was only configured or planned: Conditional Access ran report-only, PIM was set up as an eligible assignment, the access review never started, and hybrid sync is a written plan.

- Ran Conditional Access in report-only mode and confirmed from the sign-in logs that enforcing MFA would not have locked out the pilot users
- Found that a "50% sign-in failure rate" was really 7 failures: 43 of the 50 error codes were normal interrupt prompts
- Traced a noncompliant Intune device to one invalid compliance setting, fixed it, and confirmed the device went compliant
- Found four standing Global Administrators, one an external account holding 22 roles, and wrote the plan to cut that to two break-glass accounts

### [Entra Access Governance](https://github.com/RobertMyersCloud/entra-access-governance): four governance flows

Four flows carried out by hand in a second tenant, each walked through screenshot by screenshot and ending with where the evidence stops.

- A joiner-mover-leaver run: account created, access granted through a group, moved from Finance to HR, then disabled with sessions revoked
- A quarterly access review on a finance group, where I denied an inactive user with a written reason
- A PIM activation for Security Reader that required MFA, justification and approval, and went to pending approval
- Require-MFA and block-outside-US Conditional Access policies, run report-only and checked with What If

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

- GIAC Security Essentials (GSEC), GIAC Foundational Cybersecurity Technologies (GFACT)
- CompTIA Security+, Network+
- Microsoft Applied Skills: Get started with identities and access using Microsoft Entra
- Microsoft SC-900, AZ-900
- Fortinet Certified Associate in Cybersecurity, FortiGate 7.6 Operator
- ITIL 4 Foundation

**Next:** MD-102 Endpoint Administrator, then SC-300 Identity and Access Administrator

---

## Background

**U.S. Navy, 2001–2021**
- IT Department Lead, collateral duty (2013–2018): led IT for an aviation squadron and a Navy Reserve center, about 1,300–1,500 network users: Active Directory, Group Policy, CAC/PKI, and SIPRNet space access lists
- Assistant Security Manager, collateral duty (2016–2021): ran the security program day to day for 1,687 people across 42 active and reserve commands, including clearance actions, insider-threat reporting, and SIPR space access lists
- Command Career Counselor (2013–2021): led 58 unit career counselors supporting 1,600 Reserve Sailors, with 98% retention
- Supply chain and logistics (2001–2013): supply department head and supply LPO; traced transactions through supply-system records and investigated procurement and asset-accountability matters as the fraud, waste, and abuse point of contact

**After the Navy:** Federal Bureau of Prisons, then supply-chain management in aerospace production.

---

## Education

- **SANS Technology Institute**: B.S. Applied Cybersecurity, Cyber Defense (expected September 2027)
- **University of the Incarnate Word**: MBA
- **Colorado Technical University**: B.S. Accounting

---

[LinkedIn](https://linkedin.com/in/robertjmyers5)
