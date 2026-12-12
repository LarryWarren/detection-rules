# Detection Rules

![Validate Sigma rules](https://github.com/LarryWarren/detection-rules/actions/workflows/validate.yml/badge.svg)

A library of threat detection rules written in Sigma, an open format that works across SIEM platforms. Each rule is mapped to a MITRE ATT&CK technique and documents what it detects and its known false positives.

## Rules

| Rule | ATT&CK technique | Log source |
| --- | --- | --- |
| Suspicious Encoded PowerShell Command | T1059.001 | Windows process creation |
| User Added to Local Administrators Group | T1098 | Windows process creation |
| Windows Event Log Cleared With Wevtutil | T1070.001 | Windows process creation |
| Volume Shadow Copies Deleted | T1490 | Windows process creation |
| Scheduled Task Created From Command Line | T1053.005 | Windows process creation |
| LSASS Memory Dump Attempt | T1003.001 | Windows process creation |
| New Windows Service Created With Sc | T1543.003 | Windows process creation |
| Office Application Launching a Command Shell | T1204.002 | Windows process creation |
| Remote Execution With PsExec | T1569.002 | Windows process creation |
| New Local User Account Created | T1136.001 | Windows Security event log |

## Coverage

Ten rules across six MITRE ATT&CK tactics: execution, persistence, defense evasion, credential access, lateral movement, and impact. Every rule is validated automatically with GitHub Actions on each change.

## About

Built by Larry Warren, an incident response and security operations professional.