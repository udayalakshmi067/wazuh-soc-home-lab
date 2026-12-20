# Wazuh Installation and Dashboard Setup

## 1. Overview
This document covers the installation and initial exploration of the **Wazuh SIEM** platform as part of my SOC Level 1 Home Lab.

The objective was to understand the Wazuh platform, access the dashboard, observe API connectivity, and explore the security monitoring interface.

---

## 2. Wazuh Platform
**Wazuh** is an open-source security platform used for security monitoring, threat detection, vulnerability detection, log analysis, and endpoint security monitoring.

The main components explored in this lab include:

| Component | Description |
| :--- | :--- |
| **Wazuh Manager** | Processes endpoint events and manages security analysis |
| **Wazuh Dashboard** | Web interface for security monitoring and visualization |
| **Wazuh API** | Provides communication between the dashboard and Wazuh services |
| **Wazuh Indexer** | Stores and indexes security events for searching and visualization |
| **Wazuh Agent** | Collects endpoint security information |

---

## 3. Installation Environment
> *Note: Fill in your specific deployment details below before committing.*

| Configuration | Details |
| :--- | :--- |
| **SIEM Platform** | Wazuh |
| **Deployment Type** | Virtual Machine (VMware OVA / All-in-One) |
| **Host Operating System** | Ubuntu Linux |
| **Wazuh Version** | `[Enter installed version, e.g., v4.9.x]` |
| **Dashboard** | Wazuh Dashboard |
| **Access Method** | Web Browser (`HTTPS`) |

---

## 4. Dashboard Access
After setting up Wazuh, I accessed the Wazuh Dashboard through a web browser.

**Activities performed:**
- Opened the Wazuh Dashboard.
- Explored the dashboard interface.
- Observed the available security monitoring sections.
- Explored the navigation and management features.
- Reviewed the overall dashboard layout.

### Dashboard Screenshot
![Wazuh Dashboard](wazuh-dashboard pic.png)

---

## 5. API Connectivity Verification
I explored the Wazuh API connection and observed its connectivity status through the dashboard.

**Activities performed:**
- Observed the API connection status.
- Explored the API configuration within the dashboard.
- Understood the role of the API in communication between dashboard components and Wazuh services.

### API Connection Screenshot
![Wazuh API Connection](wazuh-api-connection.png)

---

## 6. Initial Platform Exploration
After accessing the dashboard, I explored the following areas:
- Security events and alerts.
- Agent management.
- Security monitoring.
- Dashboard overview.
- Alert details.
- System monitoring information.

---

## 7. Verification and Observations

| Verification | Observation |
| :--- | :--- |
| **Dashboard access** | Successfully opened |
| **API connectivity** | Connection observed |
| **Dashboard interface** | Explored |
| **Agent management** | Accessed |
| **Security monitoring** | Explored |
| **Alert monitoring** | Explored |

---

## 8. Learning Outcomes
Through this activity, I gained practical exposure to:
- Understanding the Wazuh SIEM architecture.
- Accessing the Wazuh Dashboard.
- Understanding the purpose of the Wazuh API.
- Exploring security monitoring interfaces.
- Identifying the main components of the Wazuh platform.
- Understanding the initial setup required before endpoint monitoring.

---

## 9. Conclusion
The initial Wazuh setup provided a foundation for exploring SIEM operations and centralized security monitoring.

After accessing the dashboard and observing API connectivity, I proceeded to endpoint agent enrollment, security alert monitoring, and log analysis.

---

**Project:** Wazuh SOC Level 1 Home Lab  
**Category:** Cybersecurity | Blue Team | SIEM  
**Platform:** Wazuh
