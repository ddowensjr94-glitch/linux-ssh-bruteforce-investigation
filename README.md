# Linux SSH Brute-Force Log Investigation

## Project Overview
This project demonstrates how to investigate Linux authentication logs to identify suspicious SSH login activity and document remediation steps.

## Skills Practiced
- Linux command line
- Log analysis with grep and cat
- SSH authentication investigation
- Incident identification and remediation

## Investigation Findings
- Source IP: 203.0.113.50
- Failed SSH attempts: 4
- Targeted accounts: root (3), admin (1)
- Time range: 09:56:14 - 09:57:01
- Classification: Suspected SSH brute-force attack

## Remediation and Response
- Reviewed successful SSH logins to determine whether the attacker gained access.
- No successful login from the suspicious IP was identified.
- Recommended blocking 203.0.113.50 at the firewall.
- Firewall rule: iptables -A INPUT -s 203.0.113.50 -j DROP
- iSH kernel limitations prevented the firewall rule from being applied in the lab environment.

## Security Hardening Recommendations
- Disable direct SSH login for the root account.
- Use SSH key-based authentication instead of passwords.
- Use Fail2ban or similar protection to automatically block repeated failed login attempts.

## Conclusion
The investigation identified repeated failed SSH authentication attempts consistent with a brute-force attack.
Log analysis confirmed that the suspicious source IP did not successfully authenticate to the system.
The incident was documented, remediation was identified, and additional SSH hardening measures were recommended.
