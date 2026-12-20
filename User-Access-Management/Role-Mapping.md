# Wazuh Internal User Role Mapping

## 1. Overview

This documentation describes the exploration of Role-Based Access Control (RBAC) and user role mapping in the Wazuh Dashboard.

Role mapping is used to associate internal users with specific roles and permissions. It helps administrators control access to Wazuh resources and security monitoring features.

## 2. Objective

- Understand Role-Based Access Control (RBAC).
- Explore internal user role mapping in Wazuh.
- Understand how roles determine user permissions.
- Learn the importance of access control in security operations.

## 3. Tools and Technologies

| Tool | Purpose |
|---|---|
| Wazuh Dashboard | Security monitoring and administration |
| Wazuh Security API | Backend security management |
| Internal Users | User account management |
| Role Mapping | Associating users with roles |
| Ubuntu Linux | Lab environment |

## 4. Activities Performed

### Step 1: Accessed User Management

- Opened the Wazuh Dashboard.
- Navigated to the security administration section.
- Explored internal user management.

### Step 2: Explored Role Mapping

- Accessed the role mapping section.
- Reviewed the available role mapping options.
- Explored how internal users can be associated with roles.

### Step 3: Understood User Permissions

- Examined the relationship between users, roles and permissions.
- Learned how role assignments influence access to dashboard features.
- Understood the importance of assigning appropriate permissions.

## 5. Technical Understanding

### What is RBAC?

Role-Based Access Control (RBAC) is an access management approach in which permissions are assigned to roles rather than directly to individual users.

Users receive permissions through their assigned roles.

### How Role Mapping Works

1. An administrator creates an internal user.
2. Appropriate roles are configured.
3. The user is associated with the relevant role through role mapping.
4. The assigned role determines the user's permitted access.

### Example

| Component | Description |
|---|---|
| User | Internal Wazuh user |
| Role | A predefined or configured access role |
| Mapping | Association between the user and role |
| Permissions | Actions and resources the role allows |

*This is a conceptual example; it does not represent a specific role assignment unless verified in the lab.*

## 6. Security Importance

Role mapping helps organizations:

- Prevent unauthorized access.
- Apply the principle of least privilege.
- Separate administrative and monitoring responsibilities.
- Improve access management.
- Reduce risks caused by excessive permissions.

## 7. Observations

During the lab, I explored the internal user management and role mapping sections of the Wazuh Dashboard.

Key observations:

- Internal users can be managed through the dashboard.
- Role mapping connects users with access roles.
- Roles help control access to security management features.
- Proper permission management is important for SIEM administration.

## 8. Screenshots and Evidence

Add your actual lab screenshots below:

### Internal User Management
![Internal User Management](Screenshots/Internal-User-Management.png)

### Role Mapping Interface
![Role Mapping](Screenshots/User-Role-Mapping.png)

### User and Role Details
![User Role Details](Screenshots/User-Role-Details.png)

## 9. SOC Analyst L1 Relevance

Understanding user access management is useful for SOC operations because analysts work with security monitoring platforms that contain sensitive logs, alerts and investigation data.

This activity helped me understand:

- Basic access control concepts.
- Internal user administration.
- Role-Based Access Control.
- Permission management in a SIEM environment.
- The importance of least-privilege access.

## 10. Learning Outcomes

- Understood the purpose of RBAC.
- Explored internal user role mapping in Wazuh.
- Learned the relationship between users, roles and permissions.
- Understood how access control supports SIEM security.

## 11. Conclusion

Exploring role mapping in Wazuh provided practical exposure to user access management and Role-Based Access Control. This activity improved my understanding of how SIEM platforms manage user permissions and protect access to security monitoring resources.

**Lab Status:** Role mapping interface explored and RBAC concepts understood.
