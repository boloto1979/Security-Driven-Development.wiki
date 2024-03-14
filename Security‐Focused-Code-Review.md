## Overview

Security-focused code reviews are essential in the software development lifecycle to ensure the application is as secure as possible. This practice involves peers reviewing each other's code to identify potential security vulnerabilities, enforce secure coding practices, and ensure high-quality and secure codebase. This page outlines how our team conducts these reviews with a security-first mindset.

## Objectives

The main objectives of our security-focused code reviews are to:

- **Ensure Adherence to Secure Coding Practices:** Verify that all code follows established secure coding guidelines and practices to prevent vulnerabilities.
- **Manual Inspection of Potential Security Entry Points:** Carefully examine code for potential security weaknesses, including but not limited to, injection flaws, cross-site scripting (XSS), insecure direct object references, and other common vulnerabilities.

## Process

### 1. Preparation

- **Familiarize with Security Practices:** Reviewers should be well-versed in secure coding practices and the latest security vulnerabilities.
- **Use a Checklist:** A checklist based on OWASP Top 10 or similar frameworks can guide reviewers to look for common vulnerabilities.

### 2. Review Process

- **Peer Reviews:** Code reviews should be conducted by peers who have a good understanding of security practices. Peer reviews encourage a culture of security and knowledge sharing within the team.
- **Focus on High-Risk Areas:** Special attention should be given to parts of the code that deal with user authentication, data validation, and sensitive data handling.
- **Look for Common Vulnerabilities:** Use the checklist to identify common security issues such as SQL injection, XSS, CSRF, etc.

### 3. Feedback and Action

- **Provide Constructive Feedback:** Feedback on security issues should be specific, actionable, and provided in a timely manner.
- **Document Findings:** All findings from the code review should be documented, including the risk level and proposed mitigations.
- **Follow-Up:** Ensure that identified issues are addressed and re-reviewed to confirm they have been resolved.

## Example PHP Code Review

### Submitted Code

```php
<?php
// Fetch user details based on user ID.
$user_id = $_GET['id'];
$query = "SELECT * FROM users WHERE id = $user_id";
$result = mysqli_query($connection, $query);
?>
```
### Security Review Findings

**Issue:** Potential SQL Injection Vulnerability

#### Description

The code directly incorporates a user-supplied id from the GET request into the SQL query without any form of validation or sanitization. This practice leaves the application vulnerable to SQL injection attacks, where an attacker could manipulate the id parameter to execute arbitrary SQL commands.

### Risk Level
**High**

### Recommendation

To mitigate this vulnerability, use prepared statements with parameterized queries. This approach ensures that user input is treated as a string within the query, not as part of the SQL command itself.
```php
<?php
// Fetch user details based on user ID using a prepared statement.
$stmt = $connection->prepare("SELECT * FROM users WHERE id = ?");
$stmt->bind_param("s", $_GET['id']); // 's' specifies the type: string
$stmt->execute();
$result = $stmt->get_result();
?>
```
Using prepared statements significantly enhances the security of SQL queries by preventing SQL injection attacks. Always validate and sanitize user input, especially when it is incorporated into SQL queries, to maintain a strong security posture in your applications.
## Tools and Resources

To aid in the review process, the following tools and resources can be used:

- **Static Application Security Testing (SAST) Tools:** Automate the detection of security issues in code prior to deployment.
- **Security Checklists and Guidelines:** Refer to OWASP Secure Coding Practices, SANS Top 25, etc.
- **Education and Training:** Continuous learning and training on secure coding practices for all team members.


