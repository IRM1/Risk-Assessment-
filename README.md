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
* **ANS:** [cpe:2.3:a:zoom:zoom_plugin_for_microsoft_outlook:4.6.48723.0311:*:*:*:*:windows:*:*](https://nvd.nist.gov/vuln/search/results?form_type=Advanced&results_type=overview&isCpeNameSearch=true&seach_type=all&query=cpe:2.3:a:zoom:zoom_plugin_for_microsoft_outlook:4.6.48723.0311:*:*:*:*:windows:*:*) has 2 CVES which were Last Modified:08/08/2023 and 10/07/2021
* What is the highest CVSS score of any 2024 CVE related to one of your CPE's?  Link the CVE.
* **ANS:** [CVE-2021-43907](https://nvd.nist.gov/vuln/detail/CVE-2021-43907)
* My three vulnerabilities (CVE's) (please provide both a link and a common name, a CVSS score, and a summary of each):

##### [CVE-2021-43907 - Visual Studio Code WSL Extension RCE Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2021-43907)

Name: VS Code WSL Extension Remote Code Execution

CVSS score:9.8

Summary:This serious problem lets attackers from far away run any code they want on computers that have the WSL extension for Visual Studio Code,
without needing to interact with the user. Users should update this extension right away and make sure all their computer's security measures are current.

##### [CVE-2022-22782 - Zoom Windows Client Privilege Escalation Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2022-22782)

Name:Zoom Windows Client Local Privilege Escalation Vulnerability

CVSS score:7.1

Summary:This issue affects different Zoom applications on Windows. It lets users on the same computer potentially gain higher access and change system
files. This vulnerability can be taken advantage of during the repair process of the installer.

##### [CVE-2012-5810 - Chase Mobile SSL Spoofing Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2012-5810)

Name:Chase Mobile SSL Spoofing Vulnerability

CVSS score:5.9

Summary:The Chase Mobile app for Android did not check if the server names matched the names on their security certificates.
This mistake could let attackers intercept data by using any valid certificate. The problem was caused by a change to the default security settings in the app.

#### [Internal Spearphishing](https://attack.mitre.org/techniques/T1534/)

Internal spear phishing is when attackers use hacked email accounts inside a company to trick employees. They send harmful emails from
email addresses that look like they are from colleagues, which makes the attack more likely to succeed. These attacks usually happen in
stages, where the first breach leads to more attacks and movement through the company’s network. Attackers send malware in emails that look
real and may guide employees to fake login pages to steal more login details. Since these emails look like they are from real company accounts,
it’s hard to spot them. This shows why it’s important for companies to train their staff well on security and to use advanced systems to detect threats.

---

### Task 3: Guess who

* List the top three threat vectors based on how likely they are to exploit your CPE/CVE's above.
  1.  Visual Studio Code WSL Extension RCE Vulnerability
  2.  Zoom Windows Client Privilege Escalation Vulnerability
  3. Chase Mobile SSL Spoofing Vulnerability
* Why did you choose these three and rank them as you did?
* **ANS:** I put them in this order because remote code execution problems are usually the most serious and wanted by attackers.
They can fully take over a system. Next are privilege escalation issues. They're valuable because they let attackers get more access
and move around in a network. SSL spoofing problems are also important, but they're usually harder to exploit compared to the other two.

Remember, how risky these issues are depends on different things like the setup of the system, what security measures are there, and what the attacker wants and can do.
* List the top three threat vectors based on how likely they are to exploit the CWE chosen for your homework.
  1. Outsider Threats
  2. Malicious Software
  3. Insider Threats
* Why did you choose these three and rank them as you did?
* **ANS:** I put outsider threats at the top because they usually have what they need to find and use software weaknesses.
Malicious software and bugs come next because they can help exploit these weaknesses. Insider threats are also a worry, but
 they often don't have the same skills and tools as outside groups.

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
| Network recon            |               7|           6|         8|
| Network Sniffing         |               5|           7|         7|
| Spear Phishing           |               8|           8|         9|
| Exploit IT configuration |               6|           7|         8|
| Exploit new vulnerability|               6|           8|         8|
| Denial of Service        |               4|           5|         6|
| Integrity loss of data   |               5|           7|         7|
| Unauthorized disclosure  |               6|           8|         8|
| Obtain sensitive data    |               7|           7|         8|
| Obfuscate actions        |               6|           6|         7|
| ***non-adversarial***    | ---            | ---        | ---      |
| Mishandling data         |               7|           7|         8|
| Communications contention|               5|           4|         6|
| Unreadable display       |               3|           2|         4|
| Natural disaster         |               2|           8|         6|
| Software vulnerability   |               6|           7|         8|
| Disk Error               |               4|           4|         5|

---

### Task 4: Eventually

1. List one other threat event that is likely and of concern to your organization.
* **ANS:** Exploit software vulnerabilities in internet-facing systems.
2. Why did you choose this threat event?
* **ANS:** I selected this threat event due to our organization's heavy reliance on various software platforms and online systems for
  educational purposes. Exploitation of vulnerabilities in these internet-facing systems could seriously harm us. With a large number of
  students, faculty, and staff accessing these systems remotely, the potential attack surface is significantly expanded, rendering it an
  attractive target for adversaries.
3. Were there any other threat events that your organization should be concerned about?
* **ANS:** Yes, there are several other threat events that my organization should be concerned about, such as:

  1:Compromise of user accounts and credentials - This could lead to unauthorized access, data breaches, and potential disruption of operations.

  2.Malware infections - Malware can spread rapidly within an organization's network, causing data loss, system downtime, and potentially leading
  to further compromises.
 
4. What are the pros and cons of using a list of threat events such as the one included
   in the NIST 800-20 tables E-2 and E-3?
* **Ans:** Pros:
  1.It provides a comprehensive and standardized list of potential threat events, which can help organizations identify risks they might have overlooked.

  2.Using a standardized list promotes consistency in risk assessments across different organizations and industries.
  
  Cons:
  1.Assessing the likelihood and impact of each threat event can be subjective and may vary depending on the assessor's expertise and perception of risk.

  2.The list may become outdated over time as new threats emerge, and periodic updates may be required to ensure its relevance.

---

### Task 5: Impact

There are no further questions for task 4.

---

### Task 6: Risky business

1. Add up all numbers in your risk column and list it here:
* **Ans:** 129
2. What threat events were hardest to determine the likelihood, and impact for? Why?
* **Ans:** Natural disaster at primary facility:
  Natural disasters don't happen very often. However, it can be difficult to predict how bad the impact will be if one does occur. The effects could be
  small inconveniences or they could be extremely damaging and disruptive. This depends on the type of disaster and how severe it is, as well as how
   prepared and able to recover the organization is.

  Unreadable display:This threat event may seem small, but it can be hard to know how likely it is to happen or how bad the impact could be.
  The effects depend on things like which systems or devices are affected, how important the displayed information is, and whether the
  organization can quickly fix the issue or find other ways to access the information.
3. What areas would you target for risk mitigation?
* **Ans:** Spear phishing attacks have a high likelihood rating of 8 and a severe potential impact score of 8. This results in a very high overall
  risk score of 9. Because of these high ratings, spear phishing attacks should be considered a top priority threat to address quickly. Some mitigations
  could include implementing strong email security measures rated 8 or higher, providing user awareness training rated 8 or higher, and deploying advanced
  threat detection and response capabilities rated 8 or higher.

  Insider threats from mishandling sensitive information have a moderately high likelihood rating of 7 and could have a significant impact rated as 7. 
  This results in a high overall risk score of 8. Because of these elevated ratings, insider threats should be an important focus area. Some ways to reduce
  this risk could include putting strong access controls in place rated 7 or higher, using data loss prevention measures rated 7 or higher, providing employee
  training and awareness programs rated 7 or higher, and continuously monitoring for insider threat activities rated 7 or higher.


4. What was the hardest part of this assessment (for you) and why?
* **Ans:** The hardest part for me was to understand how to calculate CIDRs. Other than that, typing was also hectic as well.

