# SSH Brute-Force Detection Using Wazuh SIEM

## 1. Overview

This project demonstrates a controlled SSH brute-force detection exercise using Wazuh SIEM.

The objective was to understand how repeated SSH authentication failures can generate security events and how Wazuh helps security analysts monitor, identify and investigate suspicious login activity.

The exercise was performed in a controlled home lab environment using Linux systems.

## 2. Objective

- Understand SSH authentication and brute-force attack concepts.
- Simulate repeated SSH login failures in a controlled lab.
- Monitor authentication-related security events.
- Explore Wazuh alerts associated with SSH login failures.
- Understand how SOC analysts investigate suspicious authentication activity.

## 3. Lab Environment

| Component | Purpose |
|---|---|
| Ubuntu Linux | Monitored system |
| Kali Linux | Controlled testing machine |
| Wazuh Manager | Security event analysis and alert generation |
| Wazuh Agent | Endpoint event collection |
| Wazuh Dashboard | Security alert monitoring |

## 4. What Is an SSH Brute-Force Attack?

An SSH brute-force attack is an attempt to gain unauthorized access to a system by repeatedly trying different login credentials.

Attackers may attempt multiple username and password combinations until they discover valid credentials.

Repeated authentication failures can indicate suspicious login activity and may require further investigation.

## 5. Lab Activities Performed

### Step 1: Prepared the Lab Environment

- Used Ubuntu and Kali Linux in a controlled lab environment.
- Explored SSH connectivity between the systems.
- Reviewed the Wazuh monitoring environment.

### Step 2: Performed Controlled SSH Authentication Testing

- Conducted a controlled SSH login failure exercise.
- Observed authentication-related activity on the monitored system.
- Reviewed the resulting event information.

### Step 3: Monitored Wazuh Security Alerts

- Opened the Wazuh Dashboard.
- Navigated to the security events section.
- Explored alerts related to SSH authentication failures.
- Reviewed alert timestamps and available event details.

### Step 4: Investigated Authentication Events

Examined available information such as:

- Event timestamp.
- Authentication failure details.
- Associated monitored agent.
- Rule description and ID, when available.
- Source information, when available.

### Step 5: Understood Detection Logic

Explored how Wazuh rules analyze collected security events and identify patterns associated with repeated authentication failures.

## 6. Detection Workflow

The general detection workflow is:

1. An SSH authentication attempt occurs.
2. The monitored system records authentication activity.
3. The Wazuh Agent collects relevant log information.
4. The Wazuh Manager analyzes the collected events.
5. Matching detection rules generate alerts.
6. The SOC analyst reviews and investigates the alert.

## 7. What Wazuh Helps Detect

Wazuh can help identify suspicious SSH authentication activity, including:

- Failed SSH login attempts.
- Repeated authentication failures.
- Authentication-related security events.
- Potential brute-force activity.
- Suspicious login patterns, depending on configured rules and available logs.

## 8. Alert Investigation

When an SSH-related alert is generated, an analyst should review:

| Information | Investigation Purpose |
|---|---|
| Timestamp | Identify when the event occurred |
| Rule ID | Identify the detection rule |
| Rule Description | Understand the detected activity |
| Alert Level | Understand alert priority |
| Agent Name | Identify the monitored endpoint |
| Source IP | Identify the reported source, when available |
| Username | Identify the account involved, when available |
| Full Log | Examine the authentication event details |

## 9. Security Analysis

Repeated SSH authentication failures may indicate:

- Incorrect login attempts.
- Unauthorized access attempts.
- Automated credential-guessing activity.
- Potential SSH brute-force behavior.

However, repeated failures alone do not prove a successful attack. Analysts should review event frequency, source information, usernames, related activity and system context before drawing conclusions.

## 10. Screenshots and Evidence

Add your actual lab screenshots:

### Wazuh Security Dashboard
![Wazuh Dashboard](Screenshots/Wazuh-Dashboard.png)

### SSH Authentication Failure Alert
![SSH Authentication Alert](Screenshots/SSH-Authentication-Alert.png)

### Brute-Force Related Alert Details
![SSH Alert Details](Screenshots/SSH-Brute-Force-Alert-Details.png)

### Event Timestamp and Log Details
![SSH Event Details](Screenshots/SSH-Event-Details.png)

## 11. SOC Analyst L1 Skills Demonstrated

- SSH authentication monitoring.
- Security event analysis.
- Brute-force detection concepts.
- SIEM dashboard monitoring.
- Alert investigation.
- Linux security log understanding.
- Basic incident investigation and documentation.

## 12. Learning Outcomes

- Understood SSH brute-force attack concepts.
- Explored authentication failure events.
- Learned how Wazuh collects and analyzes security logs.
- Investigated SSH-related security alerts.
- Understood the importance of timestamps, rule information and event details.
- Gained practical exposure to a basic SOC detection workflow.

## 13. Conclusion

This controlled SSH brute-force detection exercise provided practical exposure to authentication monitoring and security alert investigation using Wazuh SIEM.

It improved my understanding of how SOC analysts identify suspicious login activity, review authentication events and investigate potential brute-force attempts.

**Lab Status:** Controlled SSH authentication testing and Wazuh alert investigation explored.

**Environment:** Personal cybersecurity home lab.

**Disclaimer:** All testing was performed in an authorized, controlled lab environment.
