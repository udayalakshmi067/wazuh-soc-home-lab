# wazuh-soc-home-lab
Wazuh SIEM Home Lab |  Security Monitoring, Log Analysis, SSH Brute-Force Detection, Alert Investigation and User Management.
Project Overview

This project documents my hands-on experience building and exploring a Security Operations Center (SOC) monitoring environment using Wazuh SIEM.

The objective of this home lab is to understand how security events are collected, monitored, detected and investigated using a SIEM platform.

Through this lab, I explored endpoint monitoring, agent connectivity, security alert analysis, log investigation, timestamps, rule testing and basic user management.

This project demonstrates practical exposure to SOC Level 1 activities and security monitoring workflows.

Lab Environment
SIEM Platform: Wazuh
Interface: Wazuh Dashboard
Monitoring: Endpoint agent monitoring
Detection: Wazuh security alerts and rules
Log Analysis: Event and security log investigation
Testing: Controlled SSH brute-force simulation
Configuration: XML-based rule exploration
Lab Architecture

The lab follows a basic SIEM monitoring workflow:

Endpoint generates system and security events.
Wazuh Agent collects and forwards relevant events.
Wazuh Manager processes events and evaluates detection rules.
Wazuh Dashboard displays alerts and monitoring information.
Analyst reviews alerts, timestamps, event details and severity.
Hands-on Activities Completed
1. Wazuh Dashboard Setup and Exploration
Accessed the Wazuh Dashboard.
Explored the dashboard interface and monitoring sections.
Observed the Wazuh API connection.
Explored dashboard functionality and security monitoring views.
2. Agent Deployment and Connectivity
Added an endpoint agent to the Wazuh environment.
Observed agent connection status.
Explored the agent dashboard.
Reviewed endpoint monitoring information.
3. Security Alert Monitoring
Discovered security alerts through the dashboard.
Explored alert information and severity.
Reviewed alert timestamps.
Investigated alert details.
Explored the last 24 hours security alert overview.
4. Log Analysis and Investigation
Explored security and system logs.
Reviewed log timestamps.
Investigated individual log entries and their details.
Observed how event information helps understand security activity.
5. SSH Brute-Force Detection
Performed a controlled SSH brute-force detection exercise in the home lab.
Observed the corresponding security alerts in Wazuh.
Reviewed the associated event information and timestamps.
Explored how repeated authentication failures can indicate suspicious activity.
6. Wazuh Rule Exploration and Testing
Explored Wazuh detection rules.
Learned about XML-based rule configuration.
Tested rule-related changes in the lab.
Explored how detection rules influence security alert generation.
7. User Management
Explored the creation of an internal Wazuh user.
Reviewed user mapping and access management.
Learned about basic dashboard user administration.
Screenshots and Evidence

Screenshots documenting the lab activities are available in the screenshots/ directory.

Activity	Evidence
Wazuh Dashboard	wazuh-dashboard.png
Agent Connectivity	agent-connected.png
Security Alerts	security-alerts.png
SSH Brute-Force Detection	ssh-bruteforce-alert.png
Alert Timestamps	alert-timestamps.png
Log Investigation	log-investigation.png
24-Hour Alert Overview	last-24-hours-overview.png
User Management	user-management.png
Rule Testing	rule-testing.png
Key Skills Practiced
SIEM monitoring
Security event analysis
Log analysis
Alert investigation
Endpoint monitoring
Wazuh agent management
SSH authentication failure detection
Detection rule exploration
XML configuration fundamentals
Basic user and access management
Security event documentation
SOC L1 Investigation Workflow

The activities in this lab helped me understand the following investigation process:

Monitor incoming security alerts.
Identify suspicious events.
Review alert severity and timestamps.
Examine associated log details.
Understand the event and its potential security impact.
Document observations and investigation findings.
Determine whether further investigation or escalation is needed.
Learning Outcomes

Through this home lab, I gained practical exposure to:

How a SIEM collects and presents security events.
How endpoint agents communicate with a Wazuh monitoring environment.
How to navigate security dashboards.
How to interpret alerts and associated timestamps.
How authentication-related security events are detected.
How XML-based detection rules are explored and tested.
How user management works within the dashboard.
Future Improvements
Explore additional Wazuh detection rules.
Investigate Windows authentication events.
Explore file integrity monitoring.
Document false-positive analysis.
Practice alert triage and incident documentation.
Explore threat intelligence integration.
Develop more detailed incident investigation reports.
Disclaimer

This project was conducted in a controlled personal home lab for educational and cybersecurity learning purposes. It does not represent production SOC experience or a production security deployment.

Project Focus: SOC Level 1 | Blue Team | SIEM | Security Monitoring | Alert Investigation
