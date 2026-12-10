Active Directory Attack & Defense Lab

A home lab where I built a small Active Directory domain, attacked it with common Kerberos techniques, then fixed and re-tested each weakness. Built on VirtualBox.

Status: ✅ Phases 1–5 complete (build → help desk → attacks → fixes) (More coming soon)

What this shows
Building and administering Active Directory (the help desk / sysadmin side)
Attacking it: user enumeration, Kerberoasting, AS-REP roasting
Defending it: fixing each weakness and proving the fix works

Most labs only show the attack. This one shows the fix and verification too.

Lab setup
VM	OS	IP	Role
DC01	Windows Server (eval)	10.10.10.10	Domain controller, DNS (lab.local)
CLIENT01	Windows 11 Enterprise (eval)	10.10.10.20	Domain-joined client
Kali	Kali Linux	10.10.10.30	Attacker (not domain-joined)

Network: VirtualBox NAT Network NatNetwork, 10.10.10.0/24, DHCP off (static IPs).

``
        NatNetwork 10.10.10.0/24
   ┌──────────┬──────────┬──────────┐
   │  DC01    │ CLIENT01 │   Kali   │
   │  .10     │   .20    │   .30    │
   │ DNS/AD   │  client  │ attacker │
   └──────────┴──────────┴──────────┘
``
Documentation
01 – Setup: network, DC, client
02 – Users, groups, GPOs, help desk
03 – Kali setup
04 – Attacks: Kerberoasting & AS-REP roasting
05 – Fixes and verification
Attacks demonstrated
Attack	Target	Result	Fix
User enumeration (Kerbrute)	domain	Found valid users	n/a
Kerberoasting	svc-sql (SPN)	Cracked weak password	Long password / gMSA
AS-REP roasting	svc-backup (no preauth)	Cracked weak password	Re-enable preauth
Tools

VirtualBox · Windows Server · Active Directory · Group Policy · Kali Linux · Kerbrute · Impacket (GetUserSPNs, GetNPUsers) · hashcat
What I learned

- How to build an Active Directory
- Windows Server basics
- Basic Kali attacks
- Kerberos details
- How to use hashcat




















Thanks for reading to the end :)
