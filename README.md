# Employee Identity Lifecycle Management using Microsoft Entra ID

## Project Overview

This project demonstrates practical Identity and Access Management (IAM) operations using Microsoft Entra ID.

The project simulates employee identity management in an organization, including employee account provisioning, department-based security group management, and employee department transfers.

The implementation is divided into two phases using PowerShell, Microsoft Graph, and the Microsoft Entra admin center.

## Technologies Used

- Microsoft Entra ID (Free)
- Microsoft Entra Admin Center
- PowerShell 7
- Microsoft Graph PowerShell SDK
- Ubuntu Linux
- CSV (HR Employee Data)

## Project Implementation

### Phase 1: Employee Provisioning and Group Management

**Tools:** PowerShell 7 and Microsoft Graph PowerShell SDK.

Activities performed:

- Prepared fictional HR employee information in CSV format.
- Imported employee records using PowerShell.
- Processed employee information.
- Created employee accounts in Microsoft Entra ID.
- Created department-based security groups.
- Added employees to their respective department groups.
- Verified employee accounts and group memberships.

**Department Groups:**

- LAB-2026-Network
- LAB-2026-Cybersecurity

### Phase 2: Employee Lifecycle Management – Mover

**Tool:** Microsoft Entra Admin Center (Portal).

**Scenario:**

An employee transfers from the Network department to the Cybersecurity department.

Activities performed:

1. Located the employee account in Microsoft Entra ID.
2. Opened the employee profile.
3. Updated the employee department information.
4. Removed the employee from the existing Network group.
5. Added the employee to the Cybersecurity group.
6. Verified the updated group membership.

**Note:** The Mover process was performed manually through the Microsoft Entra admin center portal. PowerShell and Microsoft Graph automation were not used for this phase.

## Project Architecture

### Phase 1 – Provisioning

HR Employee CSV  
↓  
PowerShell 7  
↓  
Microsoft Graph PowerShell SDK  
↓  
Microsoft Entra ID  
↓  
Department Security Groups  
↓  
Employee Group Membership

### Phase 2 – Mover

Microsoft Entra Admin Center  
↓  
Employee Department Transfer  
↓  
Remove Previous Group Membership  
↓  
Add New Department Group Membership  
↓  
Verify Changes

## Project Status

| Component | Status |
|---|---|
| HR Employee CSV Preparation | Completed |
| Employee Account Provisioning | Completed |
| Department Security Group Creation | Completed |
| Employee Group Assignment | Completed |
| Mover Process | Completed |
| Leaver Process | Not Implemented |

## Learning Outcomes

- Understanding Identity and Access Management fundamentals.
- Understanding Joiner and Mover lifecycle processes.
- Employee account provisioning.
- Microsoft Entra ID user administration.
- Department-based security group management.
- PowerShell and Microsoft Graph fundamentals.
- Employee department transfer through the Entra admin center.

## Screenshots

Screenshots documenting the practical implementation are included in the repository.

- Phase 1: Employee provisioning and group management.
- Phase 2: Employee department transfer (Mover).

###

This is a personal learning and portfolio project implemented using a Microsoft Entra ID Free test environment.

All employee records used in this project are fictional and created for demonstration purposes.
