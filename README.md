# Sysmon PowerShell Behavior Analysis

This project demonstrates how different PowerShell execution techniques appear in Sysmon Event ID 1 logs.

## Objectives
- Observe PowerShell execution behavior
- Compare plaintext, nested, and encoded commands
- Understand SOC-relevant detection signals

## Tools Used
- Windows 11
- Sysmon
- Event Viewer

## Key Takeaways
PowerShell execution context such as parent process, integrity level, and command encoding significantly affects detection and triage decisions in a SOC environment.
