# Wazuh Security Alert Investigation

## 1. Overview

This document describes my hands-on experience investigating security alerts using the Wazuh SIEM Dashboard.

The activity involved reviewing generated security alerts, examining alert details, understanding timestamps and analyzing available event information to understand potentially suspicious activity.

## 2. Objective

- Understand how Wazuh generates and displays security alerts.
- Explore individual alert details.
- Review alert severity and timestamps.
- Understand the information required during an alert investigation.
- Develop basic SOC Analyst L1 investigation skills.

## 3. Tools and Technologies

| Tool | Purpose |
|---|---|
| Wazuh SIEM | Security monitoring and alert investigation |
| Wazuh Dashboard | Viewing and investigating alerts |
| Wazuh Agent | Endpoint event collection |
| Ubuntu Linux | Lab environment |

## 4. Investigation Activities

### Step 1: Accessed Security Alerts

- Opened the Wazuh Dashboard.
- Navigated to the security events and alerts section.
- Explored the available security alerts.

### Step 2: Reviewed Alert Information

Examined available alert fields, including:

- Alert timestamp.
- Rule description.
- Rule ID.
- Alert level.
- Agent information.
- Event details.

### Step 3: Investigated Alert Details

- Opened individual alerts.
- Reviewed the associated event information.
- Examined the rule description and alert severity.
- Explored the relationship between security events and generated alerts.

### Step 4: Understood Alert Context

Learned how an analyst can use alert details to understand what activity triggered an alert and determine whether additional investigation is necessary.

## 5. Alert Investigation Process

A basic SOC alert investigation follows this workflow:

1. Identify the generated alert.
2. Review its timestamp and severity.
3. Examine the rule description and ID.
4. Identify the associated agent or endpoint.
5. Inspect the available event details.
6. Determine whether further investigation is required.
7. Document observations and findings.

## 6. Key Alert Information

| Field | Description |
|---|---|
| Timestamp | When the event was recorded |
| Rule ID | Identifier of the detection rule |
| Rule Description | Explanation of the detected activity |
| Alert Level | Severity assigned by the rule |
| Agent Name | Endpoint associated with the event |
| Event Details | Additional information about the event |

## 7. Observations

During the lab, I explored security alerts and their associated details.

Key observations:

- Wazuh displays security alerts through its dashboard.
- Alerts contain timestamps and rule information.
- Individual alerts provide additional event details.
- Rule descriptions help analysts understand why an alert was generated.
- Alert severity helps prioritize investigation.

## 8. Screenshots and Evidence

Add your actual screenshots:

### Security Alert Details
![Security Alert Details](Screenshots/Alert-Details.png)

### Alert Timestamp and Rule Information
![Alert Timestamp](Screenshots/Alert-Timestamp-Details.png)

### Individual Event Investigation
![Event Investigation](Screenshots/Event-Investigation.png)

## 9. SOC Analyst L1 Relevance

This activity provided practical exposure to:

- Security alert investigation.
- Alert severity understanding.
- Event correlation basics.
- Rule-based detection concepts.
- Initial security event analysis.
- Investigation documentation.

## 10. Learning Outcomes

- Understood how Wazuh displays security alerts.
- Explored alert timestamps, rule IDs and descriptions.
- Learned how to inspect individual alert details.
- Practiced a basic alert investigation workflow.
- Improved understanding of SIEM-based security monitoring.

## 11. Conclusion

This activity provided hands-on exposure to investigating security alerts using Wazuh. Reviewing alert information and associated event details helped me understand how SOC analysts examine suspicious activity and perform initial investigations.

**Lab Status:** Security alert monitoring and individual alert investigation explored.
