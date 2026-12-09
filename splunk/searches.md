# Splunk hunting searches

Indexes used in the lab: `linux` (Ubuntu auth logs) and `wineventlog` (Windows Security + Sysmon). See [`inputs.conf`](inputs.conf).

## 1. SSH brute force: failed logins per source IP

```spl
index=linux sourcetype=linux_secure "Failed password"
| rex "Failed password for (invalid user )?(?<user>\S+) from (?<src_ip>\S+)"
| bin _time span=2m
| stats count AS failures dc(user) AS users_tried values(user) AS users BY _time, src_ip
| where failures >= 8
| sort - failures
```

## 2. Successful SSH login after failures (the one that matters)

```spl
index=linux sourcetype=linux_secure ("Failed password" OR "Accepted")
| rex "(?<result>Failed|Accepted) \S+ for (invalid user )?(?<user>\S+) from (?<src_ip>\S+)"
| stats count(eval(result="Failed")) AS failures
        count(eval(result="Accepted")) AS successes
        values(user) AS users
        min(_time) AS first max(_time) AS last BY src_ip
| where failures >= 5 AND successes > 0
| convert ctime(first) ctime(last)
```

## 3. Windows failed logons (4625) by account and source

```spl
index=wineventlog EventCode=4625
| stats count BY Account_Name, Source_Network_Address, Logon_Type
| where count > 5
| sort - count
```

Logon type 3 = network (SMB), 10 = RemoteInteractive (RDP).

## 4. User added to a local admin group (4732)

```spl
index=wineventlog EventCode=4732
| table _time, host, Group_Name, Member_Name, Subject_Account_Name
```

## 5. Encoded PowerShell (Sysmon Event ID 1)

```spl
index=wineventlog source="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=1
  Image="*\\powershell.exe" CommandLine="* -e*"
| table _time, host, User, ParentImage, CommandLine
```

## 6. Port scan: one source hitting many ports

```spl
index=linux sourcetype=syslog "UFW BLOCK"
| rex "SRC=(?<src_ip>\S+).*DPT=(?<dest_port>\d+)"
| bin _time span=1m
| stats dc(dest_port) AS ports BY _time, src_ip
| where ports > 20
```

Requires UFW logging on the Ubuntu victim: `sudo ufw logging on`.

## Dashboard

The searches above are saved as panels in a dashboard called **SOC Lab Overview**. See [`../screenshots/`](../screenshots/).
