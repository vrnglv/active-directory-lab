# Active Directory Attack & Defense Lab
![Windows Server](https://img.shields.io/badge/Windows_Server-0078D6?style=flat&logo=windows&logoColor=white)
![Active Directory](https://img.shields.io/badge/Active_Directory-0078D6?style=flat)
![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?style=flat&logo=kalilinux&logoColor=white)
![VirtualBox](https://img.shields.io/badge/VirtualBox-183A61?style=flat&logo=virtualbox&logoColor=white)
![Impacket](https://img.shields.io/badge/Impacket-3776AB?style=flat&logo=python&logoColor=white)
![hashcat](https://img.shields.io/badge/hashcat-760000?style=flat)
![BloodHound](https://img.shields.io/badge/BloodHound-1A1A1A?style=flat)
![Status](https://img.shields.io/badge/status-in_progress-yellow)

A home lab where I built a small Active Directory domain, attacked it with common
Kerberos techniques, then fixed and re-tested each weakness. Built on Oracle VirtualBox.

> Status: ✅ Phases 1–7 complete (build → help desk → attacks → fixes → bloodhound → detection/sysmon) (More Soon)

## What this shows
- Building and administering Active Directory (the help desk / sysadmin side)
- Attacking it: user enumeration, Kerberoasting, AS-REP roasting
- Defending: fixing each weakness and proving the fix works
- Detecting the Attack: Sysmon, catching Kerberoasting and AS-REP roasting

## Lab setup

| VM | OS | IP | Role |
|----|----|----|------|
| DC01 | Windows Server (eval) | 10.10.10.10 | Domain controller, DNS (`lab.local`) |
| CLIENT01 | Windows 11 Enterprise (eval) | 10.10.10.20 | Domain-joined client |
| Kali | Kali Linux | 10.10.10.30 | Attacker (not domain-joined) |
| Ubuntu Server | Ubuntu Linux |10.10.10.40 | Postponed| 

Network: VirtualBox NAT Network `NatNetwork`, `10.10.10.0/24`, DHCP off (static IPs).

```
        NatNetwork 10.10.10.0/24
   ┌──────────┬──────────┬──────────┐
   │  DC01    │ CLIENT01 │   Kali   │
   │  .10     │   .20    │   .30    │
   │ DNS/AD   │  client  │ attacker │
   └──────────┴──────────┴──────────┘
```

![Lab Network Diagram](images/lab-network.drawio.png)

## Documentation
1. [01 – Setup: network, DC, client](01-etup.md)
2. [02 – Users, groups, GPOs, help desk](02helpdesk.md)
3. [03 – Kali setup](03kali-setup.md)
4. [04 – Attacks: Kerberoasting & AS-REP roasting](04attacks.md)
5. [05 – Fixes and verification](05fixes.md)
6. [06 - Bloodhound](06bloodhound.md)
7. [07 - Detection](07detection.md)

## Attacks demonstrated
| Attack | ATT&CK ID | Target | Result | Fix |
|--------|-----------|--------|--------|-----|
| User enumeration (Kerbrute) | [T1087.002(maybe T1589.002)](https://attack.mitre.org/techniques/T1087/002/) | domain | Found valid users | n/a (monitor) |
| Kerberoasting | [T1558.003](https://attack.mitre.org/techniques/T1558/003/) | svc-sql (SPN) | Cracked weak password | Long password / gMSA |
| AS-REP roasting | [T1558.004](https://attack.mitre.org/techniques/T1558/004/) | svc-backup (no preauth) | Cracked weak password | Re-enable preauth |
| GenericAll → Domain Admins | [T1098(kinda)](https://attack.mitre.org/techniques/T1098/) | Domain Admins group | Path to domain takeover | Remove excess rights |



## Tools
VirtualBox · Windows Server · Active Directory · Group Policy · Kali Linux ·
Kerbrute · Impacket (GetUserSPNs, GetNPUsers) · hashcat

## What I learned
- Windows Server Basics
- OUs: LabUsers, LabGroups, LabComputers, ServiceAccounts, Disabled, Groups: IT, HR, Sales
- Mapping Common Drive (S:)
- Configuring Account Lockouts
- Disabling Accounts
- Proper Password Configuration
- Basics of how gpmc.msc works (only for policies)
- Same for dsa.msc - users, groups, computers — resets, unlocks, disabling accounts
- How to set up Kali Linux (on a basic level) on the same network
- nslookup, ping and sudo apt update/install
- Kerberoasting basics and what makes a server vulnerable to it
- AS-REP basics and what makes a server vulnerable to it
- grep (to an extent)
- Service Accounts and their basic functions
- User enumeration with Kerbrute
- Damage control for Kerberoasting and AS-REP
- Bloodhound graphs
- About shields.io and draw.io
