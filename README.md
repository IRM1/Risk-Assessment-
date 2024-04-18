[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-24ddc0f5d75046c5622901739e7c5dd533143b0c8e959d652212380cedb1ea36.svg)](https://classroom.github.com/a/B72SH10N)
# Lab 6 : CEG 3400 Intro to Cyber Security

## Name:

### Task 1: `/home` sweet `/home`

Answer the following:

* What are all CIDR's in use in your home network?
* **ANS:** CIDR NOTATION:/20
* List all IP addresses that respond to a basic nmap scan [ALTERNATIVE: manually count ALL TCP/IP devices you own and mulitply by the number of people living within your building or a 500ft radius (whichever is bigger).]
* **ANS:**1650
* Can you identify all devices on your network? [ALTERNATIVE: what would the CIDR need to be to house the above number of devices?]
* **ANS:**THE CIDR needed to house 1650  will be /21 which can house 2048 devices.
* How many online accounts and social media platforms are you on
  that hold non-trivial data about you?
* **ANS:** 5
* How many of these are critical for your organizations business goals?
* **ANS:** 3
* Do you know the Authentication policies of these critical accounts?
  * List all primary and secondary authentication methods for your most 
    important account, including non password related reset options 
    that might be vulnerable to an attacker.
* **ANS:** The most critical accounts are on Microsoft 365, where I receive all notifications, emails, and updates regarding my university. The primary authentication methods are:
  Username and password, which are pretty standard. The password must meet full requirements, such as a certain length, including a capital letter. Then comes multi-factor authentication;
  in my specific case, I have an app downloaded on my cellphone known as Duo Mobile. Whenever someone attempts to log in with my username and password from anywhere, they cannot gain access
  until I confirm through the app. Alternatively, if the person logging in has a security key, it is also provided in that app.
  
  As for secondary and reset options:
  First, I can contact Computing and Telecommunications Services (CaTS), which, after verifying my name and the last four digits of my SSN, will reset my password and provide me with a new one.
  However, if they suspect something suspicious is going on, they can ask me to appear in person to confirm my identity. This could be a potential vulnerability where an attacker might exploit
  the situation if they can convince the CaTS employee that they are me, thereby resetting my password and gaining control of everything.
  
---

### Task 2: Platform Inventory

Answer the following:

* My three Platforms (CPE's) (please provide both a link and a common name/version):
  1. [cpe:2.3:a:zoom:zoom_plugin_for_microsoft_outlook:4.6.48723.0311:*:*:*:*:windows:*:*](https://nvd.nist.gov/vuln/search/results?form_type=Advanced&results_type=overview&isCpeNameSearch=true&seach_type=all&query=cpe:2.3:a:zoom:zoom_plugin_for_microsoft_outlook:4.6.48723.0311:*:*:*:*:windows:*:*)
  2. [cpe:2.3:a:microsoft:windows_subsystem_for_linux:0.63.4:*:*:*:*:visual_studio_code:*:*](https://nvd.nist.gov/vuln/search/results?form_type=Advanced&results_type=overview&isCpeNameSearch=true&seach_type=all&query=cpe:2.3:a:microsoft:windows_subsystem_for_linux:0.63.4:*:*:*:*:visual_studio_code:*:*) 
  3. [cpe:2.3:a:jpmorganchase:chase_mobile:-:-:*:*:*:android:*:](https://nvd.nist.gov/vuln/search/results?form_type=Advanced&results_type=overview&isCpeNameSearch=true&seach_type=all&query=cpe:2.3:a:jpmorganchase:chase_mobile:-:-:*:*:*:android:*:*)
* Why might having the CPE lookup for your most critical software be important
  for an organization to mitigate risk?
* **ANS:** You can evaluate which threat is more critical with the help of CPE, and then you can plan accordingly. You can allocate limited resources according to the severity of the threat.

  Checking CPE can help you determine which version has vulnerabilities and whether you have that version. If you do, you should update it or take steps to mitigate the risk.
* Which CPE has the most CVE's since Jan 1, 2023?  How many?
* **ANS:** 
* What is the highest CVSS score of any 2024 CVE related to one of your CPE's?  Link the CVE.

* My three vulnerabilities (CVE's) (please provide both a link and a common name, a CVSS score, and a summary of each):

##### [first cve common name](www.first-cve-link.com)

Description

##### [second cve common name](www.second-cve-link.com)

Description

##### [third cve common name](www.third-cve-link.com)

Description

#### [Top MITRE recon ATT&CK technique](link-to-technique)

Description and writeup as to why

---

### Task 3: Guess who

* List the top three threat vectors based on how likely they are to exploit your CPE/CVE's above.
  1. most likely
  2. 
  3. least likely
* Why did you choose these three and rank them as you did?

* List the top three threat vectors based on how likely they are to exploit the CWE chosen for your homework.
  1. most likely
  2. 
  3. least likely
* Why did you choose these three and rank them as you did?

* List the top three threat vectors based on how likely they are to exploit your MITRE ATT&CK Recon technique above.
  1. most likely
  2. 
  3. least likely
* Why did you choose these three and rank them as you did?

---

### Task 4, 5, & 6 chart:

Please get full name of threat event from instructions.  Use the 0-10 scale 
for all likelihood, impact, and risk fields.

| **Threat Event**         | **Likelihood** | **Impact** | **Risk** |
| ---                      | ---            | ---        | ---      |
| Network recon            |                |            |          |
| Network Sniffing         |                |            |          |
| Spear Phishing           |                |            |          |
| Exploit IT configuration |                |            |          |
| Exploit new vulnerability|                |            |          |
| Denial of Service        |                |            |          |
| Integrity loss of data   |                |            |          |
| Unauthorized disclosure  |                |            |          |
| Obtain sensitive data    |                |            |          |
| Obfuscate actions        |                |            |          |
| ***non-adversarial***    | ---            | ---        | ---      |
| Mishandling data         |                |            |          |
| Communications contention|                |            |          |
| Unreadable display       |                |            |          |
| Natural disaster         |                |            |          |
| Software vulnerability   |                |            |          |
| Disk Error               |                |            |          |

---

### Task 4: Eventually

1. List one other threat event that is likely and of concern to your organization.
2. Why did you choose this threat event?
3. Were there any other threat events that your organization should be concerned about?  
4. What are the pros and cons of using a list of threat events such as the one included
   in the NIST 800-20 tables E-2 and E-3?

---

### Task 5: Impact

There are no further questions for task 4.

---

### Task 6: Risky business

1. Add up all numbers in your risk column and list it here:
2. What threat events were hardest to determine the likelihood, and impact for? Why?
3. What areas would you target for risk mitigation?
4. What was the hardest part of this assessment (for you) and why?


