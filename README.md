# Metasploitable 2 Lab Portfolio

I used Kali Linux and a Metasploitable 2 VM on an isolated network. These are my notes from the labs, plus two reports on what the findings meant and what I’d fix first.

## Start here

- [Lab 10: Final assessment and defensive strategy](./Lab%2010%20%E2%80%93%20Final%20Assessment%2C%20Defensive%20Strategy%20%26%20Executive%20Summary/README.md#defensive-strategy--recommendations): I pulled the findings together and split the fixes into what to do now and what can wait.
- [Lab 08: Reporting and system hardening](./Lab%2008%20%E2%80%93%20Reporting%20%26%20System%20Hardening/README.md#mitigation--hardening-recommendations): I looked at why the issues mattered and how to fix them.

## One finding from the lab: unnecessary SUID permissions

[Lab 08 records the permission issue](./Lab%2008%20%E2%80%93%20Reporting%20%26%20System%20Hardening/README.md#findings-overview). Some Linux programs had SUID permissions they didn’t need. The overall lab assessment reached root, but that doesn’t show that each of those programs could get there on its own.

I’d review those permissions early. Unnecessary elevated access can make a local account problem affect the whole machine. I’d check which programs actually need SUID, remove it where it isn’t needed, and test that a standard user can still do their normal work. That’s the follow-up I’d run; I haven’t verified a fix.

## Lab environment

- Workstation: Kali Linux
- Lab VM: Metasploitable 2
- Network: host-only / internal lab network

I didn’t test any production systems.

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
