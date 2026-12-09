# Home SOC Lab: Wazuh + Splunk

A virtual Security Operations Centre lab I built in VMware to practise what a SOC analyst does every shift: collect logs, write detections, run attacks against my own machines, triage the alerts, and write up incidents.

> **Status:** All configs, detection rules and searches are in this repo. Screenshots and incident reports are in [`screenshots/`](screenshots/) and [`incident-reports/`](incident-reports/).

## Architecture

```mermaid
flowchart LR
    subgraph VMware["VMware host-only network 192.168.56.0/24"]
        K["Kali Linux<br/>attacker<br/>192.168.56.20"]
        U["Ubuntu Server<br/>victim + Wazuh agent<br/>192.168.56.30"]
        W["Windows 10<br/>victim + Wazuh agent + Sysmon<br/>192.168.56.40"]
        WZ["Wazuh manager + dashboard<br/>192.168.56.10"]
        S["Splunk Enterprise (free)<br/>192.168.56.11"]
    end
    K -- "Nmap, SSH brute force, RDP brute force" --> U
    K -- "attacks" --> W
    U -- "agent: auth.log, syslog" --> WZ
    W -- "agent: Security + Sysmon events" --> WZ
    U -- "Universal Forwarder" --> S
    W -- "Universal Forwarder" --> S
```

| Machine | Role | Key software |
| --- | --- | --- |
| Wazuh server (Ubuntu) | SIEM / XDR: alerting, rules, file integrity monitoring | Wazuh 4.x all-in-one |
| Splunk server (Ubuntu) | Log search, hunting, dashboards | Splunk Enterprise free licence |
| Ubuntu Server | Linux victim | OpenSSH, Wazuh agent, Splunk Universal Forwarder |
| Windows 10 | Windows victim | Sysmon (SwiftOnSecurity config), Wazuh agent, Splunk UF |
| Kali Linux | Attacker | Nmap, Hydra, John the Ripper |

All machines sit on an isolated host-only network, with no route to my home network or the internet during attacks.

## What's in this repo

| Path | Contents |
| --- | --- |
| [`docs/setup.md`](docs/setup.md) | Build steps for each machine |
| [`docs/attack-playbook.md`](docs/attack-playbook.md) | The attacks I run, each mapped to MITRE ATT&CK and to the rule that should catch it |
| [`wazuh/local_rules.xml`](wazuh/local_rules.xml) | Custom Wazuh detection rules |
| [`wazuh/agent-ossec.conf`](wazuh/agent-ossec.conf) | Agent config snippets: Sysmon channel, file integrity monitoring |
| [`splunk/searches.md`](splunk/searches.md) | SPL hunting searches |
| [`splunk/inputs.conf`](splunk/inputs.conf) | Universal Forwarder inputs |
| [`incident-reports/`](incident-reports/) | Write-ups of investigations, in the format I'd hand to a SOC lead |
| [`screenshots/`](screenshots/) | Evidence: alerts firing, searches, dashboards |

## Detection coverage

| Attack (from Kali) | ATT&CK | Caught by |
| --- | --- | --- |
| Nmap service scan | T1046 Network Service Discovery | Splunk search: many ports from one source |
| SSH brute force with Hydra | T1110.001 Password Guessing | Wazuh rule 100100, Splunk search |
| SSH login after brute force | T1110 + T1078 Valid Accounts | Wazuh rule 100101 (level 14) |
| RDP / SMB brute force on Windows | T1110.001 | Wazuh rule 100110 (Event ID 4625) |
| New local admin created | T1136.001 + T1098 | Wazuh rule 100120 (Event ID 4732) |
| Encoded PowerShell | T1059.001 | Wazuh rule 100130 (Sysmon Event ID 1) |
| Offline hash cracking with John the Ripper after reading `/etc/shadow` | T1003.008 + T1110.002 | Wazuh FIM on `/etc/shadow`, rule 100140 |

## What I learned

- Default rules are noisy. The value is in correlation: a success *after* failures matters much more than the failures themselves.
- Sysmon fills the gaps in Windows logging. Without it you can't see the command lines of processes.
- Writing the incident report is where you find out whether you actually understood the attack.

## Related

- [LogHunt](https://github.com/chimdioriaku/loghunt): a Python tool I wrote that applies the same SSH detection logic to raw `auth.log` files

## License

MIT
