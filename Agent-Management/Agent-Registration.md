# Wazuh Agent Registration and Configuration

## 1. Overview

This document describes my hands-on experience exploring Wazuh Agent registration and configuration in a cybersecurity home lab.

The Wazuh Agent is installed on monitored endpoints to collect security-related information and communicate with the Wazuh Manager for centralized security monitoring.

During this activity, I explored the agent registration process, agent connectivity and how registered endpoints appear in the Wazuh Dashboard.

## 2. Objective

- Understand the purpose of the Wazuh Agent.
- Explore agent registration with the Wazuh Manager.
- Understand agent-to-manager communication.
- Verify agent visibility in the Wazuh Dashboard.
- Learn the role of endpoint monitoring in SIEM operations.

## 3. Tools and Technologies

| Tool | Purpose |
|---|---|
| Wazuh Manager | Centralized security event management |
| Wazuh Agent | Endpoint monitoring and event collection |
| Wazuh Dashboard | Agent administration and monitoring |
| Ubuntu Linux | Lab environment |
| Linux Terminal | System administration |

## 4. Understanding Wazuh Agent

A Wazuh Agent is an endpoint component that collects security-related information from monitored systems and forwards relevant events to the Wazuh Manager.

The manager processes the collected information using detection rules and makes security alerts available through the dashboard.

## 5. Activities Performed

### Step 1: Explored Agent Deployment

- Reviewed the Wazuh agent installation and deployment process.
- Explored the relationship between the agent and manager.
- Understood the purpose of endpoint registration.

### Step 2: Registered the Agent

- Explored the agent registration process.
- Connected the monitored endpoint with the Wazuh Manager.
- Reviewed the agent registration information.

### Step 3: Verified Agent Visibility

- Opened the Wazuh Dashboard.
- Navigated to the agent management section.
- Confirmed that the registered agent appeared in the dashboard.

### Step 4: Reviewed Agent Information

Explored available agent information, including:

- Agent name.
- Agent ID.
- Operating system.
- Agent status.
- Connection information.

## 6. Agent Registration Workflow

1. Prepare the monitored endpoint.
2. Install and configure the Wazuh Agent.
3. Configure the manager connection.
4. Register the agent with the manager.
5. Start the agent service.
6. Verify agent connectivity.
7. Confirm agent visibility in the dashboard.

## 7. Understanding Agent Communication

The Wazuh Agent communicates with the Wazuh Manager to provide endpoint security information.

Common Wazuh communication ports:

| Port | Purpose |
|---|---|
| 1514/TCP | Agent communication |
| 1515/TCP | Agent enrollment |
| 55000/TCP | Wazuh API |

*Actual communication depends on the configured deployment and network settings.*

## 8. Observations

During the lab, I explored the agent registration process and verified the agent's appearance in the Wazuh Dashboard.

Key observations:

- Registered agents are displayed in the dashboard.
- Agent information can be reviewed centrally.
- Agent connectivity is important for security event collection.
- The manager provides centralized visibility into monitored endpoints.

## 9. Screenshots and Evidence

Add your actual screenshots:

### Wazuh Agent Registration
![Agent Registration](Screenshots/Agent-Registration.png)

### Agent Details
![Agent Details](Screenshots/Agent-Details.png)

### Agent Appearing in Dashboard
![Agent Dashboard](Screenshots/Agent-Dashboard.png)

## 10. SOC Analyst L1 Relevance

This activity provided practical exposure to:

- Endpoint monitoring.
- Agent registration concepts.
- SIEM architecture.
- Agent-to-manager communication.
- Centralized security monitoring.
- Endpoint visibility.

## 11. Learning Outcomes

- Understood the purpose of Wazuh Agents.
- Explored agent registration.
- Learned how agents communicate with the manager.
- Verified agent visibility in the dashboard.
- Understood the importance of endpoint monitoring in SOC operations.

## 12. Conclusion

Exploring Wazuh Agent registration provided practical knowledge of endpoint integration with a centralized SIEM platform. This activity helped me understand how monitored endpoints contribute security information to the Wazuh Manager for further analysis.

**Lab Status:** Agent registration process explored and registered agent visibility verified.

**Environment:** Personal cybersecurity home lab.
