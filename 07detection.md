# 07 – Detection: Catching the Attacks in the Logs

After attacking the domain in `04attacks.md`, I set up logging on DC01 to catch those same attacks. This is the defender side — proving each attack leaves a trace you can find.

## Setup

**Sysmon** installed on DC01 with the SwiftOnSecurity config (the default config logs almost nothing useful):
```
.\Sysmon64.exe -accepteula -i sysmonconfig.xml
```
![Sysmon64](images/sysmoninstalled.png)
![Sysmon64](images/sysmon64running.png)

**Audit policy** turned on in the **Default Domain Controllers Policy** (Advanced Audit Policy → Account Logon):
- Audit Kerberos Authentication Service → logs Event 4768
- Audit Kerberos Service Ticket Operations → logs Event 4769

Then `gpupdate /force`, and checked it stuck with `auditpol /get /category:"Account Logon"`.

![Audit policy set](images/audit-kerberos.png)
![Audit policy set](images/success-and-failure.png)

**Checked logging worked before attacking:** logged in as a lab user and confirmed a 4768 showed up. That way, if an attack showed no event later, I'd know it was a logging problem, not a failed attack.

---

## 1. Catching Kerberoasting
**Attack:** Kerberoasting (MITRE T1558.003) — **Event 4769**

Ran the Kerberoast again from Kali:
```
impacket-GetUserSPNs -request -dc-ip 10.10.10.10 lab.local/svc-backup:'<password>'
```

It shows up as **Event 4769** with:
- **Service Name:** svc-sql
- **Ticket Encryption Type:** 0x17 (RC4)

**Why that stands out:** Kerberoasting tools ask for RC4 tickets on purpose, because RC4 cracks faster. Normal tickets use AES (0x12). So a 4769 using RC4 against a service account is a red flag.

**What to alert on:** Event 4769 + encryption type 0x17 + a service account = probably Kerberoasting.

![Kerberoast 4769 event](images/event4769.png)

---

## 2. Catching AS-REP Roasting
**Attack:** AS-REP roasting (MITRE T1558.004) — **Event 4768**

I'd re-enabled preauth as the fix, so I turned it off again on svc-backup, ran the attack, then turned it back on:
```
impacket-GetNPUsers -dc-ip 10.10.10.10 lab.local/svc-backup -no-pass -request
```

It shows up as **Event 4768** with:
- **Account Name:** svc-backup
- **Pre-Authentication Type:** 0

**Why that stands out:** a normal login requests a ticket *with* preauth (type 2). AS-REP roasting only works on accounts with preauth off, so the request comes in as type 0.

**What to alert on:** Event 4768 + Pre-Auth Type 0 = AS-REP roasting.

![AS-REP 4768 event](images/event4768.png)
![AS-REP 4768 event](images/event4768asrep.png)

---

## Summary

| Attack | MITRE | Event ID | What gives it away |
|--------|-------|----------|--------------------|
| Kerberoasting | T1558.003 | 4769 | RC4 ticket (0x17) on a service account |
| AS-REP roasting | T1558.004 | 4768 | Pre-Auth Type 0 |

## Tools
Sysmon · Windows Audit Policy · Event Viewer · auditpol

## What I learned
- 0x17(RC4) - easiest to detect because Kerberoasting tools use/request it so the hash itself is crackable. 4769 + 0x17 = Classic Kerberoasting
- Pre-Auth Type 0 means no preauthentication, normal value is 2


