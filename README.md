# Metasploitable 2 Lab Portfolio

Personal cybersecurity lab notes and assessment reports from a controlled Metasploitable 2 environment. The portfolio covers security fundamentals, impact assessment, reporting, and system hardening.

## Selected reports

- [Lab 10: Final assessment and defensive strategy](./Lab%2010%20%E2%80%93%20Final%20Assessment%2C%20Defensive%20Strategy%20%26%20Executive%20Summary/README.md#defensive-strategy--recommendations) — consolidates findings from earlier labs and groups recommendations into immediate, short-term, and long-term actions.
- [Lab 08: Reporting and system hardening](./Lab%2008%20%E2%80%93%20Reporting%20%26%20System%20Hardening/README.md#mitigation--hardening-recommendations) — documents root causes, business impact, and hardening recommendations.

## Example finding: Unnecessary privileged permissions

**Observation.** The lab assessment identified nonessential Linux programs with the set-user-ID (SUID) permission. SUID can be legitimate; the finding is about permissions that are not required, not the presence of SUID itself.

**Evidence and impact.** [Lab 08 records the permission issue](./Lab%2008%20%E2%80%93%20Reporting%20%26%20System%20Hardening/README.md#findings-overview). Lab 10 records root-level access as the outcome of the overall assessment. That outcome establishes the impact within the lab; it does not mean every flagged program independently grants root access.

**Remediation priority.** Address this early: unnecessary privileged execution can turn a local account issue into a host-wide compromise. Review the flagged files against an approved baseline and remove elevated permissions only where they are not needed. Keep and document legitimate exceptions.

**Proposed verification (not run).** Compare privileged file permissions before and after remediation. Confirm the unnecessary entries are gone and that expected workflows still work for a standard account.

## Lab environment

- Workstation: Kali Linux
- Lab VM: Metasploitable 2
- Network: host-only / internal lab network

These are personal learning exercises conducted in a controlled lab, not assessments of production systems.

## Lab index

| Lab | Topic |
| --- | --- |
| 01 | Recon |
| 02 | FTP Anonymous |
| 03 | vsftpd 2.3.4 Backdoor |
| 04 | Samba Usermap |
| 05 | Linux Privilege Escalation |
| 06 | Linux Persistence & Misconfiguration Abuse |
| 07 | Post-Exploitation & Lateral Movement |
| 08 | Reporting & System Hardening |
| 09 | Post-Exploitation Impact & Threat Modeling |
| 10 | Final Assessment, Defensive Strategy & Executive Summary |

The repository also contains a separate Metasploitable 2 assessment write-up.
