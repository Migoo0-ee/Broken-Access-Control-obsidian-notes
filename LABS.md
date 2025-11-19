# **Broken Access Control Write-ups (13 Labs)**

### _By: Migo – Junior Penetration Tester_

---

# **1- Unprotected functionality in the URL**

Some websites expose sensitive admin pages directly through predictable paths like `/admin`.  
Checking `/robots.txt` can also reveal hidden paths.

In this lab, I opened `/robots.txt` and found:

`/administrator-panel`

I accessed it directly, the admin panel loaded successfully, and I was able to delete the user _Carlos_.

**Vulnerability:** Vertical Broken Access Control  
**Root Cause:** Missing server-side authorization

---

# **2- Unprotected admin functionality with unpredictable URL**

Some applications try to “protect” admin URLs by making them unpredictable, like `/admin-xyz123`.  
This is not real security because these URLs still appear in client-side code.

In this lab, I inspected JavaScript and found:

`adminPanelTag.setAttribute('href', 'https://insecure-website.com/administrator-panel-yb556');`

Accessing this link worked even as a normal user.  
I opened the admin panel and deleted Carlos.

**Vulnerability:** Vertical Broken Access Control  
**Root Cause:** Client-side access control only (no backend validation)

---

# **3- User role controlled by request parameter**

Some systems store user roles in hidden fields, cookies, or query parameters.  
In this lab, after logging in as _wiener_, I found:

`isAdmin=false`

I changed it to `true` and forwarded the requests.  
The admin panel became accessible, and I deleted Carlos.

**Vulnerability:** Vertical Broken Access Control  
**Root Cause:** Role validated client-side only

---

# **4- User role can be modified in user profile**

The `/admin` page showed “Admin interface available for administrators only”.  
No parameters were visible at first until I changed my email and saw this JSON response:

`{   "username": "wiener",   "email": "test@gmail.com",   "apikey": "...",   "roleid": 1 }`

I tested sending `roleid=2` and the response was valid.  
After that, I gained admin privileges and deleted Carlos.

**Root Cause:** Broken Access Control  
**Subtype:** Vertical Privilege Escalation  
**Impact:** Admin account takeover

---

# **5- URL-based access control bypass (X-Original-URL trick)**

Accessing `/admin` returned **403 Forbidden**, but when adding this header:

`X-Original-URL: /admin`

The admin panel loaded successfully.  
I used the same trick on the delete endpoint:

`GET /delete?username=carlos X-Original-URL: /admin`

Carlos got deleted.

**Subtype:** URL override header bypass  
**Escalation:** Horizontal (no role upgrade required)

---

# **6- Method-based access control bypass**

This lab required admin privileges to promote users.  
After intercepting the admin request:

`action=upgrade&username=carlos`

I logged in as _wiener_ and replayed the same request.  
Changing the request method via Burp’s “Change Request Method” feature bypassed validation.

Now _wiener_ became an admin.

**Vulnerability:** Vertical Privilege Escalation  
**Root Cause:** Method-based access control only

---

# **Horizontal Access Control Labs**

---

# **7- User ID controlled by request parameter**

Simply changing:

`my-account?id=wiener`

to:

`my-account?id=carlos`

exposed Carlos’s API key.

**Vulnerability:** IDOR  
**Escalation:** Horizontal Privilege Escalation

---

# **8- User ID with unpredictable GUIDs**

This lab used GUIDs to make IDs unpredictable.  
I couldn’t guess any ID manually, but I noticed on a blog post that the author (Carlos) had his user ID exposed.

I copied it, replaced it in the URL, and accessed his API key.

**Vulnerability:** IDOR  
**Escalation:** Horizontal BAC  
**Root Cause:** No authorization checks

---

# **9- User ID with data leakage in redirect**

Changing:

`id=wiener → id=carlos`

redirected me to the login page, but the response leaked Carlos’s API key in the redirect request.

**Vulnerability:** IDOR  
**Impact:** Horizontal Access Control Bypass

---

# **10- User ID with password disclosure**

On my account page, the password field showed my current password.  
The URL contained:

`id=wiener`

I changed it to:

`id=administrator`

The response showed the admin’s password in plaintext.  
I logged in as the administrator and deleted Carlos.

**Root Cause:** Broken Access Control (IDOR)  
**Escalation:** Vertical  
**Impact:** Full admin takeover

---

# **IDOR Labs**

---

# **11- Insecure direct object reference (Chat transcripts)**

The “View transcript” feature downloaded files like:

`2.txt → 3.txt → 4.txt ...`

This means `1.txt` must exist.

I changed:

`/download-transcript/2.txt → /download-transcript/1.txt`

The response contained Carlos’s password.  
I logged in and solved the lab.

**Vulnerability:** IDOR  
**Escalation:** Horizontal Privilege Escalation

---

# **12- Multi-step process with no validation on one step**

Admin users can promote/demote other users.  
I intercepted the admin request:

`action=upgrade&username=carlos`

Then logged in as _wiener_ and replayed the same request but changed the username to:

`username=wiener`

I successfully promoted myself to admin.

**Vulnerability:** Vertical Privilege Escalation  
**Root Cause:** No validation on step #2 of the process

---

# **13- Referer-based access control**

The app only allowed access if the **Referer** header contained `/admin`.  
I intercepted the request and added:

`Referer: https://example.com/admin`

The admin panel loaded successfully.

**Vulnerability:** Vertical Privilege Escalation  
**Root Cause:** Referer-based authorization (client-controlled)