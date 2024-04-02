# OWASP Top 10 Assignment

### OWASP updates the Top 10 every few years.  The current approved version is OWASP Top 10 2021:
* Link can be found [Here](https://owasp.org/www-project-developer-guide/draft/training_education/owasp_top_ten/) and [Here](https://owasp.org/Top10/)

***

# Please review the Release Notes and provide the following:

# Summarize the differences between 2017 and 2021 TOP 10

## **What has changed in ranking?**

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/7f97525a-3265-400b-88ff-c5036f3aeb84)

**A03:2017-Sensitive Data Exposure ->  A02:2021-Cryptographic Failures**
* The name was changed to Cryptographic Failures as it focuses on failures related to cryptography instead of Sensitive Data Exposure, which is more of a broad idea rather than a root cause. 

**A05:2017-Broken Access Control -> A01:2021-Broken Access Control**
* This has been moved to the number one spot as it is the most serious web application security risk. As the data states, "...on average, 3.81% of applications tested had one or more Common Weakness Enumerations (CWEs) with more than 318k occurrences of CWEs in this risk category" 

**A06:2017-Security Misconfiguration -> A05:2021-Security Misconfiguration**
* This was moved up one as 90% of applications were tested for a form of misconfiguration with, "...average incidence rate of 4.5%, and over 208k occurrences of CWEs." Now that there has been more highly configurable software this category had to move up. 

**A09:2017-Vulnerable and Outdated Components -> A06:2021-Vulnerable and Outdated Components**
* This made quite a jump to 6th place as it is seen as the #2 Top 10 community survey and had enough data to make it to the Top 10 data analysis. It also moved up due to the difficulty of testing and accessing risks with older content. 

**A010:2017-Security Logging and Monitoring Failures -> A09:2021-Security Logging and Monitoring Failures**
* This section has been expanded to include more types of failures and is challenging to test for, along with the difficulty of being represented in CVE/CVSS data. This is why it has moved up to a higher ranking. 

**NEW ONES**

**A04:2021-Insecure Design**
* This is one of the new categories for 2021 with a focus on risks with design flaws. The focus on threat modeling, secure design patterns and principles, and reference architectures are needed in order to advance security. 

**A08:2021-Software and Data Integrity Failures**
* This new section focuses on making assumptions related to software updates, any data, and CI/CD pipelines without integrity. 

**A10:2021-Server-Side Request Forgery**
* This was added from the Top 10 community survey into this category because it represents the situation where security members are stating that it is important, although it's not illustrated in the data at the current time. 

## **What has been consolidated and why?**

**A04:2017-XML External Entities (XXE) -> A05:2021-Security Misconfiguration**
* External Entities (XXE) have been morphed into this risk category as it matches the idea of a vulnerability being able to interfere with an application's processing and grabbing sensitive data, which is a misconfiguration on the security's end as they didn't prepare for this type of attack. 

**A07:2017-Cross-Site Scripting(XSS) -> A03:2021-Injection**
* Cross-site scripting (XSS) was moved to Injection as it is a small section in the broad category of Injection, so having it join a broader category with other similar types of attacks is better than separating. 

**A08:2017-Insecure Deserialization -> A08:2021-Software and Data Integrity Failures**
* Insecure Deserialization is now a part of this larger category due to the shared similarity when it comes to software not being verified correctly or not including integrity. 


## **What has been removed?**
* I couldn't see anything that has been removed but some sections have been moved down 

**A01:2017-Injection -> A03:2021-Injection**
* This was brought down because, "94% of the applications were tested for some form of injection with a max incidence rate of 19%, an average incidence rate of 3.37%" This is the second most common occurrence in applications, but the last two are found more frequently. 

**A02:2017-Broken Authentication -> A07:2021-Identification and Authentication Failures**
* Identification and Authentication Failures were brought down due to the increased standardization of frameworks, which makes it easier to avoid these types of failures. 

# There are 3 new entries in 2021. For each:

## Write a paragraph in your own words describing the vulnerability. Site sources used.
* I already mentioned a little about the three new entries, but there will be more of an analysis here. 

