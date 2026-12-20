# Wazuh Log Analysis

## 1. Overview

This document describes my hands-on exploration of log analysis using the Wazuh SIEM Dashboard.

Log analysis is an important SOC activity that involves examining recorded system and security events to understand endpoint activity, identify suspicious behavior and support security investigations.

During this lab, I explored available logs, timestamps and event details through the Wazuh Dashboard.

## 2. Objective

- Understand the importance of logs in security monitoring.
- Explore logs collected and displayed through Wazuh.
- Review timestamps and event details.
- Understand how log information supports alert investigation.
- Develop basic log analysis skills.

## 3. Tools and Technologies

| Tool | Purpose |
|---|---|
| Wazuh SIEM | Security event analysis |
| Wazuh Dashboard | Log and event visualization |
| Wazuh Agent | Endpoint event collection |
| Ubuntu Linux | Lab environment |

## 4. Log Analysis Activities

### Step 1: Accessed Log Information

- Opened the Wazuh Dashboard.
- Navigated to the available security event and log views.
- Explored the available log information.

### Step 2: Reviewed Log Entries

- Examined available log records.
- Reviewed timestamps associated with events.
- Explored event descriptions and details.
- Observed the information available for individual records.

### Step 3: Examined Event Details

Reviewed available information such as:

- Event timestamp.
- Agent or endpoint information.
- Rule information, where available.
- Event description.
- Log message and related fields.

### Step 4: Understood Log-to-Alert Relationship

Explored how collected event information can be evaluated by Wazuh rules and how matching events may generate security alerts.

## 5. What Is Log Analysis?

Log analysis is the process of reviewing recorded activities from systems, applications and network-related sources to understand what happened in an environment.

Examples of security-relevant log activity include:

- Successful and failed login attempts.
- SSH authentication activity.
- System events.
- File-related activity.
- Service-related events.
- Suspicious authentication behavior.

## 6. Basic Log Analysis Workflow

1. Access the relevant log records.
2. Identify the event timestamp.
3. Review the source or associated endpoint.
4. Examine the event description.
5. Identify relevant rule information, if available.
6. Look for repeated or unusual activity.
7. Correlate relevant events with security alerts.
8. Document observations and findings.

## 7. Important Log Fields

| Field | Purpose |
|---|---|
| Timestamp | Identifies when the event occurred |
| Agent | Identifies the monitored endpoint |
| Location | Indicates the log source, when available |
| Rule ID | Identifies the associated detection rule, when available |
| Description | Explains the event or detection |
| Full Log | Provides additional event information |

*The fields available depend on the event source and the Wazuh view being examined.*

## 8. Log Analysis and SOC Operations

Log analysis helps SOC analysts:

- Understand system activity.
- Investigate failed authentication attempts.
- Identify unusual patterns.
- Review endpoint-related events.
- Support security alert investigations.
- Collect evidence for incident reports.

## 9. Observations

During the Wazuh lab, I explored log records and reviewed their timestamps and details.

Key observations:

- Wazuh provides access to security-related event information.
- Log records contain timestamps and event details.
- Individual records can provide additional context.
- Log information helps analysts understand the activity behind security alerts.
- Reviewing related events can support further investigation.

## 10. Screenshots and Evidence

Add your actual screenshots:

### Log Overview
![Log Overview](Screenshots/Log-Overview.png)

### Log Entries with Timestamps
![Log Timestamps](Screenshots/Log-Timestamps.png)

### Detailed Log Information
![Log Details](Screenshots/Log-Details.png)

## 11. SOC Analyst L1 Relevance

This activity provided practical exposure to:

- Security log monitoring.
- Event analysis.
- Timestamp investigation.
- Authentication log understanding.
- Basic event correlation.
- Security investigation documentation.

## 12. Learning Outcomes

- Understood the role of logs in security operations.
- Explored log records in Wazuh.
- Reviewed timestamps and event details.
- Learned how logs support alert investigation.
- Developed a basic understanding of SIEM log analysis.

## 13. Conclusion

Exploring log analysis in Wazuh improved my understanding of how security events are recorded and examined in a SIEM platform. Reviewing timestamps, event descriptions and available log details provided a foundation for performing initial SOC investigations.

**Lab Status:** Wazuh log exploration and basic event analysis performed.
