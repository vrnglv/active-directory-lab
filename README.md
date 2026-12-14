# Active Directory Attack & Defense Lab

A home lab where I built a small Active Directory domain, attacked it with common
Kerberos techniques, then fixed and re-tested each weakness. Built on Oracle VirtualBox.

> Status: ✅ Phases 1–6 complete (build → help desk → attacks → fixes → bloodhound) (More Soon)

## What this shows
- Building and administering Active Directory (the help desk / sysadmin side)
- Attacking it: user enumeration, Kerberoasting, AS-REP roasting
- Defending it: fixing each weakness and proving the fix works

Most labs only show the attack. This one shows the fix and verification too.

## Lab setup

| VM | OS | IP | Role |
|----|----|----|------|
| DC01 | Windows Server (eval) | 10.10.10.10 | Domain controller, DNS (`lab.local`) |
| CLIENT01 | Windows 11 Enterprise (eval) | 10.10.10.20 | Domain-joined client |
| Kali | Kali Linux | 10.10.10.30 | Attacker (not domain-joined) |
| Ubuntu Server | Ubuntu Linux | | Detection |

Network: VirtualBox NAT Network `NatNetwork`, `10.10.10.0/24`, DHCP off (static IPs).

```
        NatNetwork 10.10.10.0/24
   ┌──────────┬──────────┬──────────┐
   │  DC01    │ CLIENT01 │   Kali   │
   │  .10     │   .20    │   .30    │
   │ DNS/AD   │  client  │ attacker │
   └──────────┴──────────┴──────────┘
```

## Documentation
1. [01 – Setup: network, DC, client](01-etup.md)
2. [02 – Users, groups, GPOs, help desk](02helpdesk.md)
3. [03 – Kali setup](03kali-setup.md)
4. [04 – Attacks: Kerberoasting & AS-REP roasting](04attacks.md)
5. [05 – Fixes and verification](05fixes.md)
6. [06 - Bloodhound](06bloodhound.md)

## Attacks demonstrated
| Attack | Target | Result | Fix |
|--------|--------|--------|-----|
| User enumeration (Kerbrute) | domain | Found valid users | n/a |
| Kerberoasting | svc-sql (SPN) | Cracked weak password | Long password / gMSA |
| AS-REP roasting | svc-backup (no preauth) | Cracked weak password | Re-enable preauth |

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
-  User enumeration with Kerbrute
-  Damage control for Kerberoasting and AS-REP
-  Bloodhound graphs
  
- 
