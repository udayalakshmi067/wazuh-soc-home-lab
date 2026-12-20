# SSH Brute-Force Investigation Report

## 1. Incident Overview

| Field | Details |
|---|---|
| Incident Type | Suspicious SSH Authentication Activity |
| Category | Brute-Force Attempt |
| SIEM Platform | Wazuh |
| Monitored System | Ubuntu Linux |
| Testing System | Kali Linux |
| Environment | Controlled Home Lab |
| Investigation Type | Security Event Investigation |
| Status | Lab investigation completed |

## 2. Executive Summary

This investigation focused on examining repeated SSH authentication failures in a controlled cybersecurity home lab.

Kali Linux and Ubuntu Linux were used to explore SSH authentication activity, while Wazuh SIEM was used to monitor and investigate the available security events.

The investigation involved reviewing authentication-related logs, examining alert timestamps, checking rule information and understanding how repeated login failures may indicate suspicious activity.

## 3. Investigation Objectives

- Examine SSH authentication failure events.
- Understand brute-force detection concepts.
- Monitor security events using Wazuh.
- Review alert details and timestamps.
- Identify relevant event information.
- Document investigation findings.

## 4. Lab Environment

| Component | Description |
|---|---|
| Ubuntu Linux | Target system being monitored |
| Kali Linux | Controlled testing system |
| Wazuh Agent | Collects endpoint security events |
| Wazuh Manager | Processes events and evaluates detection rules |
| Wazuh Dashboard | Displays security alerts and event details |

## 5. Investigation Methodology

### Step 1: Reviewed the Lab