### **A04:2021-Insecure Design** 
* [Link to Website](https://owasp.org/Top10/A04_2021-Insecure_Design/)

CWEs Mapped | Max Incidence Rate | Avg Incidence Rate | Avg Weighted Exploit | Avg Weighted Impact | Max Coverage | Avg Coverage | Total Occurrences | Total CVEs
-- | -- | -- | -- | -- | -- | -- | -- | --
40 | 24.19% | 3.00% | 6.46 | 6.78 | 77.25% | 42.51% | 262,407 | 2,691

**Overview**
* This section focuses on the risks related to design and architectural flaws along with threat modeling, secure design patterns, and reference architectures. The Notable Common Information, or CWE-256 includes, Unprotected Storage of Credentials, CWE-501: Trust Boundary Violation, and CWE-522: Insufficiently Protected Credentials. 

**Description**
* They represent everything that falls under the category “missing or ineffective control design.” When it comes to the difference between a secure and insecure design, a secure one can still have implementation defects that could be exploited but an insecure design cannot be fixed by a perfect implementation. This is because security controls were never created to defend against any attacks. The lack of business risk profiling in the software or system can also lead to a lack of development and failure to know what security design is needed. 

**How to Prevent**
* Establish and use a secure development lifecycle with AppSec professionals to help evaluate and design security and privacy-related controls
* Establish and use a library of secure design patterns or paved road ready to use components
* Use threat modeling for critical authentication, access control, business logic, and key flows
* Integrate security language and controls into user stories
* Integrate plausibility checks at each tier of your application (from frontend to backend)
* Write unit and integration tests to validate that all critical flows are resistant to the threat model. Compile use-cases and misuse-cases for each tier of your application.
* Segregate tier layers on the system and network layers depending on the exposure and protection needs
* Segregate tenants robustly by design throughout all tiers
* Limit resource consumption by user or service

**Example of Attack**
* A restaurant owns a website that allows discounts on food items depending on how many attendees before requiring a deposit. A malicious attacker can test if they can book multiple seats at once to cause tons of loss of income

**References**
* [OWASP Cheat Sheet: Secure Design Principles](https://cheatsheetseries.owasp.org/cheatsheets/Secure_Product_Design_Cheat_Sheet.html)
* [OWASP SAMM: Design:Security Architecture](https://owaspsamm.org/model/design/security-architecture/)
* [OWASP SAMM: Design:Threat Assessment](https://owaspsamm.org/model/design/threat-assessment/)
* [NIST – Guidelines on Minimum Standards for Developer Verification of Software](https://www.nist.gov/publications/guidelines-minimum-standards-developer-verification-software)
* [The Threat Modeling Manifesto](https://threatmodelingmanifesto.org/)
* [Awesome Threat Modeling](https://github.com/hysnsec/awesome-threat-modelling)



### **A08:2021-Software and Data Integrity Failures** 
* [Link to Website](https://owasp.org/Top10/A08_2021-Software_and_Data_Integrity_Failures/)

CWEs Mapped | Max Incidence Rate | Avg Incidence Rate | Avg Weighted Exploit | Avg Weighted Impact | Max Coverage | Avg Coverage | Total Occurrences | Total CVEs
-- | -- | -- | -- | -- | -- | -- | -- | --
10 | 16.67% | 2.05% | 6.94 | 7.94 | 75.04% | 45.35% | 47,972 | 1,152

**Overview**
* This new category focuses on assumptions with software updates, critical data, and CI/CD pipelines without verifying integrity. Just a reminder, integrity is part of the CIA triad and protects data from deletion or modification from any unauthorized user. This failure is a key issue in Common Vulnerability and Exposures/Common Vulnerability Scoring System (CVE/CVSS) data. CWEs include CWE-829: Inclusion of Functionality from Untrusted Control Sphere, CWE-494: Download of Code Without Integrity Check, and CWE-502: Deserialization of Untrusted Data.

**Description**
* These failures start due to code and infrastructure that do not protect against integrity violations. An application that relies on anything from untrusted sources, such as plugins or libraries, is an example of a software and data integrity failure. For an insecure CI/CD pipeline, this can cause unauthorized access, malicious code, or even a system compromise. Auto-update functionalities are being applied to applications, this means items can be downloaded without integrity verifications and attackers can have their own malicious updates distributed through all installations. 

**How to prevent**
* Use digital signatures or similar mechanisms to verify the software or data is from the expected source and has not been altered.
* Ensure libraries and dependencies, such as npm or Maven, are consuming trusted repositories. If you have a higher risk profile, consider hosting an internal known-good repository that's vetted.
* Ensure that a software supply chain security tool, such as OWASP Dependency Check or OWASP CycloneDX, is used to verify that components do not contain known vulnerabilities
* Ensure that there is a review process for code and configuration changes to minimize the chance that malicious code or configuration could be introduced into your software pipeline.
* Ensure that your CI/CD pipeline has proper segregation, configuration, and access control to ensure the integrity of the code flowing through the build and deploy processes.
* Ensure that unsigned or unencrypted serialized data is not sent to untrusted clients without some form of integrity check or digital signature to detect tampering or replay of the serialized data

**Example of Attack**
* Many home appliances like routers do not verify updates with signed firmware. The growing threat of unsigned firmware from attackers is expected to get worse. There is no mechanism to remediate other than to fix in a newer version and to wait for older ones to eventually die out. 

**References**
* [OWASP Cheat Sheet: Infrastructure as Code](https://cheatsheetseries.owasp.org/cheatsheets/Infrastructure_as_Code_Security_Cheat_Sheet.html)
* [OWASP Cheat Sheet: Deserialization](https://www.owasp.org/index.php/Deserialization_Cheat_Sheet)
* [SAFECode Software Integrity Controls](https://safecode.org/publication/SAFECode_Software_Integrity_Controls0610.pdf)
* [A 'Worst Nightmare' Cyberattack: The Untold Story Of The SolarWinds Hack](https://www.npr.org/2021/04/16/985439655/a-worst-nightmare-cyberattack-the-untold-story-of-the-solarwinds-hack)
* [CodeCov Bash Uploader Compromise](https://about.codecov.io/security-update)
* [Securing DevOps by Julien Vehent](https://www.manning.com/books/securing-devops)



### **A10:2021-Server-Side Request Forgery** 
* [Link to Website](https://owasp.org/Top10/A10_2021-Server-Side_Request_Forgery_%28SSRF%29/)

CWEs Mapped | Max Incidence Rate | Avg Incidence Rate | Avg Weighted Exploit | Avg Weighted Impact | Max Coverage | Avg Coverage | Total Occurrences | Total CVEs
-- | -- | -- | -- | -- | -- | -- | -- | --
1 | 2.72% | 2.72% | 8.28 | 6.72 | 67.72% | 67.72% | 9,503 | 385

**Overview**
* Luckily Server-Side Request Forgery (SSRF) shows a low incidence rate with above-average testing along with Exploit and impact potential ratings, which is why it is ranked 10th on the scale. Since there will be more single or cluster types of Common Weakness Enumerations (CWEs), the idea is to change into a larger category in a larger edition. 

**Description**
* These SSRF flaws occur when a web application grabs a remote resource without validating the user-supplied URL. This lets an attacker persuade the application to send a request to and unknown or unexpected destination. This can still happen even if there is a protected firewall, VPN, or ACL (Network access control list). Modern applications can give users URLs so it has become a pretty common occurrence. The severity of SSRF is also becoming higher due to cloud services and the complexity of architectures. 

**How to prevent**
* There are two ways, from the network layer (layer 3) or the application layer (layer 7). 

* From the Network Layer
* * Segment remote resource access functionality in separate networks to reduce the impact of SSRF
* * Enforce “deny by default” firewall policies or network access control rules to block all but essential intranet traffic.

* From the Application Layer
* * Sanitize and validate all client-supplied input data
* * Enforce the URL schema, port, and destination with a positive allow list
* * Do not send raw responses to clients
* * Disable HTTP redirections
* * Be aware of the URL consistency to avoid attacks such as DNS rebinding and “time of check, time of use” (TOCTOU) race conditions

**Example of Attack**
* An example could be a sensitive data exposure, where an attacker can access local files or internal services to gain data. Some examples include file:///etc/passwd and http://localhost:28017/.

**References**
* [OWASP - Server-Side Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html)
* [PortSwigger - Server-side request forgery (SSRF)](https://portswigger.net/web-security/ssrf)
* [Acunetix - What is Server-Side Request Forgery (SSRF)?](https://www.acunetix.com/blog/articles/server-side-request-forgery-vulnerability/)
* [SSRF bible](https://cheatsheetseries.owasp.org/assets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet_SSRF_Bible.pdf)
* [A New Era of SSRF - Exploiting URL Parser in Trending Programming Languages!](https://www.blackhat.com/docs/us-17/thursday/us-17-Tsai-A-New-Era-Of-SSRF-Exploiting-URL-Parser-In-Trending-Programming-Languages.pdf)