# Active Directory Identity and Access Management (IAM) Lab

I built a Windows domain for 15 fictional employees across HR, Finance and IT. When I transferred Emma from HR to Finance, I had two things to check. Could she work in the Finance share? Could she still open the HR share?

I signed her out of Windows 11, updated her account on the domain controller, then signed her back in and tried both paths. Here’s what I saw on CLIENT01.

| Before the transfer | After the transfer |
|---|---|
| ![Emma opens the HR share](HR-Access-Allowed-Emma.png) | ![Emma is denied access to HR](Mover-Emma-HR-Access-Revoked.png) |
| Emma could open `\\DC01\HR`. | HR denied access. [Finance opened successfully.](Mover-Emma-Finance-Access-Granted.png) |

Testing only the new share would have missed a common transfer mistake: leaving the old access in place.

## What gave Emma access?

I moved Emma’s account from the HR organizational unit (OU) to Finance and updated her department and job title. The OU told me where to find her account. To see why she could open a folder, I had to follow her group memberships all the way to the permissions on the share.

```mermaid
flowchart LR
    E["emma.wilson"] -->|member of| G["GG_Finance_Users"]
    G -->|member of| D["DL_FinanceShare_Modify"]
    D -->|Change| S["Finance share"]
    D -->|Modify| F["Finance folder on disk"]
```

I used the same pattern for all three departments. I assigned employees to global groups and put those groups inside domain local groups that held permissions (AGDLP). For Emma’s transfer, I removed her from `GG_HR_Users` and added her to `GG_Finance_Users`. I left the folder permissions alone.

| Share | Global group | Domain local group | Permissions I checked |
|---|---|---|---|
| `\\DC01\HR` | `GG_HR_Users` | `DL_HRShare_Modify` | [SMB Change and NTFS Modify](Baseline-Permissions-HR.png) |
| `\\DC01\Finance` | `GG_Finance_Users` | `DL_FinanceShare_Modify` | [SMB Change and NTFS Modify](Baseline-Permissions-Finance-IT.png) |
| `\\DC01\IT` | `GG_IT_Users` | `DL_ITShare_Modify` | [SMB Change and NTFS Modify](Baseline-Permissions-Finance-IT.png) |

I checked [who belonged to each department](Department-Group-Membership.png) separately from [which groups held access](Access-Group-Nesting.png). I removed inherited general Users access and CREATOR OWNER entries from the departmental folders and kept NTFS Full Control for SYSTEM and Administrators.

## Where my provisioning run stopped

I created Emma and Liam in Active Directory Users and Computers, then used PowerShell to create 13 more fictional employees. The first problem was a mismatch between the Finance group name my script expected and the group I had created.

I compared `Name` and `SamAccountName`, corrected the existing group and ran the provisioning steps again. That exposed a second problem. Lucas Adams already had an account, but it was disabled. My duplicate check could tell me the account existed. It couldn’t tell me whether Lucas was ready to sign in.

I reset his temporary password, enabled the account and required a password change at first sign-in. I then checked his account status and Finance membership. The [final inventory](Employee-Accounts-Status.png) shows 15 accounts, 14 enabled and one intentionally disabled after the offboarding test.

## What I tested from CLIENT01

| Employee | Test | Result |
|---|---|---|
| Emma Wilson | Work with files before and after the transfer | I created, edited, renamed and deleted a test file in HR before the transfer. After signing in again, I could modify files in Finance and could no longer open HR. |
| Liam Carter | Open HR as a Finance employee | [Access denied](HR-Access-Denied-Liam.png) |
| James Young | Try all three shares as an IT employee | [IT opened](IT-Access-Allowed-James.png). [HR](IT-James-HR-Access-Denied.png) and [Finance](IT-James-Finance-Access-Denied.png) both denied access. |
| Liam Carter | Sign in after offboarding | I [checked the sign-in name](Leaver-Liam-Login-Identity.png) and [Windows blocked the new sign-in](Leaver-Liam-Login-Blocked.png) while DC01 was online. |

### Reading Liam’s account status

I signed Liam out, disabled his account and removed his Finance membership. I [checked the account in AD](Leaver-Liam-Disabled-And-Groups-Removed.png). A shorter version of my query returns the fields I needed.

```powershell
Get-ADUser -Identity liam.carter -Properties Department, MemberOf |
    Select-Object SamAccountName, Enabled, Department, MemberOf
```

Two fields in the output needed context. Liam’s department was blank, so I used his previous group membership and the lab assignment to identify him as a Finance employee. The empty `MemberOf` field also left out his primary group, Domain Users. The conclusion I could support was that his account was disabled and his Finance membership was gone.

I tested a fresh online sign-in. I didn’t test cached offline credentials or the lifetime of existing sessions and tickets. The screenshots capture selected results from the manual file tests.

## Lab setup

I ran two VirtualBox VMs on the `IAM-Lab` NAT network (`192.168.50.0/24`). To fit the lab on one PC, DC01 hosted both Active Directory and the departmental shares.

| Host | OS | Address | Role |
|---|---|---|---|
| DC01 | Windows Server 2025 Standard Evaluation | `192.168.50.10` | AD DS, DNS and SMB |
| CLIENT01 | Windows 11 Enterprise Evaluation | `192.168.50.20` | Domain-joined workstation for access tests |

[Directory structure](AD-OU-Structure.png) · Domain `corp.tek-lab.test` · Gateway `192.168.50.1` · DNS forwarder `1.1.1.1`

CLIENT01 used DC01 for DNS. I checked DC01’s address, the LDAP service record on port 389 and external name resolution.

<details>
<summary>Windows setup troubleshooting</summary>

CLIENT01 initially showed a black screen before Windows Setup. In `VBox.log`, EFI progress stopped at `DXE_AP` while VirtualBox was using the Windows hypervisor. After I changed the VM from two virtual CPUs to three, Setup started. I kept that configuration for the lab. I couldn't isolate the cause of the original hang.

</details>

## Follow-up work

- [Access review and remediation](https://github.com/TEKKKKK/ad-access-review-remediation-lab) — I deliberately gave Emma her old HR membership back and checked whether she could actually open the share.
- [Security monitoring with Wazuh](https://github.com/TEKKKKK/ad-security-monitoring-wazuh-lab) — I used the domain controller’s event log to find who changed her membership and when.
