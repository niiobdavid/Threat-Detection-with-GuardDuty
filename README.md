<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Threat Detection with GuardDuty

**Project Link:** [View Project](https://nextwork.ai/projects/d3694045-8dc9-5910-99bc-061c82f1bccd)

**Author:** Nii OB

## Video Demonstration

- ### [YouTube: Threat Detection with AWS GuardDuty](https://youtu.be/e95qmxyx0mc)
---

## Introducing Today's Project!

### ✍️ What are we here to do today?

In this project, I will demonstrate how to use a Machine-Learning-powered tool called GuardDuty. \
I'll use GuardDuty to detect attacks that happen to an insecure web app I've deployed. I'm doing this project to learn more about AWS' AI services.

### ✍️ What are we doing in this step?

In this step, I will deploy an insecure web app using a CloudFormation template. Deployment takes about 10 minutes so it'll be a bit of waiting and going through the created resources.

### Tools and concepts

The services I used were GuardDuty, CloudFormation, S3 and CloudShell. Key concepts I learnt include SQL + command injection, using Linux commands like wget, cat, jq and malware protection.

### Project reflection

This project took me approximately 2 hours. The most challenging part was gaining access to the victim's AWS environment using a profile. It was most rewarding to reveal the victim's protected file as the attacker.

I did this project today to learn about threat detection and GuardDuty + techniques like SQL/command injection. This project certainly met our expectations and was a good challenge!

## Project Setup

To set up for this project, I deployed a CloudFormation template that launches an insecure web app (OWASP Juice Shop). The three main components are the web app infrastructure, an S3 bucket and GuardDuty protecting the environment.

The web app deployed is called OWASP Juice Shop. To practice my GuardDuty skills, I will attack the Juice Shop, then visit the GuardDuty console to detect and analyze its findings, to see if it picks up on my attack against the web app.

GuardDuty is an AI-powered threat detection service, which means it is designed to help find any security attacks or vulnerabilities that affect the AWS resources/ environment. Once abnormal behaviour is detected, it'll be my responsibility to investigate.

![Project Setup](https://nextwork.ai/genuine_navy_mysterious_monkey/uploads/d3694045-8dc9-5910-99bc-061c82f1bccd_n1o2p3q4)

### ✍️ What are we doing in this step?

In this step, I will access the web app I've deployed. Next, I'll use a hacking technique to bypass the web app's login page.

![Project Setup](https://nextwork.ai/genuine_navy_mysterious_monkey/uploads/d3694045-8dc9-5910-99bc-061c82f1bccd_d7e8f9g0)

## SQL Injection

The first attack I performed on the web app is SQL injection, which means injecting malicious SQL code that manipulates a result from the web app. SQL injection is a security risk because it can let attackers bypass logins or edit/delete data.

My SQL injection attack involved entering the code \`' or 1=1;--\` into the email field of the web app's login page. This means the login query will always evaluate to true (i.e. my database is manipulated into telling the web app that this login exists).

### ✍️ What are we doing in this step?

In this step, I will use a 2nd hacking technique to expose some credentials that gets me access to the web app host's AWS environment.

![SQL Injection](https://nextwork.ai/genuine_navy_mysterious_monkey/uploads/d3694045-8dc9-5910-99bc-061c82f1bccd_h1i2j3k4)

## Command Injection

Next, I used command injection, which is a technique that manipulates the web app's web server to run code that has been entered eg. in a form. The Juice Shop web app is vulnerable to this because it does not sanitize user inputs.

To run command injection, I entered a Javascript code in the username field of the web app's admin console. The script tells the web server to expose the server's IAM credentials and save them in a publicly accessible JSON file.

![Command Injection](https://nextwork.ai/genuine_navy_mysterious_monkey/uploads/d3694045-8dc9-5910-99bc-061c82f1bccd_t3u4v5w6)

## Attack Verification

To verify the attack's success, I visited the publicly exposed credentials file (i.e. credentials.json). The credentials page showed me access keys that represent my EC2 instance's access to the developer's AWS environment. I can use those keys to get the same level of access.

### ✍️ What are we doing in this step?

In this step, I will enter the developer's AWS environment using the credentials I've just stolen from the EC2 instance running this web app. Once inside the environment, I will also steal the data that's been stored in an S3 bucket.

![Attack Verification](https://nextwork.ai/genuine_navy_mysterious_monkey/uploads/d3694045-8dc9-5910-99bc-061c82f1bccd_x7y8z9a0)

## Using CloudShell for Advanced Attacks

The attack continues in CloudShell because this is a command-line tool I can use to run AWS commands that use the credentials I've stolen. CloudShell is now my medium for doing suspicious things like stealing data from an S3 bucket.

In CloudShell, I used wget to download the exposed credentials file into the CloudShell environment. Next, I ran a command using cat and jq to read the downloaded file and format it nicely so the credentials (JSON) is easy to understand.

I then set up a profile called 'stolen', to store and save all of the stolen credentials. I had to create a new profile because the hacker doesn't inherently have access to the victim's AWS environment. I'll need to use the profile to switch permission settings.

![Using CloudShell for Advanced Attacks](https://nextwork.ai/genuine_navy_mysterious_monkey/uploads/d3694045-8dc9-5910-99bc-061c82f1bccd_j9k0l1m2)

### ✍️ What did you do using the 'stolen' profile?

Using the stolen profile, I copied an object inside the victim's S3 bucket. The attack was complete when I successfully opened the file and verified that I've just unlocked secret information. There's been a data leak!

### ✍️ What are we doing in this step?

In this step, I will visit my GuardDuty console to verify whether it detected the attacker's suspicious activity.

## GuardDuty's Findings

After performing the attack, GuardDuty reported a finding within 15 minutes. Findings are notifications from GuardDuty that something suspicious has happened, and they give you additional details about the who/what/when of the attack.

GuardDuty's finding was called UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration.InsideAWS, which means credentials belonging to an EC2 instance in my environment were being used in another account. Anomaly detection was used because this was unusual behaviour.

GuardDuty's detailed finding reported the S3 bucket that was affected, the action that was done using the stolen credentials (GetObject), and the EC2 instance whose credentials were leaked. The IP address and location of the bad actor were also available.

![GuardDuty's Findings](https://nextwork.ai/genuine_navy_mysterious_monkey/uploads/d3694045-8dc9-5910-99bc-061c82f1bccd_v1w2x3y4)

## Extra: Malware Protection

For my project extension, I enabled Malware Protection for my S3. Malware is a file that contains threats eg. opening the file will cause a data breach or a deletion of resources in the environment.

To test Malware Protection, I uploaded an EICAR test file into a protected bucket. The uploaded file won't actually cause damage because the test file is only designed to alert antivirus software.

Once I uploaded the malware file, GuardDuty instantly triggered a finding called 'Object:S3/MaliciousFile'. This verified that GuardDuty could successfully detect malware. It also mentioned that the threat type is EICAR-Test-File which means no a virus).

![Extra: Malware Protection](https://nextwork.ai/genuine_navy_mysterious_monkey/uploads/d3694045-8dc9-5910-99bc-061c82f1bccd_sm42x3y4)
