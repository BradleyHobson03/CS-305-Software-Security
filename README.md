# CS 305 – Software Security
**Bradley Hobson | Southern New Hampshire University**

## Client and Software Requirements
Artemis Financial is a financial services company that provides customized financial plans to its clients. The company needed to strengthen its web application to protect sensitive financial information, verify data integrity, and communicate securely over the network.

## Vulnerability Assessment and Secure Coding
I did well identifying risks in the application's third-party dependencies and distinguishing those risks from the changes I made to the code. Coding securely protects customers' information, reduces the risk of financial losses and data breaches, and helps maintain trust in the company. Security should be considered throughout development rather than added only after the software is finished.

## Challenges and Lessons Learned
The most challenging part was interpreting the OWASP Dependency-Check results and determining which reported issues needed further investigation. The scan reported 292 vulnerability findings across 16 vulnerable dependencies. It was helpful to learn that a successful build and a functioning application do not necessarily mean the application is secure. I also learned the importance of distinguishing a development certificate from a certificate that clients can trust in production.

## Increasing Layers of Security
I implemented SHA-256 checksum generation using Java's MessageDigest API, configured HTTPS on port 8443 with a self-signed development certificate, and externalized the keystore password. These changes addressed different aspects of security, including data integrity and secure communication. In future projects, I would combine OWASP guidance, dependency scanning, manual review, and risk-based prioritization to select mitigation techniques. I would also upgrade vulnerable dependencies, use trusted certificates, and implement authentication and authorization before production deployment.

## Functional and Security Testing
I ran the refactored Spring Boot application in Eclipse and verified that the /hash endpoint returned a SHA-256 checksum over HTTPS. I manually reviewed the controller and configuration and ran OWASP Dependency-Check to identify remaining dependency risks. I compared the original and refactored Maven configuration and confirmed that no direct dependencies were added or changed. The remaining findings still require review and remediation; I did not establish that the application was vulnerability-free or production-ready.

## Resources and Tools
I used Java, Eclipse, Spring Boot, Maven, Java keytool, OWASP Dependency-Check, and manual code review. Using established cryptographic APIs, keeping passwords out of source code, and documenting test results are practices I can carry into future software development and industrial automation projects.

## Professional Portfolio
I would show future employers my completed [Artemis Financial Practices for Secure Software Report](Artemis_Financial_Practices_for_Secure_Software_Report.docx). It demonstrates my ability to assess software vulnerabilities, implement cryptographic controls, configure HTTPS, test an application, and document both successful results and remaining risks. These skills also apply to my work in industrial automation, where protecting operational information and maintaining reliable systems are essential.
