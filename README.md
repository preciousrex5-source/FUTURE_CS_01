# FUTURE_CS_01
Task 1 – Web Application Security Testing | Future Interns Cybersecurity Internship
**Internship Track: Cybersecurity  
**Task: Identify and exploit common web application vulnerabilities in a controlled environment using DVWA  
**Platform: Kali Linux

 🔍 Objectives

- Performed ethical testing on web applications
- Identified and demonstrated vulnerabilities like:
 - SQL Injection (SQLi)
 - Stored Cross-Site Scripting (XSS)



 🧰 Tools Used

- DVWA (Damn Vulnerable Web Application)**
- Kali Linux**
- Browser Developer Tools  
- Manual Payload Injection

 Executive Summary
This report documents the process and results of security testing performed on a vulnerable web application hosted on a local DVWA (Damn Vulnerable Web Application) instance. The primary goal was to identify and exploit common web vulnerabilities in a safe, educational setting to gain practical skills in web application security.

The two vulnerabilities successfully exploited were:

Stored Cross-Site Scripting (XSS)
 Stored Cross-Site Scripting (XSS) 

Location:
 vulnerabilities/xss_s/ 

Payload Used: 
<script>alert('XSS')</script> 
 

Behavior Observed: JavaScript executed automatically when guestbook was viewed. The alert box confirmed successful execution. 
 

Impact 
Persistent execution of arbitrary scripts 
Risk of session hijacking, defacement, or phishing attacks 
Evidence: See Screenshot Screenshot 2025-08-03 104111.png 

Severity: High 

Remediation
Sanitize and encode all user input/output 
Use security libraries like DOMPurify 
Implement Content Security Policy (CSP) 

 
SQL Injection (SQLi) vulnerabilities/sqli/ 
Payload Used:'OR 1=1-- - 
 

Behavior Observed:
 Bypassed validation and retrieved all user records from the backend database. The payload terminated the SQL query and returned results without authorization. 

Impact
Unauthorized access to user data 
Potential for full database compromise 
Evidence: See Screenshot Screenshot 2025-08-03 104136.png 
Severity: Critical 

Remediation: 
Implement prepared statements (parameterized queries) 
Use input validation and query whitelisting 
Employ web application firewalls (WAF) 

 Conclusion 

This exercise provided practical, hands-on experience with real-world web vulnerabilities in a safe testbed. It highlights the ease with which poorly secured applications can be compromised using basic payloads. Developers must always validate inputs, sanitize outputs, and use secure coding practices to defend against these attacks. 
The findings in this report were obtained in a legal and controlled environment for educational purposes only. 

