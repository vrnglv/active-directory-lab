# 06 – BloodHound: Mapping Attack Paths

BloodHound maps Active Directory relationships as a graph and finds paths an
attacker can follow to reach high-value targets like Domain Admin. It turns
"who can do what to whom" into something visual.

## Setup
- BloodHound Community Edition (CE) running on the Kali VM (web UI at
  `127.0.0.1:8080`), started with `bloodhound-start`.
- Data collected with `bloodhound-python` against DC01.

## Deliberate weakness added
On DC01, I gave a normal user (`ppalmer`) **Full Control (GenericAll)** over the
**Domain Admins** group. This simulates a common real-world misconfiguration
where a low-privileged account ends up with excessive rights.

![GenericAll permission set](images/bh-genericall-set.png)

## Collection
Collected from Kali as `svc-backup` – the account whose password I cracked
earlier via AS-REP roasting. This ties the attack chain together:

> AS-REP roast (no creds needed) → crack svc-backup's password →
> use it to run BloodHound → map the domain

```
bloodhound-python -d lab.local -u svc-backup -p '<password>' -ns 10.10.10.10 -c All --zip
```

Result: 13 users, 55 groups, 2 computers, etc. The `.zip` was uploaded into the
BloodHound CE web UI.

![Collection output](images/collection-output-bloodhoung.png)

Note: the first collection missed the GenericAll edge (ppalmer showed 0 outbound
object control). After confirming the permission was set on DC01 and
re-collecting, the edge appeared. Lesson: BloodHound only shows what the
collection captured – always verify the data reflects reality.

## The attack path
Using pathfinding (start: `ppalmer@lab.local`, destination: `Domain Admins`),
BloodHound drew the path:

**ppalmer → GenericAll → Domain Admins**

This means: an attacker who compromises ppalmer can add themselves (or anyone)
to Domain Admins and take over the entire domain.

![Attack path](images/domainadminsppalmer.png)
![GenericAll abuse detail](images/bh-abuse.png)

## Fix
On DC01, removed ppalmer's Full Control over the Domain Admins group
(Domain Admins → Properties → Security → remove ppalmer).

Verification: re-collected and confirmed the path no longer exists / ppalmer's
outbound object control returned to 0.

![Path removed](images/ppalmernofullcontrol.png)
![Path removed](images/ppalmerremoved.png)

## What I learned
- [In your own words: what BloodHound shows that manual checking misses]
- [What GenericAll over a group lets an attacker do]
- [Why collection must be verified – the 0-outbound-control lesson]
