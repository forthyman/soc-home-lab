# Phase 9 — Active Directory Lab

## Date
2026-08-14

## Infrastructure Built
- Windows Server 2022 — Domain Controller (DC01)
- IP: 192.168.56.10
- Domain: soc.local
- NetBIOS: SOC

## Domain Users Created
- jsmith (John Smith) — SOC-Users OU
- jdoe (Jane Doe) — SOC-Users OU
- Password: Password123!

## Windows 11 Domain Join
- Machine: WINTARGET
- Domain: soc.local
- Verified: SOC\jsmith login successful

## Attack Simulated
Tool: netexec
Command: netexec smb 192.168.56.102 -u administrator jsmith jdoe -p wrongpass1 wrongpass2 wrongpass3
MITRE ATT&CK: T1110.003 — Password Spraying

## Detection in Splunk
index=main sourcetype="WinEventLog:Security" EventCode=4625
- Account targeted: administrator
- Multiple attempts: 01:57:19, 01:57:21, 01:57:23
- Rapid succession = automated attack pattern

## Next Steps
- Install Splunk Forwarder on DC01
- Detect Kerberos attacks (EventCode 4768, 4771)
- Phase 10: CV and portfolio finalization
