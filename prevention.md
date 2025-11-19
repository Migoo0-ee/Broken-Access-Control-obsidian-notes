# How to Prevent Access Control Vulnerabilities

Access control vulnerabilities can be prevented by following a **defense-in-depth approach** and applying these principles:

## 1. Never rely on obfuscation alone

Hiding a resource in the UI or client-side is **not enough**.  
Always enforce access control on the **server-side**.

## 2. Deny access by default

If a resource is not meant to be public, make it **denied by default**.  
Only allow access when the user is **authorized**.

## 3. Use a single access control mechanism

Instead of applying different methods for each page or API, implement **one unified access control system** across the whole application.  
This reduces mistakes and ensures consistent protection.

## 4. Developers must declare allowed access

At the code level, developers should **explicitly declare who can access each resource**.  
Default access should always be **deny**, never allow.

## 5. Audit and test access controls thoroughly

Regularly perform **audits and penetration testing** on access controls.  
Ensure they work as intended and prevent **unauthorized access**, including vertical or horizontal privilege escalation.