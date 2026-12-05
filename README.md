# Active-Directory-Automation-Lab
In this project I created a Active Directory Domain that can follow my Shuffle SOAR workflow to take automated remediation steps triggered from Splunk Alerts.

<h2>System Overview</h2>
<img width="1333" height="749" alt="Active Directory 2 0 drawio" src="https://github.com/user-attachments/assets/d5f45d57-2396-4027-8cb3-74f1f5608b54" />




When a suspicious login occurs for any machine on the domain, an alert is triggered in Splunk, creating a Slack post identifying the relevant login information. A email is then sent to the SOC Analyst prompting them to either disable the account or ignore the alert. If the analyst chooses to disable the account, the Domain Controller disables the account and a Slack post is made notifying the analyst that the account has been disabled.


<img width="1336" height="353" alt="VMs" src="https://github.com/user-attachments/assets/b4b6380e-aab2-415a-a20a-2fd1fda1762e" />

This domain consists of the following virtual machines created in the Vultr Cloud:
- Windows 2022 Active Directory Domain Controller
- Windows 2022 Test Server
- Ubuntu 22.04 Splunk Server
- Ubuntu 24.04 LTS Server running as my Shuffle Runtime Location via Docker
