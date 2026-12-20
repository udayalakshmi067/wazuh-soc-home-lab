# Wazuh Security Event Reporting

## 1. Overview

This document describes my hands-on exploration of security event reporting using the Wazuh SIEM Dashboard.

Security event reporting helps SOC analysts review, organize and document security-related activities observed across monitored endpoints.

During this lab, I explored security alert overviews, event details, timestamps, log information and available reporting features in Wazuh.

## 2. Objective

- Understand security event reporting in Wazuh.
- Explore alert and event information.
- Review security activity within selected time ranges.
- Understand the importance of documenting investigation findings.
- Learn how security reports support SOC operations.

## 3. Tools and Technologies

| Tool | Purpose |
|---|---|
| Wazuh SIEM | Security event monitoring |
| Wazuh Dashboard | Alert visualization and reporting |
| Wazuh Agent | Endpoint event collection |
| Wazuh Manager | Security event analysis |
| Ubuntu Linux | Lab environment |

## 4. Reporting Activities Performed

### Step 1: Accessed the Wazuh Dashboard

- Opened the Wazuh Dashboard.
- Navigated through the security monitoring interface.
- Explored available alert and event information.

### Step 2: Reviewed Security Event Information

Examined available information such as:

- Alert timestamps.
- Rule IDs.
- Rule descriptions.
- Alert severity.
- Agent information.
- Event and log details.

### Step 3: Explored Alert Overview

- Reviewed the security alert overview.
- Explored the last 24 hours of alert activity.
- Observed how dashboard visualizations summarize security events.

### Step 4: Explored Reporting Features

- Navigated through the available reporting options.
- Explored how security information can be reviewed and presented.
- Understood the importance of reporting relevant security findings.

## 5. Understanding Security Event Reporting

Security event reporting is the process of documenting relevant security activities, alerts and investigation findings.

A security report helps analysts communicate:

- What activity was observed.
- When the activity occurred.
- Which endpoint was involved.
- What detection rule was triggered, if applicable.
- What investigation was performed.
- What conclusions were supported by the available evidence.

## 6. Important Information in a Security Report

| Field | Description |
|---|---|
| Report Title | Name of the security report |
| Date and Time | Time of the observed event |
| Agent Name | Monitored endpoint |
| Rule ID | Associated detection rule |
| Alert Level | Alert severity |
| Event Description | Description of the observed activity |
| Investigation Findings | Analyst observations |
| Conclusion | Summary of the investigation |

## 7. Basic SOC Reporting Workflow

1. Monitor security events in the Wazuh Dashboard.
2. Identify relevant alerts.
3. Review timestamps and event details.
4. Examine associated rule information.
5. Investigate suspicious activity.
6. Record findings and supporting evidence.
7. Prepare a clear security event report.

## 8. Example Security Event Report

The following is a sample reporting format, not a record of a confirmed event from the lab.

| Field | Example |
|---|---|
| Event Category | Authentication Activity |
| Monitored Endpoint | Ubuntu Linux |
| Event Type | Failed Login Attempt |
| Detection Source | System Authentication Log |
| Investigation | Reviewed event details and timestamp |
| Status | Requires further investigation |

## 9. Observations

During the lab, I explored Wazuh security event information and reporting-related features.

Key observations:

- Wazuh provides dashboard views for reviewing security alerts.
- Alert information includes timestamps and rule details.
- Time-range filters help review recent security activity.
- Event details support further investigation.
- Security findings can be organized into structured reports.

## 10. Screenshots and Evidence

Add your actual lab screenshots:

### Security Event Overview
![Security Event Overview](Screenshots/Security-Event-Overview.png)

### Last 24 Hours Alert Summary
![Last 24 Hours Summary](Screenshots/Last-24-Hours-Report.png)

### Alert Details and Information
![Alert Details](Screenshots/Security-Alert-Details.png)

### Reporting Interface
![Reporting Interface](Screenshots/Wazuh-Reporting-Interface.png)

## 11. SOC Analyst L1 Relevance

This activity provided practical exposure to:

- Security event monitoring.
- Alert documentation.
- SIEM dashboard reporting.
- Event timestamp analysis.
- Investigation documentation.
- Communicating security findings.

## 12. Learning Outcomes

- Explored Wazuh reporting-related features.
- Reviewed security event information.
- Understood time-based alert summaries.
- Learned the importance of structured security documentation.
- Understood how reports support incident investigation and communication.

## 13. Conclusion

Exploring security event reporting in Wazuh improved my understanding of how security monitoring information can be reviewed and documented.

This activity helped me understand the importance of accurate event records, investigation findings and structured reporting in day-to-day SOC operations.

**Lab Status:** Wazuh security event overview and reporting features explored.

**Environment:** Personal cybersecurity home lab.
