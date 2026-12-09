# SSH Brute Force Detection & Post-Compromise Activity Monitoring with Wazuh

## Project Overview

This project demonstrates an SSH brute-force attack simulation and post-compromise activity monitoring using Wazuh SIEM.

The objective was to simulate an attacker gaining SSH access to an Ubuntu machine, performing account manipulation, obtaining administrative privileges, and attempting to conceal the newly created account.

The defender perspective focuses on detecting and investigating these activities through Wazuh alerts and Linux authentication logs.

**Environment:** Isolated VirtualBox Home Lab

## Lab Architecture

| Machine | Role | Operating System |
|---|---|---|
| Kali Linux | Attacker | Kali Linux |
| Ubuntu Server | Target | Ubuntu |
| Wazuh | SIEM / Defender | Wazuh |

## Tools & Technologies

- Wazuh SIEM
- Kali Linux
- Ubuntu Server
- Hydra
- Nmap
- OpenSSH
- VirtualBox
- Linux system administration

## Attack Simulation

### Phase 1 – Reconnaissance

- Identified the target machine.
- Scanned available services using Nmap.
- Identified the SSH service running on port 22.

### Phase 2 – SSH Brute Force

![SSH Brute Force](screenshots/ssh-bruteforce.png)
![SSH Brute Force](screenshots/Password-found.png)

- Performed a controlled SSH brute-force simulation using Hydra.
- Limited concurrent tasks using `-t 1`.
- Successfully obtained SSH access using a controlled test account and password.

### Phase 3 – Initial Access Verification

- Connected to the Ubuntu target through SSH.
- Used `whoami` to verify the authenticated account.

### Phase 4 – Account Manipulation

![Account Manipulation](screenshots/attacker-id-created.png)

- Created a new Linux user.
- Assigned administrative privileges by adding the user to the `sudo` group.
- Modified the user's AccountsService configuration to classify it as a system account (`SystemAccount=true`) to hide it from startup screen.

![Modification](screenshots/attacker-hiding-the-account-with-making-it-system.png)

### Phase 5 – Post-Compromise Verification

- Verified the newly created account.
- Checked group membership and sudo privileges.
- Examined the account's classification and visibility through the graphical login environment.

## Defender Perspective – Wazuh SIEM

![Dashboard](screenshots/Wazuh-dashboard.png)

The defender perspective focuses on identifying and investigating the attacker's activities.

### Detection 1 – SSH Brute Force

![Failed Attempts](screenshots/authentication-attempts-failed.png)

- Observed repeated failed SSH authentication attempts.
- Investigated Wazuh security alerts.
- Examined the associated MITRE ATT&CK technique (T1110 – Brute Force).

### Detection 2 – Successful Authentication

![Succesful](screenshots/ssh-success-alert.png)

- Verified successful SSH authentication.
- Investigated the source IP and authentication events.

### Detection 3 – Account Creation

![Attacker Added](screenshots/useradd-attacker.png)

![Attacker Added2](screenshots/multiple-brute-force-attempts-in-short-period-followed-by-suspicious-account-creation.png)

- Monitored user account creation activity.
- Investigated alerts associated with the creation of a new Linux account.

### Detection 4 – Privilege Assignment

- Investigated changes in user group membership.

![Attacker Gained root](screenshots/attacker-gained-root-privilege.png)

- Verified sudo group assignment.
- Examined relevant system logs and Wazuh alerts.

![Attacker Executed Sudo](screenshots/attacker-executed-sudo.png)

### Detection 5 – Account Concealment Attempt

- Investigated modifications to the AccountsService user configuration.

![Attacker Hiding TheAccount](screenshots/attacker-hiding-the-account-with-making-it-system-on-WAZUH.png)
  
- Verified the `SystemAccount=true` setting.
- Examined whether the account was classified as a system account.

![Attacker Hid TheAccount](screenshots/attacker-hid-the-account-Wazuh.png)

- Examined whether the account is still existent in the system

![Attacker Check1](screenshots/attacker-on-passwd.png)

## Key Findings

- Wazuh provided visibility into SSH authentication attempts.
- Brute-force activity was observable through security alerts.
- Successful authentication could be investigated separately from failed attempts.
- Account creation and privilege assignment generated additional investigation opportunities.
- Post-compromise account manipulation demonstrated why monitoring Linux user management activities is important.

## Lessons Learned

- Understanding SSH authentication and its security mechanisms.
- Investigating Linux authentication logs.
- Monitoring suspicious account creation and privilege changes.
- Understanding the relationship between SIEM alerts and MITRE ATT&CK.
- Investigating attacker activity beyond initial access.

## Disclaimer

This project was conducted in an isolated, self-managed VirtualBox home lab for educational and defensive security research purposes.

All attack simulations were performed against systems owned and controlled by the author.
