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

<h3>Domain Controller</h3>
The domain consists of 2 user accounts:

- Clint Westwood - Domain Administrator - Used to allow Shuffle to authenticate to the DC
- Jenny Smith - Domain User - Our victim

  <img width="782" height="554" alt="ADUC" src="https://github.com/user-attachments/assets/d6d2a615-35a7-4ef4-9e58-5d747a34ea8f" />


<h3>Splunk</h3>
The Splunk Server ingests telemetry from both the Domain Controller and the Test Server. Therefore, I created an alert to detect all remote logins via RDP from IP Addresses outside of our private network. This alert also has an action that communicates with the Splunk Webhook in Shuffle when triggered. The alert is on a Cron schedule, checking every minute for new remote logins.

<img width="910" height="115" alt="Splunk Alert Query" src="https://github.com/user-attachments/assets/9b36dfc1-d089-48af-b226-eeaf635af29a" />
<img width="719" height="561" alt="Splunk Alert 1" src="https://github.com/user-attachments/assets/ad35f6f1-7f6f-40b8-8756-fdef1315a012" /> 
<img width="692" height="417" alt="Splunk Alert 2" src="https://github.com/user-attachments/assets/db986a0a-398e-4267-9b6a-8f4d547adfc8" />

<h3>Shuffle Server</h3>
Shuffle runs on the cloud by default, but this option leads to an MD4 Exception Error when trying to communicate with the Domain Controller via LDAP. Creating a separate Ubuntu Server on the internal network to be used as the Shuffle Runtime Location is a sufficient workaround for this issue. The Ubuntu server is configured to run Shuffle via Docker.




<img width="1024" height="61" alt="Shuffle Docker" src="https://github.com/user-attachments/assets/80fddae1-e412-4577-b35e-e34d3fb3745f" />


<h3>Shuffle Workflow</h3>
After the alert is triggered, the Shuffle Workflow begins:
<img width="1195" height="289" alt="Main Shuffle Workflow" src="https://github.com/user-attachments/assets/091d52cc-297c-4a52-8421-60dad1a99ba1" />

 
1. Splunk Webhook Trigger

  This webhook is on standby waiting for the alert to trigger. The alert is configured in Splunk with the generated Shuffle URL, passing every field of the event log to the workflow.
  
2. Slack Alert Notification

  The User ID, Time of the event, Source IP Address, and Alert Name are passed as arguments to create a post in our SOC's Slack Channel #alerts for visibilty to analysts.
  
3. User Input Email Subflow
   
   <img width="656" height="225" alt="Shuffle Subflow" src="https://github.com/user-attachments/assets/65c54864-2d6a-4831-8ef0-1e93dec0088d" />

  When this action starts, 2 frontend URLs are generated and passed to a later Email action the detects when the user clicks either link. These URLs as well as the passed User ID, Time of the event, Source IP Address, and Alert Name are used to contruct an email to our SOC Analyst email account. The email body consists of the revelant event field values, a link to Disable the victim user's account, and a link to Ignore the alert and take no further action.
  
  (Note: This subflow was created to bypass documented issues of the Email option in the User Input action)
  
4. Active Directory Disable

  If the analyst chooses to disable the account, this action Authenticates with our Domain Controller and disables the account of the victim.
  
5. Slack Disable Notification
   
  After the account is disabled, another post is made in the #alerts Slack channel to notify our SOC that the account has been disable due to being involved in the triggered alert.

<h2>Demonstration</h2>
Here is a video of the project in action:
https://youtu.be/oFGjJjPKbIE


