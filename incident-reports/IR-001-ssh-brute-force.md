# IR-001: SSH brute force followed by successful login and credential access

> Fill every `<...>` from your own run of the attack playbook (steps 1–5): real times, alert IDs, counts and screenshots. Delete this note when done.

| Field | Value |
| --- | --- |
| Severity | High |
| Status | Closed (lab exercise) |
| Affected host | ubuntu-victim (192.168.56.30) |
| Source | 192.168.56.20 (Kali, internal lab) |
| Detected by | Wazuh rule 100101 (level 14) |
| Analyst | Daniel Oriaku |
| Date | <YYYY-MM-DD> |

## Summary

An attacker on the internal network brute-forced SSH on ubuntu-victim and logged in as `labuser` after <N> failed attempts. They then used sudo to read `/etc/shadow`, copying password hashes for offline cracking. The account had a weak password and SSH allowed password authentication.

## Timeline (UTC)

| Time | Event | Source |
| --- | --- | --- |
| <hh:mm:ss> | Port scan of 192.168.56.30 begins | Splunk search 6 |
| <hh:mm:ss> | First failed SSH login for `labuser` | auth.log |
| <hh:mm:ss> | Wazuh rule 100100 fires (brute force) | Wazuh |
| <hh:mm:ss> | Successful SSH login as `labuser` | auth.log, Wazuh 100101 |
| <hh:mm:ss> | `sudo cat /etc/shadow` executed | auth.log (sudo), Wazuh FIM |
| <hh:mm:ss> | Session closed | auth.log |

## Evidence

- `screenshots/ir-001-wazuh-100101.png`: alert detail
- `screenshots/ir-001-splunk-search2.png`: failures vs. success for 192.168.56.20
- Relevant log lines:

```
<paste the key auth.log lines: last failure, Accepted password, sudo COMMAND=/usr/bin/cat /etc/shadow>
```

## MITRE ATT&CK

T1046 Network Service Discovery → T1110.001 Password Guessing → T1078 Valid Accounts → T1548.003 Sudo → T1003.008 /etc/passwd and /etc/shadow

## Impact

The attacker had interactive access as a sudo-capable user and obtained every local password hash. All local accounts on the host should be treated as compromised.

## Containment and eradication

1. Block the source IP at the host firewall: `sudo ufw deny from 192.168.56.20`
2. Kill the attacker's sessions and lock the account: `sudo pkill -u labuser`, `sudo passwd -l labuser`
3. Reset passwords for all local accounts
4. Check for persistence: `~/.ssh/authorized_keys`, crontabs, new users, systemd services

## Root cause and recommendations

| Finding | Recommendation |
| --- | --- |
| SSH password authentication enabled | Key-only auth: `PasswordAuthentication no` |
| Weak password on `labuser` | Enforce a password policy (`pam_pwquality`); MFA for SSH |
| No rate limiting | Fail2ban or `MaxAuthTries` + `ufw limit ssh` |
| Broad sudo rights | Least privilege: only the commands each user needs |
| Detection took <N> minutes | Lower rule 100100 to 5 attempts; add an active response to auto-block the source |

## Lessons learned

<2–3 sentences in your own words: what surprised you, what you'd tune>
