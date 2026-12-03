<h1>Hybrid Identity & Intune Endpoint Management Lab</h1>

<h2>Description</h2>
This project documents the integration of an on-premises Active Directory environment (`corp.lab`) with Microsoft Entra ID and Microsoft Intune to create a hybrid identity and modern endpoint management architecture. 
<br>
<br>
The objective was to synchronize on-premises user accounts to the cloud, enforce Zero Trust authentication via Conditional Access, configure Intune compliance and device configuration policies, and enroll a Windows 11 workstation directly into Microsoft Entra ID.
<br>
<br>
This lab demonstrates intermediate system administration skills including hybrid directory synchronization, PowerShell user attribute automation, MFA enforcement, and cloud-based mobile device management (MDM).
<br>
<br>


<h2>Utilities Used</h2>

- <b>Microsoft Entra ID (P1)</b> 
- <b>Microsoft Entra Connect Sync</b>
- <b>Microsoft Intune</b>
- <b>Active Directory Domain Services (AD DS)</b>
- <b>PowerShell</b>
- <b>Virtual Box</b>

<h2>Environments Used </h2>

- <b>Windows Server 2022 (DC01)</b>
- <b>Windows 11 Pro (WS02)</b>
- <b>Microsoft 365 Business Premium Tenant</b>
- <b>Hybrid Identity (Password Hash Synchronization & Seamless SSO)</b>

<h2>Walk-through:</h2>
<br>
<p align="center">
1. Provisioned a Microsoft 365 Business Premium tenant (<tenant>.onmicrosoft.com) and created a cloud-only Global Administrator break-glass account to prevent administrative lockouts. <br />
 <br>
 <br>
<img src="https://github.com/user-attachments/assets/80ce536f-eec3-4900-b434-a79970bae548" height="80%" width="80%" alt="Launch VMs"/>
<br />
<img src="https://github.com/user-attachments/assets/73ca5536-38bf-469f-b5c6-e49eabbbe810" height="80%" width="80%" alt="Launch VMs"/>
<br />
<br />
2. Added `<tenant>.onmicrosoft.com` as an Alternative UPN Suffix in Active Directory Domains and Trusts on DC01. <br />
 <br>
 <br>
<img src="https://github.com/user-attachments/assets/237ffabb-c71a-4fcc-8b98-c90e42b508da" height="80%" width="80%" alt="Launch VMs"/>
<br />
<br />
3. Executed a PowerShell script on DC01 to bulk-update the User Principal Name (UPN) suffix and set the `Country` (`US`) usage location attribute across all 20 users in the `Staff` OU (`HR`, `IT`, and `Sales`). <br />
 <br>
<img src="https://github.com/user-attachments/assets/d149550d-a19e-489f-89e5-6737a48ad888" height="80%" width="80%" alt="Launch VMs"/>
 <br>
<br />
<br />
4. Installed and configured Microsoft Entra Connect Sync on DC01 using Password Hash Synchronization, scoping OU filtering exclusively to the `Staff` OU to keep built-in and service accounts isolated on-premises. <br />
 <br>
 <br>
<img src="https://github.com/user-attachments/assets/ae29bcfa-57c7-4253-9d27-06064798525d" height="80%" width="80%" alt="Launch VMs"/>
 <br>
<br />
<br />
5. Verified on-premises user synchronization in the Microsoft 365 Admin Center and assigned Microsoft 365 Business Premium licenses to test users. <br />
 <br>
 <br>
<img src="https://github.com/user-attachments/assets/80d9c288-6b48-40eb-972b-385f2e243298" height="80%" width="80%" alt="Server Network"/>
<br />
<img src="https://github.com/user-attachments/assets/b43c0ea7-4641-48c1-923d-7d39d44e5635" height="80%" width="80%" alt="Server Network"/>
 <br>
<br />
<br />
6. Configured Microsoft Intune MDM auto-enrollment scope in Entra ID for all licensed users. <br />
 <br>
 <br>
<img src="" height="80%" width="80%" alt="Server Network"/>
 <br>
<br />
<br />
7. Created and enabled a Conditional Access policy (`CA01 - Require MFA for All Users`) requiring multifactor authentication across all cloud apps while excluding emergency break-glass admin accounts. <br />
 <br>
 <br>
<img src="https://github.com/user-attachments/assets/ddce4a74-ac2b-41df-8c88-33c3af167d8c" height="80%" width="80%" alt="Server Network"/>
 <br>
<br />
<br />
8. Created an Intune Windows compliance policy (`WIN11 - Corporate Compliance Baseline`) enforcing BitLocker encryption, Secure Boot, Windows Defender Antivirus, Firewall, and password complexity. <br />
 <br>
 <br>
<img src="https://github.com/user-attachments/assets/20b44640-717b-439e-90f9-188c4ad355dc" width="80%" alt="Active Directory"/>
 <br>
<br />
<br />
9. Deployed an Intune Settings Catalog configuration profile (`WIN11 - OneDrive Auto-Sign-In`) to silently sign in users to OneDrive and redirect Windows known folders. <br/>
 <br>
 <br>
<img src="https://github.com/user-attachments/assets/c03ba624-abd5-470d-baa8-214a51ff5e8d" height="80%" width="80%" alt="DNS reverse Lookup"/>
 <br>
<br />
<br />
10. Joined the Windows 11 client VM (`WS02`) directly to Microsoft Entra ID using a synced `corp.lab` user account, completing MFA registration and automatic Intune MDM enrollment.  <br/>
 <br>
 <br>
<img src="https://github.com/user-attachments/assets/9c2c1acf-352d-4513-8b5f-b728289683d3"  height="80%" width="80%" alt="DNS Forward Lookup"/>
 <br>
<img src="https://github.com/user-attachments/assets/938185e3-7ced-4391-8919-b51d22e797ba" height="80%" width="80%" alt="DNS reverse Lookup"/>
 <br>
<br />
<br />
11. Verified cloud join and MDM enrollment status locally on `WS02` using `dsregcmd /status` and confirmed the device reported as **Compliant** in the Microsoft Intune Admin Center. <br/>
 <br>
 <br>
<img src="https://github.com/user-attachments/assets/3abf43e3-26fe-427a-86aa-e08b73a43298" height="80%" width="80%" alt="Static IPv4"/>
 <br>
<br />
<br />

<!--
 ```diff
- text in red
+ text in green
! text in orange
# text in gray
@@ text in purple (and bold)@@
```
--!>
