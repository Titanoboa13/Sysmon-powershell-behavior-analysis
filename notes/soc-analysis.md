# SOC Analysis – PowerShell Execution Behavior

This project analyzes different PowerShell execution techniques observed via Sysmon Event ID 1.

## Scenarios Analyzed

### 1. Plaintext PowerShell Execution
PowerShell executed with a readable command line argument. This behavior is commonly observed during legitimate administrative activity.

### 2. Nested PowerShell Execution
PowerShell spawning another PowerShell process. This behavior may indicate script-based execution or automation and requires context-based analysis.

### 3. Encoded PowerShell Execution
PowerShell executed using the -EncodedCommand parameter. While the decoded command was benign, this technique is commonly associated with defense evasion due to reduced log visibility.
