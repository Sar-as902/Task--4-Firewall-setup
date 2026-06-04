# Task 4: Setup and Use a Firewall on Windows/Linux

## Objective
Configure and test basic firewall rules to allow or block traffic using Windows Defender Firewall.

## Steps Performed
1. **Listed current rules**: Opened `wf.msc` and checked Inbound Rules
2. **Blocked Port 23**: Created new inbound rule to block TCP port 23 Telnet
3. **Tested the rule**: Used `telnet localhost 23` - connection failed as expected
4. **Restored state**: Deleted the test rule to restore original configuration

## Key Concepts Learned
A firewall filters network traffic based on predefined rules. Inbound rules control incoming connections. Blocking port 23 prevents insecure Telnet access, improving security.

## Screenshots
### 1. Current Firewall Rules
![Current Rules](current-rules.png)

### 2. Connection Blocked Test  
![Test Blocked](test-blocked.png)

### 3. Rule Removed
![Rule Deleted](rule-deleted.png)

## Interview Prep
Answers to 8 questions documented in `commands.txt`

---
**Tools Used**: Windows Defender Firewall  
**Date**: 04-06-2026
