# Cyber Security Internship -- Task 7

## Web Application Vulnerability Testing

### Name: Anshu

## Tools Used

-   Burp Suite Community Edition
-   DVWA / OWASP Juice Shop

## Topics Covered

-   OWASP Top 10 overview
-   SQL Injection testing
-   Cross-Site Scripting (XSS) testing
-   Request interception using Burp Suite
-   Vulnerability mitigation techniques

## Vulnerabilities Tested

### SQL Injection

Payload: ' OR '1'='1\
Impact: Authentication bypass and database manipulation.

### Cross-Site Scripting (XSS)

Payload:
```{=html}
<script>alert('XSS')</script>
```
Impact: Client-side script execution and session compromise.

## Outcome

Developed practical understanding of web application vulnerability
testing and secure coding practices.
