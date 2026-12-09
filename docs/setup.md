# Lab setup

Host: VMware Workstation / Player. All VMs use a **host-only** network adapter (`192.168.56.0/24`). The Wazuh and Splunk VMs get a temporary NAT adapter for installation only.

## 1. Wazuh server (Ubuntu Server 22.04, 4 vCPU, 8 GB RAM)

```bash
curl -sO https://packages.wazuh.com/4.x/wazuh-install.sh
sudo bash ./wazuh-install.sh -a          # all-in-one: indexer, manager, dashboard
# note the admin password printed at the end, then browse to https://192.168.56.10
```

Add custom rules: copy [`../wazuh/local_rules.xml`](../wazuh/local_rules.xml) to `/var/ossec/etc/rules/local_rules.xml`, test with `sudo /var/ossec/bin/wazuh-logtest`, then run `sudo systemctl restart wazuh-manager`.

## 2. Splunk server (Ubuntu Server 22.04, 2 vCPU, 4 GB RAM)

1. Install the Splunk Enterprise `.deb` (free licence) and start it with `sudo /opt/splunk/bin/splunk start --accept-license`.
2. Settings → Forwarding and receiving → enable receiving on port **9997**.
3. Create the indexes `linux` and `wineventlog`.
4. Install the *Splunk Add-on for Microsoft Windows* and the *Splunk Add-on for Sysmon* for field extraction.

## 3. Ubuntu victim

```bash
# Wazuh agent (command generated in the Wazuh dashboard → Agents → Deploy new agent)
sudo WAZUH_MANAGER='192.168.56.10' apt-get install ./wazuh-agent_*.deb
sudo systemctl enable --now wazuh-agent

# Splunk Universal Forwarder
sudo /opt/splunkforwarder/bin/splunk add forward-server 192.168.56.11:9997
# copy ../splunk/inputs.conf (Linux section) into /opt/splunkforwarder/etc/system/local/
sudo /opt/splunkforwarder/bin/splunk restart

# Lab-only weak settings (see attack-playbook.md)
sudo adduser labuser && sudo usermod -aG sudo labuser
sudo sed -i 's/^#\?PasswordAuthentication.*/PasswordAuthentication yes/' /etc/ssh/sshd_config && sudo systemctl restart ssh
sudo ufw enable && sudo ufw allow 22/tcp && sudo ufw logging on
```

## 4. Windows 10 victim

1. Install Sysmon with the SwiftOnSecurity config: `sysmon64.exe -accepteula -i sysmonconfig-export.xml`.
2. Install the Wazuh agent MSI pointing at `192.168.56.10`, and add the Windows section of [`../wazuh/agent-ossec.conf`](../wazuh/agent-ossec.conf).
3. Install the Splunk Universal Forwarder pointing at `192.168.56.11:9997`, with the Windows section of [`../splunk/inputs.conf`](../splunk/inputs.conf).
4. Enable auditing: `auditpol /set /subcategory:"Logon" /failure:enable /success:enable` and `auditpol /set /subcategory:"Security Group Management" /success:enable`.

## 5. Kali Linux attacker

Default install. Unzip the wordlist: `sudo gunzip /usr/share/wordlists/rockyou.txt.gz`.

## Snapshots

Take a clean snapshot of every VM before running the attack playbook, and roll back afterwards.
