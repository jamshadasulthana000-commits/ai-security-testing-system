# Bug Reports

## BR01 - Empty Input Accepted

Description: System allows empty input without validation

Steps:
1. Open login page
2. Leave fields empty
3. Click login

Expected: Error message should appear  
Actual: System proceeds without validation  
Severity: Medium

---

## BR02 - Special Character Handling Issue

Description: System does not properly handle special characters

Steps:
1. Enter special characters in input fields
2. Submit form

Expected: Input should be sanitized  
Actual: Input accepted without filtering  
Severity: Medium