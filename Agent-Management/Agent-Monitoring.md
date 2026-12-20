# Wazuh Agent Monitoring and Status Analysis

## 1. Overview

This document describes my hands-on exploration of agent monitoring and status analysis using the Wazuh Dashboard.

Agent monitoring is an important part of security operations because it helps analysts understand whether monitored endpoints are connected and reporting security-related information to the Wazuh Manager.

During this activity, I explored the agent dashboard, reviewed agent connection status and examined available endpoint information.

## 2. Objective

- Understand Wazuh Agent monitoring.
- Explore agent status information.
- Review endpoint connectivity.
- Understand the relationship between agents and the manager.
- Learn how agent monitoring supports security operations.

## 3. Tools and Technologies

| Tool | Purpose |
|---|---|
| Wazuh SIEM | Centralized security monitoring |
| Wazuh Agent | Endpoint event collection |
| Wazuh Manager | Agent communication and event processing |
| Wazuh Dashboard | Agent status visualization |
| Ubuntu Linux | Monitored environment |

## 4. Activities Performed

### Step 1: Accessed the Agent Dashboard

- Opened the Wazuh Dashboard.
- Navigated to the agent management section.
- Explored the registered agent list.

### Step 2: Reviewed Agent Connection Status

- Examined the displayed agent status.
- Explored the connection information.
- Reviewed how the dashboard represents agent availability.

### Step 3: Explored Agent Details

Reviewed available information such as:

- Agent ID.
- Agent name.
- Operating system.
- Agent status.
- Last keep-alive information, where available.

### Step 4: Observed Endpoint Monitoring

- Explored how registered endpoints are represented in Wazuh.
- Reviewed the relationship between agent connectivity and event collection.
- Understood why continuous agent availability is important.

## 5. Understanding Wazuh Agent Status

Wazuh uses agent status information to help administrators monitor endpoint connectivity.

| Status | General Meaning |
|---|---|
| Active | Agent is communicating with the manager |
| Disconnected | Agent is not currently communicating |
| Pending | Agent enrollment or connection is awaiting completion |
| Never connected | Agent has not established communication |

*The exact status labels and behavior may vary by Wazuh version.*

## 6. Agent Monitoring Workflow

1. Open the Wazuh Dashboard.
2. Navigate to agent management.
3. Select the registered agent.
4. Review its connection status.
5. Examine agent information.
6. Check the latest communication details.
7. Investigate connectivity issues if the agent is disconnected.

## 7. Why Agent Monitoring Matters

Agent monitoring helps SOC teams:

- Maintain endpoint visibility.
- Identify disconnected agents.
- Understand endpoint reporting status.
- Detect potential monitoring gaps.
- Support reliable security event collection.
- Maintain centralized security monitoring.

## 8. Observations

During the lab, I explored the Wazuh agent dashboard and reviewed the registered agent's information.

Key observations:

- Registered agents appear in the central dashboard.
- Agent status provides information about connectivity.
- Agent details help identify monitored endpoints.
- Agent communication is important for receiving endpoint security events.
- Disconnected agents may create monitoring gaps.

## 9. Screenshots and Evidence

Add your actual screenshots:

### Agent Dashboard Overview
![Agent Dashboard](Screenshots/Agent-Dashboard-Overview.png)

### Agent Connection Status
![Agent Connection Status](Screenshots/Agent-Connection-Status.png)

### Agent Details and Information
![Agent Details](Screenshots/Agent-Details.png)

### Agent Monitoring View
![Agent Monitoring](Screenshots/Agent-Monitoring.png)

## 10. SOC Analyst L1 Relevance

This activity provided practical exposure to:

- Endpoint monitoring.
- Agent health awareness.
- SIEM dashboard navigation.
- Connectivity status analysis.
- Security monitoring infrastructure.
- Identifying possible monitoring gaps.

## 11. Learning Outcomes

- Understood Wazuh agent monitoring.
- Explored agent connection status.
- Reviewed endpoint information.
- Learned the importance of agent availability.
- Understood how endpoint connectivity supports security event collection.

## 12. Conclusion

Exploring Wazuh Agent monitoring improved my understanding of endpoint visibility and centralized security monitoring. Reviewing agent status and connection information helped me understand how SOC teams monitor the health of their security monitoring infrastructure.

**Lab Status:** Agent dashboard, connection status and endpoint information explored.

**Environment:** Personal cybersecurity home lab.
