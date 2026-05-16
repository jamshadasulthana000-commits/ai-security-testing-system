# Security Test Cases

## STC01 - SQL Injection
Input: ' OR '1'='1  
Expected: Input should be rejected  
Result: Pass

## STC02 - XSS Attack
Input: <script>alert("hack")</script>  
Expected: Script should not execute  
Result: Pass

## STC03 - Weak Input Handling
Input: Special characters + empty payload  
Expected: System should sanitize input  
Result: Pass