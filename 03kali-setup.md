
# 03 – Kali Linux Setup
1. Imported the Kali VirtualBox image
2. Set 4 GB RAM, 2 CPU, network: NatNetwork
3. Changed the default password
4. Set static IP 10.10.10.30/24, gateway 10.10.10.1, DNS 10.10.10.10 (DC01)
5. Verified:
   - `nslookup lab.local` → 10.10.10.10
   - `ping google.com` → internet works through DC01's DNS
6. Updated with `sudo apt update && sudo apt full-upgrade -y`
7. Took snapshot "Kali clean"

Note: Kali is not joined to the domain – it plays an attacker on the
same network who has no domain access yet.

![Kali nslookup](images/kali-nslookup.png)
