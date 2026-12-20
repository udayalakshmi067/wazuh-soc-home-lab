# Wazuh SOC Home Lab – Environment Details

## 1. Overview
This document describes the environment used to build and explore my **Wazuh Security Operations Center (SOC) home lab**.

The lab was created to gain practical exposure to SIEM monitoring, endpoint security, security event collection, alert investigation, and basic incident response concepts.

---

## 2. Lab Components

| Component | Purpose |
| :--- | :--- |
| **Wazuh Manager** | Central security event analysis and alert management |
| **Wazuh Dashboard** | Security monitoring and alert visualization |
| **Wazuh API** | Communication between dashboard and Wazuh services |
| **Wazuh Agent** | Endpoint monitoring and event collection |
| **Endpoint System** | Generates system and security events |

---

## 3. Lab Architecture
The lab follows a centralized security monitoring architecture.

**Basic Workflow:**
1. **Wazuh Agent** monitors the endpoint.
2. Security events are collected from the endpoint.
3. Events are forwarded to the **Wazuh Manager**.
4. Wazuh analyzes events using configured detection rules.
5. Matching events generate security alerts.
6. Alerts are displayed in the **Wazuh Dashboard**.
7. The analyst reviews and investigates the alerts.

---

## 4. Architecture Diagram

![Wazuh Lab Architecture](architecture.png)

---

## 5. Configuration and Connectivity
The following activities were performed during the lab setup:
- Accessed the Wazuh Dashboard.
- Observed Wazuh API connectivity.
- Added an endpoint agent.
- Verified agent connection status.
- Confirmed the agent appeared in the dashboard.
- Explored centralized security monitoring.

---

## 6. Monitoring Capabilities Explored
- Endpoint security monitoring.
- Security event collection.
- Alert generation and visualization.
- Timestamp-based event analysis.
- Security log investigation.
- SSH brute-force alert monitoring.
- Detection rule exploration.

---

## 7. Lab Workflow

| Stage | Activity |
| :---: | :--- |
| **1** | Endpoint monitoring |
| **2** | Event collection |
| **3** | Event analysis |
| **4** | Detection rule matching |
| **5** | Security alert generation |
| **6** | Dashboard monitoring |
| **7** | Alert investigation |

---

## 8. Learning Outcomes
Through this lab environment, I gained an understanding of:
- How a SIEM platform collects and analyzes security events.
- How endpoint agents communicate with the Wazuh Manager.
- How security alerts are generated and displayed.
- How SOC analysts use dashboards to monitor security events.
- How centralized logging supports security investigations.

---

**Project:** Wazuh SOC Level 1 Home Lab  
**Category:** Cybersecurity | Blue Team | SIEM  
**Platform:** Wazuh
