# Remediation and Prevention

## 1. SSH Hardening

To reduce the risk of SSH brute-force attacks:

- Disable password-based authentication where possible.
- Prefer SSH public key authentication.
- Disable direct root login over SSH.
- Restrict SSH access to trusted IP addresses.
- Configure appropriate authentication attempt limits.

## 2. Account Security

Following suspicious account creation or privilege assignment:

- Investigate newly created user accounts.
- Review membership of privileged groups such as `sudo`.
- Remove unauthorized accounts.
- Revoke unauthorized administrative privileges.
- Review AccountsService configuration for suspicious modifications.

## 3. Monitoring and Detection

Use Wazuh to monitor:

- Repeated failed SSH authentication attempts.
- Successful SSH authentication following multiple failures.
- New user account creation.
- Changes to privileged group membership.
- Modifications to sensitive account configuration files.
- Suspicious sudo activity.

File Integrity Monitoring (FIM) can also be configured to monitor sensitive files such as:

- `/etc/passwd`
- `/etc/shadow`
- `/etc/group`
- `/etc/sudoers`
- `/var/lib/AccountsService/users/`

## 4. Incident Response

If suspicious activity is detected:

1. Identify the source IP address.
2. Review authentication logs and Wazuh alerts.
3. Identify unauthorized accounts.
4. Investigate privilege assignments.
5. Disable or remove compromised accounts after preserving relevant evidence.
6. Rotate potentially compromised credentials.
7. Review the system for additional persistence mechanisms.

## 5. Security Improvements

This lab demonstrates the importance of combining authentication monitoring, account management auditing, privilege monitoring, and file integrity monitoring.

A SIEM solution such as Wazuh provides centralized visibility into these activities and helps security analysts investigate suspicious behavior.