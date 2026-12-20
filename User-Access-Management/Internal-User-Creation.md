# Wazuh Internal User Creation and Administration

## 1. Overview

This document describes my hands-on exploration of internal user management in the Wazuh SIEM platform.

During this activity, I accessed the Wazuh security administration section, explored internal user management, created an internal user and reviewed the available user administration options.

I also explored user role mapping to understand how access permissions are managed within the Wazuh environment.

The purpose of this activity was to gain practical knowledge of user administration and access control in a SIEM platform.

---

## 2. Objective

The main objectives of this activity were:

- Understand internal user management in Wazuh.
- Explore the user administration interface.
- Create an internal user.
- Understand user role assignment.
- Explore role mapping.
- Understand the importance of access control in security monitoring platforms.

---

## 3. Tools and Technologies

| Component | Purpose |
|---|---|
| Wazuh Dashboard | Accessing administration settings |
| Wazuh Security API | User and security administration |
| Internal Users | Managing dashboard users |
| Role Mapping | Associating users with roles |
| Ubuntu Linux | Lab environment |

---

## 4. Practical Activities Performed

### Step 1 – Accessing User Management

Navigated to the Wazuh dashboard and explored the security administration section.

**Activities:**
- Accessed the Wazuh dashboard.
- Navigated to internal user management.
- Explored available user administration options.

**Observation:**

Identified the internal user management interface and explored its available functionality.

### Step 2 – Internal User Creation

Explored the process of creating an internal user in Wazuh.

**Activities:**
- Opened the internal user management section.
- Initiated the user creation process.
- Provided the required user information.
- Created an internal user.
- Observed the created user in the user management interface.

**Observation:**

Successfully created an internal user and explored how user information is displayed within the Wazuh administration interface.

### Step 3 – Understanding User Information

Reviewed the available information associated with the created internal user.

**Areas explored:**
- Username.
- User account information.
- Assigned roles.
- User management options.

**Observation:**

Understood how internal users are represented and managed within the Wazuh environment.

### Step 4 – Exploring User Role Mapping

Explored the role mapping functionality available in Wazuh.

**Activities:**
- Opened the role mapping section.
- Explored the available role assignment options.
- Mapped the created user to an appropriate role.
- Reviewed the relationship between users and assigned roles.

**Observation:**

Understood how user-role mapping connects user accounts with access permissions.

---

## 5. Technical Understanding

### What is Internal User Management?

Internal user management allows administrators to create and manage user accounts within the Wazuh security platform.

It supports centralized administration of users who need access to the Wazuh dashboard and its available functionality.

### What is Role-Based Access Control (RBAC)?

Role-Based Access Control is a security mechanism that manages access according to assigned user roles.

Instead of assigning permissions independently to every user, administrators can use roles to manage access consistently.

### What is User Role Mapping?

User role mapping associates a user identity with an appropriate role.

The assigned role determines the permissions and resources available to the user, according to the configured access-control policies.

---

## 6. Security Importance

User administration and access control are important in a SOC environment because they help:

- Restrict unauthorized access to security monitoring platforms.
- Manage access to administrative functions.
- Separate user responsibilities.
- Apply appropriate access permissions.
- Support controlled access to security information.

---

## 7. Practical Observations

During this activity, I explored:

| Area | Practical Observation |
|---|---|
| User Management | Explored the internal user section |
| User Creation | Created an internal user |
| User Information | Reviewed user account details |
| Role Mapping | Explored and performed user-role mapping |
| Access Management | Understood role-based permissions |

---

## 8. Evidence and Screenshots

### Screenshot 1 – Internal User Management

Add your actual screenshot of the Wazuh internal user management interface.

![Internal User Management](Screenshots/Internal-User-Management.png)

**Observation:** Explored the internal user administration interface.

### Screenshot 2 – Internal User Creation

Add your actual screenshot showing the user creation process or created user entry.

![Internal User Creation](Screenshots/Internal-User-Creation.png)

**Observation:** Created an internal user and reviewed the user management interface.

### Screenshot 3 – User Role Mapping

Add your actual screenshot showing the user-role mapping configuration.

![User Role Mapping](Screenshots/User-Role-Mapping.png)

**Observation:** Explored role mapping and understood how users are associated with roles.

---

## 9. SOC Analyst L1 Relevance

This activity provided foundational exposure to security platform administration.

The knowledge gained is relevant to SOC operations because analysts should understand:

- User account management.
- Access control concepts.
- Role-based permissions.
- Security platform administration.
- The importance of protecting SIEM access.

---

## 10. Key Learning Outcomes

Through this activity, I gained an understanding of:

1. Internal user management in Wazuh.
2. Creating user accounts.
3. Exploring user administration settings.
4. Understanding role-based access control.
5. User-role mapping.
6. The importance of controlled access in security platforms.

---

## 11. Conclusion

This activity provided practical exposure to internal user creation and role mapping in the Wazuh SIEM platform.

By exploring user administration and access management, I developed a foundational understanding of how user accounts and roles are managed within a security monitoring environment.

**Project:** Wazuh SOC Analyst Home Lab

**Activity:** Internal User Creation and Role Mapping

**Domain:** Cybersecurity | SIEM Administration | Access Control
