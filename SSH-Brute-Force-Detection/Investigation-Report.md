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

### Step 1: Reviewed the Lab Environment

- Checked the Wazuh Dashboard.
- Explored the monitored Ubuntu endpoint.
- Reviewed agent connectivity.
- Confirmed the lab was being used for controlled testing.

### Step 2: Examined SSH Authentication Activity

- Conducted controlled SSH authentication failure testing.
- Observed authentication-related activity on Ubuntu.
- Reviewed available event and log information.

### Step 3: Reviewed Wazuh Security Events

- Opened the Wazuh security events section.
- Explored SSH-related authentication events.
- Reviewed available alert information.
- Examined timestamps and event descriptions.

### Step 4: Investigated Event Details

Reviewed relevant fields where available:

- Timestamp.
- Agent name.
- Rule ID.
- Rule description.
- Alert severity.
- Source IP address.
- Username.
- Full authentication log.

### Step 5: Analyzed the Activity

Considered whether the authentication failures could indicate repeated credential-guessing activity.

The investigation focused on understanding the event context rather than assuming that every failed login represented a confirmed attack.

## 6. Indicators Examined

| Indicator | Investigation Purpose |
|---|---|
| Repeated login failures | Identify possible brute-force behavior |
| Source IP address | Understand the reported event source |
| Username | Identify the account involved |
| Timestamp | Understand when authentication failures occurred |
| Rule information | Understand the detection logic |
| Authentication logs | Examine the underlying event details |

*Actual IP addresses, usernames and rule IDs should be added only when confirmed from your lab evidence.*

## 7. Investigation Findings

During the lab exercise, I explored SSH authentication-related activity and Wazuh security monitoring features.

Key findings:

1. SSH authentication failures can be recorded in system authentication logs.
2. Wazuh can collect relevant endpoint security events through its agent.
3. Detection rules can identify authentication-related patterns.
4. Alert details provide useful information for investigation.
5. Timestamps and event details help analysts understand suspicious activity.

**Investigation note:** Record whether Wazuh generated a corresponding brute-force alert, or whether only authentication failure logs were observed. These are different outcomes.

## 8. Evidence and Screenshots

Add actual screenshots from your lab.

### Evidence 1: Wazuh Dashboard

![Wazuh Dashboard](Screenshots/Wazuh-Dashboard.png)

### Evidence 2: SSH Authentication Failure Event

![SSH Authentication Failure](Screenshots/SSH-Authentication-Failure.png)

### Evidence 3: Wazuh Alert Details

![Wazuh Alert Details](Screenshots/SSH-Brute-Force-Alert.png)

### Evidence 4: Event Timestamp and Log Information

![Event Details](Screenshots/SSH-Event-Details.png)

## 9. SOC Analyst Investigation Workflow

The following workflow summarizes the investigation approach:

1. Monitor security alerts.
2. Identify suspicious SSH authentication activity.
3. Review the associated event details.
4. Examine source and account information.
5. Correlate repeated events.
6. Assess whether the activity requires escalation.
7. Document findings and supporting evidence.

## 10. Recommended Security Measures

- Disable password-based SSH authentication where appropriate.
- Use SSH key-based authentication.
- Apply strong authentication policies.
- Restrict SSH access to authorized sources.
- Monitor repeated authentication failures.
- Use appropriate account lockout or rate-limiting controls.
- Review Wazuh alerts regularly.

## 11. SOC Analyst L1 Skills Demonstrated

- SSH authentication monitoring.
- Linux security log analysis.
- SIEM alert investigation.
- Brute-force detection concepts.
- Event timestamp analysis.
- Security event documentation.
- Basic incident investigation workflow.

## 12. Investigation Conclusion

This lab exercise provided practical experience in examining SSH authentication failures and exploring Wazuh SIEM for security monitoring.

It helped me understand how authentication logs, detection rules and security alerts support the identification and investigation of potential SSH brute-force activity.

**Final Status:** Controlled SSH authentication investigation completed; detection outcome should be recorded according to the actual Wazuh evidence.

**Environment:** Authorized personal cybersecurity home lab.

**Disclaimer:** All activities were performed in a controlled lab environment for educational purposes.
