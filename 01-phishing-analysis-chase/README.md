# Case 01: Chase Phishing Email (sample1.eml)

**Result:** Phishing (true positive)
**Fake brand:** Chase
**Bad link:** dsgo[.]to
**Attachments:** none
**Source:** sample from the TCM Security SOC 101 course. I checked it in an isolated Linux VM.

## What happened
The email said it was from Chase. It told the customer their account was blocked because of "unusual activity" and asked them to click a button called "Reactivate Your Account".

## What I checked

| Item | What I found |
|---|---|
| Subject | Your Bank Account has been blocked due to unusual activities |
| Sent (UTC) | Wed, 01 May 2024, 20:04 |
| From (shown) | alerts[@]chase[.]com |
| Reply-To and Return-Path | kellyellin426[@]proton[.]me |
| First server | mail-40140.protonmail.ch (185.70.40.140) |
| Server owner (DomainTools) | Proton Technologies AG, Switzerland, ASN AS62371. This is a real ProtonMail server |
| SPF | pass, but for protonmail.com |
| DKIM | timeout, so it was not verified |
| DMARC | pass, but for protonmail.com |
| Button link | hxxps://dsgo[.]to/... |
| VirusTotal (link) | 0 of 91 vendors flagged it. Tags: multiple-redirects, iframes, external-resources, password-input. Resolved IP 172.67.212.49 |
| Greeting | "Dear Customer" |

## Why I think it is phishing
1. It says it is from Chase, but it was sent through ProtonMail and replies go to a free Proton address.
2. The greeting is generic, the message is urgent, and there is a spelling mistake ("tempory").
3. The button goes to dsgo[.]to, not a Chase website. VirusTotal shows the page has a password input and several redirects.

Two results look "safe" but do not clear the email. SPF and DMARC passed, but only for protonmail.com. VirusTotal showed 0 detections, but the report was about 5 months old and a new phishing link may not be flagged yet. I decided from the sender details, the content and the link behaviour.

## What I would do
- Block the sender address and dsgo[.]to.
- Do not block 185.70.40.140. It belongs to ProtonMail's real mail servers and blocking it would stop normal mail.
- Search for other people who got the email and remove it from their mailboxes.
- Check proxy logs to see who clicked the link.
- If anyone typed their login details, reset their password and pass the case to Tier 2.

## Indicators (defanged)
- Domain: dsgo[.]to
- Sender and Reply-To: kellyellin426[@]proton[.]me

## MITRE ATT&CK
T1566.002, phishing with a link.

## What I learned
A pass on SPF/DMARC or a clean VirusTotal result does not make an email safe. I now check the Reply-To, the real sender domain, the page behind the link and the message itself before I decide.

## Screenshots
Email body
![Phishing email](phishing%20mail.png)

Email headers
![Email headers](emailheaderdetails.png)

VirusTotal
![VirusTotal](virustotal.png)

DomainTools (sender IP lookup)
![DomainTools](domaintools.png)
