# 01 – Setup: Network and Domain Controller

## Environment
- Host: MYPC – i7 4770, 16GB RAM
- Hypervisor: Oracle VirtualBox
- VMs:
  | Name     | OS                          | IP           | RAM  |
  |----------|-----------------------------|--------------|------|
  | DC01     | Windows Server (eval)       | 10.10.10.10  | 4 GB |
  | CLIENT01 | Windows 11 Enterprise (eval)| 10.10.10.20  | 4 GB |
  | Kali     | Kali Linux                  | 10.10.10.30  | 3 GB |
  | Ubuntu Server | Ubuntu Server    | 10.10.10.40 | 4 GB |
  

## Network
- VirtualBox NAT Network `NatNetwork`, prefix `10.10.10.0/24`
- DHCP disabled – all VMs use static IPs
- Gateway: `10.10.10.1`

## DC01 build
1. Created VM (4 GB RAM, 2 CPU, 60 GB disk), unattended install disabled
2. Installed Windows Server Standard Evaluation (Desktop Experience), custom install
3. Installed Guest Additions
4. Renamed to DC01, set static IP 10.10.10.10, DNS 127.0.0.1
5. Installed AD DS role
6. Promoted to domain controller – new forest `lab.local`
7. Verified AD DS and DNS running, internet working
8. Took snapshot "DC clean"
   
   ![VBDC01 Details](images/scrdc1.png)

![Deployment config](images/1.png)
![Prerequisite check](images/6.png)

## Issues and fixes
| Issue | Cause | Fix |
|-------|-------|-----|
| VirtualBox rejected `10.10.10.10/24` as prefix | Entered a host address, not a network address | Used `10.10.10.0/24` |
| IPv4 unchecked on the adapter | Im stupid | Enabled IPv4, set static IP |
| Promote option not showing | Role install hadn't finished/started | 
| VM failed to boot ("missing operating system") | Missed the "press any key to boot from CD" prompt | Reset VM and pressed a key at boot |
| Setup asked for a network/driver | DHCP disabled, so no network during setup | Ran it without driver |


## What I learned
- Microsoft's best-practice tool prefers the DC's own IP (10.10.10.10) over 127.0.0.1,
  why the prefix ends in .0, and the fact i have to check what im writing :) 

  ## CLIENT01 build
1. Created VM (4 GB RAM, 2 CPU, 64 GB disk, Windows 11 profile with TPM/Secure Boot), unattended install disabled
2. Installed Windows 11 Enterprise Evaluation with a local account
3. Installed Guest Additions
4. Renamed to CLIENT01
5. Set static IP 10.10.10.20, gateway 10.10.10.1, DNS 10.10.10.10 (DC01)
6. Verified DNS with `nslookup lab.local` → 10.10.10.10
7. Joined the domain `lab.local` using LAB\Administrator
8. Logged in as LAB\Administrator to confirm the join
9. Verified CLIENT01 appears in Active Directory Users and Computers on DC01
10. Took snapshot "Client joined"

![nslookup result](images/nslookuplablocal.png)
![CLIENT01 in ADUC](images/cclient01connected.png)
