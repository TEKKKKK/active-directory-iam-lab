# Active Directory Identity & Access Management Lab

A hands-on home lab demonstrating employee account provisioning,
department transfers, account deactivation, and group-based access
control in a Windows domain environment.

## Project Overview

Built an Active Directory environment for a fictional organization
with HR, Finance, and IT departments. Configured 15 simulated employee
accounts and validated access to departmental SMB shares from a
domain-joined Windows client.

The lab demonstrates:

- User provisioning with Active Directory and PowerShell
- Organizational Unit (OU) design
- Global and Domain Local security group nesting
- NTFS and SMB share permissions
- Joiner, mover, and leaver workflows
- Positive and negative access testing
- DNS configuration and domain service discovery

## Environment

| Component | Configuration |
|---|---|
| Virtualization | Oracle VirtualBox |
| Domain controller | DC01 — Windows Server 2025 Standard Evaluation, Desktop Experience |
| Client | CLIENT01 — Windows 11 Enterprise Evaluation |
| AD domain | corp.tek-lab.test |
| Virtual network | IAM-Lab — NAT Network |
| Network | 192.168.50.0/24 |
| Gateway | 192.168.50.1 |
| DC01 address | 192.168.50.10 |
| CLIENT01 address | 192.168.50.20 |
| Client DNS | 192.168.50.10 |
| DNS forwarder | 1.1.1.1 |

All accounts, departments, and business scenarios are fictional.

## Directory Structure

The IAM-Lab OU contains:

- Employees
  - HR
  - Finance
  - IT
- Groups
- Workstations

The Workstations OU was created for organizational use; its presence
does not by itself demonstrate that CLIENT01 was moved into it.

Final employee account inventory:

| Status | Accounts |
|---|---:|
| Enabled | 14 |
| Disabled | 1 |
| Total | 15 |

Liam Carter was retained as a disabled account after the leaver test.
His Department attribute was left blank; his Finance affiliation was
defined by the lab scenario and previous group membership.

## Access Control Design

Used the AGDLP pattern:

**Accounts → Global groups → Domain Local groups → Permissions**

| Department | Employee group | Permission group | Share |
|---|---|---|---|
| HR | GG_HR_Users | DL_HRShare_Modify | `\\DC01\HR` |
| Finance | GG_Finance_Users | DL_FinanceShare_Modify | `\\DC01\Finance` |
| IT | GG_IT_Users | DL_ITShare_Modify | `\\DC01\IT` |

For each departmental folder:

- Granted the department's Domain Local group NTFS Modify permission.
- Granted the same group SMB share Change permission.
- Retained NTFS Full Control for SYSTEM and Administrators.
- Removed inherited general Users access and CREATOR OWNER entries.
- Applied permissions to the folder, subfolders, and files.
- Assigned employee access through group membership rather than
  individual user permission entries.

IT department membership did not grant administrative privileges or
access to HR and Finance data.

## User Lifecycle Scenarios

### Joiner: Provision an Employee

Created employee accounts with department-specific OU placement and
Global group membership. Required password changes at first logon.

Created Emma and Liam through the management console, then used
PowerShell to provision 13 additional accounts. The provisioning
workflow checked for existing accounts to avoid duplicate creation.

### Mover: Transfer Emma from HR to Finance

1. Signed Emma out of CLIENT01.
2. Removed her from GG_HR_Users.
3. Updated her department and job title.
4. Moved her account from the HR OU to the Finance OU.
5. Added her to GG_Finance_Users.
6. Signed in again to obtain a new logon token.
7. Verified that HR access was denied and Finance access was allowed.

Moving an account between OUs did not grant or revoke file access.
Security group membership controlled that access.

### Leaver: Disable Liam's Account

1. Confirmed normal sign-in before the change.
2. Signed Liam out.
3. Disabled his AD account.
4. Removed his Finance group membership.
5. Attempted a new sign-in while DC01 was online.
6. Confirmed the account-disabled sign-in message.
7. Queried AD to verify Enabled: False and removal of department groups.

The MemberOf query did not list the primary group, Domain Users.
An empty MemberOf result was not treated as proof of no group
membership whatsoever.

## Validation Results

