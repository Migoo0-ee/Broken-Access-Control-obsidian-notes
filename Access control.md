
## what is the access control ? 
access control is determine who is authorized to make actions or accessing resources 

in the context of web application access control dependent on session management, authentication, access control 


**authentication:** check who you are , are you the same person you say they are ? 

**session management:** identifies you during your session 

**access control:** determine whether the user allowed to carry actions or no 

## Types of access control 

**vertical access control:** is a mechanism that restrict access to sensitive functionality to specific types of users  
ex : 
admin can add user , delete user 
ordinary user can't 
vertical access control can be fine-grained implementations of security model designed to enforce business policies such as separation of duties  and least privilege


**Horizontal access control:** different users can perform different actions but in there own like banking 
user can make payments, and view transactions but you can't do it with any user only you 


**context-based access control :** restrict access functionality according to the context, or based upon the state of the application 
like : retail websites may prevent user from performing action on shopping cart after they have made payment 



**Broken access control:** this vulnerability arises when the ordinary user gain access or perform actions not supposed to be able to do 


**vertically privilege escalation:** 
   if the user gain access functionality they are not permitted, then this is a vertical privilege escalation , ex -> non-administrative user can access admin panel and remove users 

like `https://insecure-website.com/admin`
in other cases administrative can be disclosed in other places like robots.txt  `https://insecure-website.com/robots.txt`


**The URL might be disclosed in JavaScript that constructs the user interface based on the user's role:**
<script> var isAdmin = false; if (isAdmin) { ... var adminPanelTag = document.createElement('a'); adminPanelTag.setAttribute('href', 'https://insecure-website.com/administrator-panel-yb556'); adminPanelTag.innerText = 'Admin panel'; ... } </script>



Some applications determine the user's access rights or role at login, and then store this information in a user-controllable location. This could be:
  
- A hidden field.
- A cookie.
- A preset query string parameter.

The application makes access control decisions based on the submitted value. For example:

`https://insecure-website.com/login/home.jsp?admin=true https://insecure-website.com/login/home.jsp?role=1`

some applications enforce access control on platform layer like preventing `POST /admin/deleteuser?user=Migo`

but in some applications and frameworks you can override the URL like 
`POST /?user=Migo http1.1` 
`X-Original-Url: admin/deleteuser
`X-Rewrite-Url: admin/deleteuser


an alternative attack related to the http method used in  the request and front-end control restrict access based on the URL and http method, some websites tolerate different http request method to perform action on restricted URL, they can bypass the access control that is implemented 

in some other cases website may prevent 
`www.example.com/admin/deleteuser` but tolerate with `www.example.com/ADMIN/DELETEUSER` it may treat these as a different endpoints and fail to prevent you from accessing 
some discrepancies can arise if developers using the spring framework have enabled  
`useSuffixPatternMatch` option this allows to paths with arbitrary extension to be mapped to equivalent endpoint 
example `www.example.com/admin.anything` equal to `www.example.com/admin`

prior to spring 5.3 this option is enabled by default 

in other systems access controls my be enforced on `www.example.com/admin` but system treat this `www.example.com/admin/` as a different endpoint  in this case you may be able to bypass the restrictions


## Horizontal privilege escalation 
this vulnerability occurs when the user is able to access another user resources like 
user1 is able to access user2 records, stories , notes anything not supposed to be accessed 

horizontal access controls scenarios explained in [[LABS]]


