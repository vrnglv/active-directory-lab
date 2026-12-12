# 05 – Fixes and Verification

For each attack in attacks.md, I fixed the weakness and re-ran the exact same attack to confirm it no longer works. "Attack still runs but the hash is useless" is the goal – you can't always stop the hash being requested, only make it uncrackable.

## 1. Kerberoasting fix (svc-sql)

Key point: you cannot stop a Kerberoast request. Any account with an SPN can be roasted by any domain user – that is how Kerberos works. The defence is to make the password impossible to crack.

Fix: set a long, random password on svc-sql (~30 characters). (Better option in production: a gMSA, where Windows manages and rotates a ~120-character password automatically.)

Note: length is what makes it strong, not leetspeak. Hashcat rules try 4→a, 0→o etc. automatically, so a short leetspeak word still cracks fast.

Verification: re-ran the same Kerbroast (new hash, because the password changed) and tried to crack it:

impacket-GetUserSPNs -request -dc-ip 10.10.10.10 lab.local/svc-backup:'<password>'
hashcat -m 13100 kerb_hash2.txt /usr/share/wordlists/rockyou.txt

Result: Status: Exhausted – the hash was still pulled, but the password was not cracked.

Kerberoast fixed - exhausted

![Kerberoast fixed - exhausted](images/hashcat2exhausted.png)

## 2. AS-REP Roasting fix (svc-backup)

Fix: on DC01, opened svc-backup → Account tab → unticked "Do not require Kerberos preauthentication". With preauth required, you can't request the AS-REP without proving you know the password first.

Verification: re-ran the same attack:

impacket-GetNPUsers -dc-ip 10.10.10.10 lab.local/svc-backup -no-pass -request

Result: failed with KDC_ERR_PREAUTH_REQUIRED – no hash returned.

AS-REP fixed - preauth required

![AS-REP fixed - preauth required](images/asrephashfailed.png)

## Summary

| Attack | Weakness | Fix | Verified by |
|--------|----------|-----|-------------|
| Kerberoasting | SPN account with weak password | Long random password / gMSA | Crack now exhausts |
| AS-REP roasting | Preauth disabled | Re-enable preauth | Attack returns preauth-required error |

## What I learned
- How you can't block Kerberoasting outright, only make the hash uncrackable
- Why password length beats complexity/leetspeak against offline cracking
- What a gMSA is and why it's better than a manual password