| Test | Expected result | Observed result |
|---|---|---|
| Resolve DC01 from CLIENT01 | 192.168.50.10 | Passed |
| Query AD LDAP SRV record | DC01, LDAP port 389 | Passed |
| Resolve an external hostname through DC01 | DNS response | Passed |
| Emma accesses HR before transfer | Allow | Passed |
| Emma creates, edits, renames, and deletes an HR file | Allow | Passed |
| Liam accesses HR as a Finance employee | Deny | Passed |
| Emma accesses HR after transfer | Deny | Passed |
| Emma accesses and modifies files in Finance after transfer | Allow | Passed |
| Liam attempts a new online sign-in after deactivation | Block | Passed |
| James accesses and modifies files in IT | Allow | Passed |
| James accesses HR | Deny | Passed |
| James accesses Finance | Deny | Passed |
| Review all three share and NTFS permission sets | Match department access design | Passed |

File operations were performed manually during the lab. Screenshots
show selected account identities, access outcomes, and configuration
states; they do not capture every individual file operation.

## Evidence

Screenshots are stored in the repository root. Selected evidence:

- [Directory structure](AD-OU-Structure.png)
- [Employee account inventory](Employee-Accounts-Status.png)
- [Department group membership](Department-Group-Membership.png)
- [Security group nesting](Access-Group-Nesting.png)
- [HR permissions](Baseline-Permissions-HR.png)
- [Finance and IT permissions](Baseline-Permissions-Finance-IT.png)
- [Emma's HR access before transfer](HR-Access-Allowed-Emma.png)
- [Emma's HR access revoked](Mover-Emma-HR-Access-Revoked.png)
- [Emma's Finance access granted](Mover-Emma-Finance-Access-Granted.png)
- [Liam's account disabled and groups removed](Leaver-Liam-Disabled-And-Groups-Removed.png)
- [Liam's sign-in blocked](Leaver-Liam-Login-Blocked.png)
- [James's IT access](IT-Access-Allowed-James.png)
- [James denied HR access](IT-James-HR-Access-Denied.png)
- [James denied Finance access](IT-James-Finance-Access-Denied.png)

| Area | Evidence filenames |
|---|---|
| Directory structure | AD-OU-Structure |
| Account inventory | Employee-Accounts-Status |
| Employee group membership | Department-Group-Membership |
| Security group nesting | Access-Group-Nesting |
| Permission baseline | Baseline-Permissions-HR; Baseline-Permissions-Finance-IT |
| HR access tests | HR-Access-Allowed-Emma; HR-Access-Denied-Liam |
| Department transfer | Mover-Emma-HR-Access-Revoked; Mover-Emma-Finance-Access-Granted |
| Leaver workflow | Leaver-Liam-Login-Identity; Leaver-Liam-Login-Blocked; Leaver-Liam-Disabled-And-Groups-Removed |
| IT access tests | IT-Access-Allowed-James; IT-James-HR-Access-Denied; IT-James-Finance-Access-Denied |

Filenames are listed without extensions to accommodate the uploaded
image format. Historical screenshots represent different stages of
the lab, not simultaneous account states.

## Troubleshooting

### CLIENT01 Black Screen Before Windows Setup

- Observed a persistent black screen before the Windows installer.
- Reviewed VBox.log and found EFI progress stopping at DXE_AP while
  VirtualBox used the Windows hypervisor execution path.
- Compared the symptoms with a reported VirtualBox issue.
- Changed CLIENT01 from two virtual CPUs to three.
- Confirmed that Windows Setup subsequently started.

This was a successful workaround in this environment, not a proven
fix for every VirtualBox black-screen issue.

### Finance Group Naming Mismatch

- Bulk provisioning stopped because the expected Finance group name
  did not match the existing group's name.
- Queried Name and SamAccountName to identify the mismatch.
- Standardized the existing group's names without recreating it.
- Reran provisioning and verified membership.

### Partially Provisioned Account

- Found an existing Lucas Adams account in a disabled state.
- Reset its temporary password, enabled it, and required a password
  change at next logon.
- Reran provisioning and verified the final account and group state.

## Scope and Limitations

This is a small, single-domain-controller learning environment.

- Departmental file shares were hosted on DC01 to reduce lab resource
  requirements. Production environments should separate these roles
  according to their security and availability requirements.
- Group Policy configuration, MFA, Entra ID, SIEM integration, and
  automated approval workflows were not implemented.
- User access tests covered representative accounts, not every
  possible account-and-share combination.
- Leaver testing verified a new online sign-in after sign-out.
  Existing session termination, cached offline sign-in, and ticket
  revocation were not tested.
- DNS checks were completed during the lab; the final screenshot
  collection focuses on identity and access controls.

## Skills Demonstrated

Active Directory Domain Services · DNS · Windows Server ·
Windows 11 · PowerShell · User Provisioning · Security Groups ·
NTFS Permissions · SMB Permissions · Least Privilege ·
Joiner/Mover/Leaver Workflows · Access Validation · Troubleshooting
