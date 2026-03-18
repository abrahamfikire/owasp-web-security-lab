SQL Injection

## Objective
Test the target web application for SQL Injection vulnerabilities.

## Target
OWASP Juice Shop (local Docker instance)

## Steps Taken
1. Recon: `nmap -sV -p 3000 localhost`
2. Found login form vulnerable to `' OR '1'='1`
3. Used Burp Suite to intercept and test payloads

## Findings
- Successful login bypass
- Database error messages exposed table names

## Mitigation
- Parameterized queries / ORM
- Input validation and escaping