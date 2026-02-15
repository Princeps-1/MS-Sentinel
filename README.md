<img width="531" height="336" alt="image" src="https://github.com/user-attachments/assets/ac30ce82-594e-4d2d-bf36-232fcb2ea48d" /># MS-Sentinel Incident Response & Security Operations Project

## Overview 🌐
Simulate and respond to a cloud security incident using Microsoft Sentinel

## Scenario :suspect:
Determine if login attempts are of a malicious or benign nature.

## Tools Used 🔧

- MS Sentinel
- Azure AD
- Log Analytics
- KQL

## Creating the detection rules 🧑‍🍳
This was done in Sentinel > Analytics > Create Scheduled Query Rule

The next part was very interesting, especially for a beginner. I had to create a KQL query from scratch that would capture this data from the Virtual Machine:

_SecurityEvent
| where EventID == 4625
| summarize Failedattempts = count() by Account, Computer, bin(TimeGenerated, 3m)
| where Failedattempts >=2
| extend AccountName = tostring(Account), HostName = tostring(Computer)_

A simple KQL script, but a useful one nonetheless. 

    <img width="1460" height="621" alt="Creating New Analytics Rule in Sentinel" src="https://github.com/user-attachments/assets/5a5cd345-84c3-45b1-9438-aba4eca697ce" />

    <img width="1028" height="615" alt="image" src="https://github.com/user-attachments/assets/f97eec55-c01b-4d42-82d8-6def3beca229" />

However, I realised at this point that I need to check my Data Connectors otherwise no logs will be sent. After searching, I found the correct Data Connector:

    <img width="1392" height="571" alt="image" src="https://github.com/user-attachments/assets/5e22e267-805f-4704-b0cd-1313b4b7ae58" />

Now the rule should be functioning and should trigger when the condition is met.

## Simulating the Incident

I loaded up the virtual machine using Windows' Remote Desktop Connection app and attempted to connect to it using a real account name, but the wrong password. 

    <img width="531" height="336" alt="image" src="https://github.com/user-attachments/assets/16aea0d7-f504-41a9-ae1d-c0f899ca268a" />

As mentioned in my rule above, I had to incorrectly type in the password at least 3 times to trigger the rule.

## Detection & Triage

Checking my Sentinel logs I see the following:

    <img width="1236" height="87" alt="image" src="https://github.com/user-attachments/assets/f4a76cb3-2398-446c-bc41-7ebc5154d158" />

I have received an alert to an incident that has been created due to said rule
    <img width="1575" height="862" alt="image" src="https://github.com/user-attachments/assets/d5cd6ea9-0f28-49ec-8fd6-1f3498c85f88" />

    <img width="1226" height="857" alt="image" src="https://github.com/user-attachments/assets/ab66cd9b-e959-413b-ae80-a6f66f9d80ad" />

Using the above logs, I know that this was an error on my part. I typed in the wrong credentials too many times. As a result, I can mark this as 'Not Malicious' and close the incident. 
Despite this not being malicious, the rule has worked successfully and aggregated the logs properly. 

    <img width="602" height="870" alt="image" src="https://github.com/user-attachments/assets/6b866e34-b951-4a1d-9ed0-9279c24b6f55" />

    <img width="396" height="861" alt="image" src="https://github.com/user-attachments/assets/ae34553a-84ea-41e1-9930-2573491abc8f" />

After some time, I receive a similar alert that shows that there has been an attempt to login to the account 'Admin' which is not an account I have created. They even attempted to login as '-' before attempting the admin account.

    <img width="1222" height="110" alt="Sentinel Logs - Simulating Admin login" src="https://github.com/user-attachments/assets/dd66ed9c-1a56-4125-b3aa-330fc482b522" />

Since I cannot disable an account that does not exist nor can I find the IP of the user who attempted to do this, I will reset the credentials on 'Bigman' account to ensure the safety of it. I also checked 'Defender for Cloud' for any recommendations post incident to ensure that my configurations are secure and that the security posture of my network has not been affected.
Ordinarily, I would block the malicious IP from accessing the VM via the following:

    <img width="1270" height="491" alt="image" src="https://github.com/user-attachments/assets/564fefc2-7d1c-40b4-8bda-a171391cf270" />

    <img width="980" height="477" alt="image" src="https://github.com/user-attachments/assets/440f0264-4868-433b-9abe-f83f7159ca38" />

Defender for Cloud only had Low recommendations and no alerts after changing the password

    <img width="527" height="322" alt="image" src="https://github.com/user-attachments/assets/7c476c6f-3cb7-4868-9395-ef9a7788fd46" />

## Post Incident Review

The Root Cause of this comes from allowing outside access to my VM, but this is necessary for the work I am currently carrying out. 
The Lessons Learned were that early detection is King in the world of Cloud Security. Having rules set up that are both detailed, accurate and most importantly, pertinent can give me the edge in keeping my systems safe.

I reset my password for the 'Bigman' account since that is the only active one and I wanted to be as safe as possible. I also sweeped through my VM to ensure I had implemented the best security practices and confirmed this using Defender for Cloud.

### Preventive Recommendations

Two suggestions here: 

1. Be more proactive and lookout for any patterns here that may lead to further incidents
2. Build a dashboard using Sentinel Workbooks to aid in this endeavour.

To elucidate, here is the dashboard I created:

    <img width="1492" height="631" alt="image" src="https://github.com/user-attachments/assets/13d8b2f8-d097-42d7-b008-d8304aad91b7" />

    <img width="1590" height="832" alt="image" src="https://github.com/user-attachments/assets/2f481402-247e-40e1-a966-8d84b2fe90e9" />

This dashboard will allow me to track trends over time by visually displaying any failed logins to the VM. It will track for the last 14 days and will allow myself and my team with a cursory glance to determine our situation.
In the future I will create a dashboard for Incident Resolution times that will strengthen my ability to react to incidents both quickly and accurately.

