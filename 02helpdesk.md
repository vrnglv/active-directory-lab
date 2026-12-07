# 02 – Users, Groups, GPOs and Help Desk Tasks

## AD structure
- OUs: LabUsers, LabGroups, LabComputers, ServiceAccounts, Disabled
- Groups: IT, HR, Sales
- 7 users in LabUsers, each in a group
- CLIENT01 moved to LabComputers

![OU structure](images/ou-structure.png)

## Group Policy
| GPO | Linked to | What it does |
|-----|-----------|--------------|
| Default Domain Policy | lab.local | Min password length 11, lockout after 5 failed attempts for 15 min |
| Map Common Drive | LabUsers | Maps \\DC01\Common as S: |

Note: minimum length set to 11 to match existing lab passwords.
In production I'd use 12–14+.

## File share
- C:\Shares\Common on DC01, shared as `Common`
- Share permissions: Domain Users – Change, Read
- NTFS permissions: Domain Users – Modify

![S: drive mapped](images/s-drive.png)
![gpresult](images/gpresult.png)

## Help desk tasks
### Account lockout
Locked a user with 5 wrong passwords, unlocked via ADUC → Account tab.
![Locked out](images/lockout.png)
![Locked out](images/jhnunlockacc.png)


### Password reset
Reset password with "must change at next logon"; user was forced to set a new one.
![Password reset](images/jsilverhandpasschang.png)

### Leaver
Disabled the account and moved it to the Disabled OU; login was refused.
![Disabled account](images/accdisabled.png)

# Errors and Fixes – Users and GPOs

Problems I ran into while setting up users, groups, Group Policy and the help desk tasks.

---

### 1. Lab password shorter than the planned policy
- **Problem:** Used `LabUser2026` (11 characters) for the lab users; planned minimum length was 12.
- **Effect:** New users and password resets with that password would have been rejected.
- **Fix:** Set minimum password length to 11. In production I'd use 12–14+.

### 2. Couldn't find Default Domain Policy
- **Problem:** Default Domain Policy wasn't visible under lab.local in `gpmc.msc`.
- **Cause:** lab.local wasn't expanded under Domains.
- **Fix:** Clicked the arrow next to lab.local → right-click Default Domain Policy → Edit.

### 3. Password reset – wrong tool
- **Problem:** Looked for password reset in `gpmc.msc`.
- **Fix:** Password resets, unlocks and disabling accounts are done in `dsa.msc` (Active Directory Users and Computers). `gpmc.msc` is only for policies.

### 4. S: drive not mapping
- **Problem:** The Map Common Drive GPO applied to the user, but no S: drive appeared.
- **Troubleshooting:**
  1. Opened `\\DC01\Common` by hand → worked (share and network OK)
  2. Checked the account with `whoami` → `lab\johnny silverhand`, a lab user in the LabUsers OU (not Administrator)
  3. Ran `gpresult /r` → Map Common Drive listed under Applied Group Policy Objects (GPO OK)
  4. Opened the drive map settings in the GPO → **Location was empty**
- **Cause:** The Location field in the drive map was never filled in.
- **Fix:** Set Location to `\\DC01\Common`, ran `gpupdate /force`, signed out and back in. S: appeared.
- **Lesson:** Check each layer in order (network → share → GPO applied → GPO settings) instead of guessing.

Troubleshooting order: opened the share manually (worked) →
checked gpresult (GPO applied) → inspected GPO settings (found empty Location).

## What I learned
- why password policy must be in Default Domain Policy, not an OU
- share vs NTFS permissions – which one wins
- dsa.msc vs gpmc.msc
