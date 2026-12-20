# wazuh-soc-home-lab
Wazuh SIEM Home Lab |  Security Monitoring, Log Analysis, SSH Brute-Force Detection, Alert Investigation and User Management.
Overview

I built this home lab to understand how a SIEM platform is used for security monitoring and initial alert investigation.

I used Wazuh to explore endpoint monitoring, agent connectivity, security alerts, log analysis and detection rules. I also performed a controlled SSH brute-force detection exercise to observe how authentication-related events appear in the dashboard.

This repository contains screenshots, configurations and notes from the activities I completed during the lab

Environment
Component	Details
SIEM	Wazuh
Interface	Wazuh Dashboard
Endpoint Monitoring	Wazuh Agent
Detection	Wazuh Rules
Rule Configuration	XML
Testing	Controlled SSH authentication testing
1. Wazuh Dashboard

Started by accessing the Wazuh Dashboard and exploring its main monitoring sections.

I checked the dashboard interface, observed the API connection and explored the available security monitoring information.

Screenshot:

!Wazuh Dashboard

2. Agent Registration and Connectivity

Added an endpoint agent to the Wazuh environment and checked its connection status.

I also opened the agent dashboard and explored the monitoring information associated with the endpoint.

Agent Connection:

!Agent Connection

Agent Dashboard:

!Agent Dashboard

3. Security Alert Monitoring

Explored the security alerts generated and displayed in Wazuh.

Reviewed alert information, severity levels and individual alert details to understand how security events are presented to an analyst.

Screenshot:

!Security Alerts

4. Timestamp and Log Analysis

Reviewed timestamps associated with security alerts and explored the available log information.

Opened individual log entries to understand the event details and the information available during an investigation.

Alert Timestamps:

!Alert Timestamps

Log Investigation:

!Log Investigation

Log Details:

!Log Details

5. Last 24 Hours Alert Overview

Selected the last 24 hours time range in the Wazuh dashboard and explored the security alert overview.

This helped me understand how time-based filtering can be used to review security activity.

!24 Hours Overview

6. SSH Brute-Force Detection

Performed a controlled SSH brute-force detection exercise in my home lab.

Observed the resulting authentication-related alerts in Wazuh and reviewed the associated timestamps and event details.

This exercise helped me understand how repeated authentication failures can indicate suspicious login activity.

Alert Evidence:

!SSH Brute Force Alert

7. Wazuh Rule Exploration

Explored Wazuh detection rules and their XML-based configuration.

Tested rule-related changes in the lab and observed how rule configurations relate to security alert generation.

!Rule Testing

8. Internal User Management

Explored internal user creation and user mapping in the Wazuh dashboard.

This provided an introduction to basic dashboard user administration and access management.

!User Management

Skills Practiced
Wazuh SIEM navigation and monitoring
Endpoint agent registration and connectivity
Security alert monitoring
Log and timestamp analysis
SSH brute-force detection
Wazuh rule exploration
XML configuration fundamentals
Internal user management
Further Practice

I plan to extend this lab with:

Windows authentication event investigation.
File Integrity Monitoring
False-positive analysis
Additional detection rule testing
Incident investigation reports
Alert prioritization and escalation
Project Notes

All activities were performed in a personal home lab for learning purposes. The screenshots and documentation represent my own lab exercises and observations.

Focus: SOC Level 1 | SIEM | Blue Team | Security Monitoring | Log Analysis
