# --OWASP-Top-10-Security-Fixes
- UpStartInterns Cybersecurity Internship - Task 03
# OWASP Top 10 Security Fixes – Task 03

## Internship Details
- **Organization:** UpStartInterns
- **Domain:** Cybersecurity
- **Task:** Task 03 – Fix the OWASP Top 10 in Real Code

## Project Description

This project focuses on identifying and fixing common web application security vulnerabilities using Python and Flask. Five security issues were demonstrated through vulnerable code examples, followed by secure implementations and practical testing to verify the fixes.

## Security Fixes Implemented

1. **SQL Injection:** Used parameterized SQL queries to prevent unauthorized database queries.
2. **Cross-Site Scripting (XSS):** Used HTML escaping to prevent malicious scripts from being rendered.
3. **Cross-Site Request Forgery (CSRF):** Implemented CSRF token validation using Flask-WTF.
4. **Password Security:** Used secure password hashing and password verification.
5. **Security Misconfiguration:** Implemented HTTP security headers to improve application security.

## Testing and Results

All five security fixes were tested successfully. The tests verified SQL injection protection, XSS protection, CSRF validation, password security, and security header implementation.

**Result:** All five security tests passed successfully.

## Google Colab Notebook

The complete project code and testing process are available in the following Google Colab notebook:

https://colab.research.google.com/drive/12CtIm5VAXxaOmn7al-h-F6mxaai9USwh?usp=sharing

## Tools and Technologies Used

- Python
- Google Colab
- Flask
- Flask-WTF
- SQLite
- GitHub

## Conclusion

Through this project, I gained practical knowledge of common web application security vulnerabilities and learned how to implement and test basic security solutions using Python and Flask.
