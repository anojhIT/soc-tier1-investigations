# Case 01: Chase Phishing Triage (`sample1.eml`)

# Case 01: Chase Phishing Email (`sample1.eml`)

- **Result:** Phishing (True Positive)
- **Fake Brand:** Chase
- **Bad Link / Domain:** `dsgo[.]to`
- **Email Auth (SPF / DKIM / DMARC):** Failed
- **Files Attached:** None

## What Happened
Someone sent an email pretending to be Chase and tried to get the reader to click `dsgo[.]to`. I checked `sample1.eml` in my isolated Linux VM.

## What I Found
- **Headers (`emailheaderdetails.png`):** Showed where the email came from and that SPF, DKIM, and DMARC failed.
- **Email & Link (`phishing mail.png`):** Showed the Chase message and the `dsgo[.]to` link.
- **VirusTotal (`virustotal.png`):** Checked the indicator for security detections.
- **DomainTools (`domaintools.png`):** Checked the IP or domain details.

## What Should Happen Next
- **Verdict:** True Positive phishing email.
- **Actions:** Block `dsgo[.]to` and any bad sender IP/domain, check if others got it or clicked the link, and pass it to Tier 2 / IR if someone clicked or entered login details.

## Screenshots

### Email Body
![Phishing Email](phishing%20mail.png)

### Email Headers
![Email Headers](emailheaderdetails.png)

### VirusTotal
![VirusTotal](virustotal.png)

### DomainTools
![DomainTools](domaintools.png)
