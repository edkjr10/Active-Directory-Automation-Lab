# Active-Directory-Automation-Lab
In this project I created a Active Directory Domain that can follow my Shuffle SOAR workflow to take automated remediation steps triggered from Splunk Alerts.

<h2>System Overview</h2>
<img width="1333" height="749" alt="Active Directory 2 0 drawio" src="https://github.com/user-attachments/assets/d5f45d57-2396-4027-8cb3-74f1f5608b54" />




When a suspicious login occurs for any machine on the domain, an alert is triggered in Splunk, creating a Slack post identifying the relevant login information. A email is then sent to the SOC Analyst prompting them to either disable the account or ignore the alert. If the analyst chooses to disable the account, the Domain Controller disables the account and a Slack post is made notifying the analyst that the account has been disabled.


<img width="1336" height="353" alt="VMs" src="https://github.com/user-attachments/assets/b4b6380e-aab2-415a-a20a-2fd1fda1762e" />

This domain consists of the following virtual machines created in the Vultr Cloud all a part of the same VPC:
- Windows 2022 Active Directory Domain Controller
- Windows 2022 Test Server
- Ubuntu 22.04 Splunk Server
- Ubuntu 24.04 LTS Server running as my Shuffle Runtime Location via Docker

<h2>How It Works</h2>
Other than the email and Slack accounts created specifically for this project, let's go over each part of the system to better understand how it works.

<h3>Splunk</h3>
The Splunk Server ingests telemetry from both the Domain Controller and the Test Server. Therefore, I created an alert to detect all remote logins via RDP from IP Addresses outside of our private network. This alert also has an action that communicates with the Splunk Webhook in Shuffle when triggered. The alert is on a Cron schedule, checking every minute for new remote logins.

(Insert Splunk Alert Screenshots)

<h3>Shuffle Workflow</h3>
After the alert is triggered, the Shuffle Workflow begins:

 
1. Splunk Webhook Trigger

  This webhook is on standby waiting for the alert to trigger. The alert is configured in Splunk with the generated Shuffle URL, passing every field of the event log to the workflow.
  
2. Slack Alert Notification

  The User ID, Time of the event, Source IP Address, and Alert Name are passed as arguments to create a post in our SOC's Slack Channel #alerts for visibilty to analysts.
  
3. User Input Email Subflow
   
  When this action starts, 2 frontend URLs are generated and passed to a later Email action the detects when the user clicks either link. These URLs as well as the passed User ID, Time of the event, Source IP Address, and Alert Name are used to contruct an email to our SOC Analyst email account. The email body consists of the revelant event field values, a link to Disable the victim user's account, and a link to Ignore the alert and take no further action.
  
  (Note: This subflow was created to bypass documented issues of the Email option in the User Input action)
  
4. Active Directory Disable

  If the analyst chooses to disable the account, this action Authenticates with our Domain Controller and disables the account of the victim.
  
5. Slack Disable Notification
   
  After the account is disabled, another post is made in the #alerts Slack channel to notify our SOC that the account has been disable due to being involved in the triggered alert.

