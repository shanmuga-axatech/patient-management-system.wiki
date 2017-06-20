### 1. ANTI-AUTOMATION

#### 1.1. Brute-Force Attack

A brute-force attack is an attempt to discover a password by systematically trying every possible combination of letters, numbers, and symbols until you discover the one correct combination that works.

**Solutions 1:** Account Lock Feature

After 6(Configurable) failures of user login the account will be locked with proper error message and the account will be released after 30 minutes(Configurable) automatically. During the locked period valid user name and password also won't be accepted.

**Solutions 2:** Device Cookie Implementation
Currently not implemented.

-------------------------------------------------------------------------------------------------------------------------
	
### 2. Cross Site Request Forgery (CSRF)

Cross-Site Request Forgery (CSRF) is an attack that forces an end user to execute unwanted actions on a web application in which they're currently authenticated. CSRF attacks specifically target state-changing requests, not theft of data, since the attacker has no way to see the response to the forged request.

**Solutions 1:** Synchronizer Token Pattern

To resolve this issue short living token will be appended to all the state changing operations related forms and URL's like add data(POST), update(POST, PUT) data and delete(GET, DELETE) data. This token life time will be 10 Minutes(Configurable). 

- Each request the new token will be generated and attached to the form or in URL.
- If form is not submitted in 10 minutes the token will be refreshed by the library. After token expiry even valid data won't be accepted.
- On submit of the form/URL the token will be refreshed regardless of success or failure. This will save us from double submit issue. 

-------------------------------------------------------------------------------------------------------------------------
### 3. Cross Site Scripting(XSS)
Cross Site Scripting (XSS) vulnerabilities occur when the Web application echoes user-supplied data in an HTML response sent to the Web browser.

**Impacts:**

- User can add CSS to mess up the page design
- User can add unwanted images on UI
- User can add JavaScript to achieve some functionalities.

**Solution 1:** Filtering Inputs, We showing common error message with status code of 200.

All user inputs via GET and POST request is filtered thoroughly. All JavaScript events are prevented like onclick, onload, onmouseover...etc,

**Solution 2:** HTML Entity Conversion

All output should pass through the htmlspecialchars() API to render as a text instead of tags. 

-------------------------------------------------------------------------------------------------------------------------
### 4. SQL Injection

**Problem :** Users/Hackers can do some tricks to get more informations form the application or they can damage the applications. 
**Solution :** The following steps needs to be taken care

+ Validate all user inputs
+ Parametrized queries

**Recommended Approaches**

+ Have to use PHP PDO / MySQLi Libraries to escape the user inputs automatically.

-------------------------------------------------------------------------------------------------------------------------
### 5. ClickJacking

Clickjacking is a malicious technique of tricking a Web user into clicking on something different from what the user perceives they are clicking on, thus potentially revealing confidential information or taking control of their computer while clicking on seemingly innocuous web pages.

**Solution :**
- X-Frame deny header for PHP. `<?php header ( "X-Frame-Options: DENY" ); ?>`
- Script by using Javascript.
<pre>
&lt;style id=&quot;antiClickjack&quot;&gt;body{display:none !important;}&lt;/style&gt; 
&lt;script type=&quot;text/javascript&quot;&gt; 
if (self === top) { 
	var antiClickjack = document.getElementById(&quot;antiClickjack&quot;); 
	antiClickjack.parentNode.removeChild(antiClickjack); 
} else { 
	top.location = self.location; 
} 
&lt;/script&gt;
</pre>

-------------------------------------------------------------------------------------------------------------------------
### 6. Weak Password Policies

**6.1. One Way Hashing**

All passwords are stored in basic encoded format. This almost equals to plain text format. This we changed into strong hashing algorithm based password encryption login.

The following API's can be used to create the strong one way hashing using SHA512

+ crypt()
+ hash()

Which API have to used in the project is under discussion. Also `password_hash()` API also in the part of discussion.

**6.2. Password Policies**

Previously passwords are accepted without any logics. To resolve this we implemented some policies as per industry standard.

The password policies are,
+ Should have minimum length of 8 characters and maximum 15 characters.
+ Should contain atleast one uppercase letter.
+ Should contain atleast one lowercase letter.
+ Should contain atleaset one number.
+ Should contain atleaset one special character.

**6.3. Implementation Places**

+ Create user with login
+ Reset Password Links
+ Forgot Password Links 

-------------------------------------------------------------------------------------------------------------------------
### 7. Insecure Session Management

User can login to the applications/portal. After successful login the session id is stored on the cookie. If user logout the session file should be destroyed on the server. 

**Problem:** But as per PHP GC will clear the session file on random timing basis. Because of this if user/hacker took the session id details from cookie and then he can add/edit the user details without login to the system.

**Solution:** To solve the problem 
+ Before logout all the session details needs to be cleared. 
+ The cookie should be destroyed. 
+ The session id should be changed.

-------------------------------------------------------------------------------------------------------------------------
###8. Captcha Integration

Captcha's are used to secure the applications open forms like contact us and login page forms. This will increase the complexity to the user/hacker to automate the process.

+ Captcha will prevent the JUNK data posting to the applications.
+ Differentiate the users and automation scripts.

We integrated secure image captcha this contains the image lines and rotated texts to increase the complexity.

**Implemented Places**

+ Forgot password link and related process
+ All open(non-login) forms

-------------------------------------------------------------------------------------------------------------------------
### 9. Secure File Upload 

**Problem :** User can upload any files to the system for example all the logo's should be an image. But user allowed to upload word/PHP files to the system. When viewing the files on the UI this scripts can possible to execute on the server.

**Solution :** We implemented the functionalities to verify the allowed file types(validating file mimes instead of extension). Also we verifying the files names with XSS library as discussed in point 3.

-------------------------------------------------------------------------------------------------------------------------

### 10. Information Obtaining

+ Set the cookie insecure flag
+ Disable expose PHP flag
+ Disable Apache Server Signature
+ Create default 404 Error Page (Custom Error Pages Required)
+ ETag Fixes
+ Remove metadata from all files.

-------------------------------------------------------------------------------------------------------------------------
### 11. Version Obtaining

Related to Denial Of Service(DoS) attack. Hacker can obtain the server PHP version details. By using this version he can do Code Execution and a Bypass to read arbitrary internal files.

**Solution 1:** expose_php Off

To stop showing the version details in the HTTP headers. To disable this open the PHP main configuration files php.ini and set the expose_php flag value as Off.

**Solutions 2:** Apache Server Signature

To stop showing the server details incase of server errors and HTTP headers we have to disable the server signature on Apache Configurations.

-------------------------------------------------------------------------------------------------------------------------
### 12. Version Migration

- Updating PHP to the latest version
	+ Replacing the deprecated API's with latest API's(Example mysql_*, ereg_*)
	+ 
	
- Updating MySQL to the latest version
	+ Migrating the database tables to the new MySQL standard with migration scripts

-------------------------------------------------------------------------------------------------------------------------	
### 13. Insecure Protocols
The SSL protocol 3.0 design error, uses nondeterministic CBC padding, which makes it easier for **man-in-the-middle** attacks. This issue has been resolved in the server via configurations.

**Solution 1:** Disable SSLv3 support to avoid this vulnerability.

+ **nginx:** list specific allowed protocols in the "ssl_protocols" line. Make sure SSLv2 and SSLv3 is not listed. For example: ssl_protocols TLSv2 TLSv1.1 TLSv1.2;

+ **Apache:** Add -SSLv3 to the "SSLProtocol" line.

**Refs:** 
+ https://www.openssl.org/~bodo/ssl-poodle.pdf
+ http://www.securityfocus.com/bid/70574

-------------------------------------------------------------------------------------------------------------------------
### 14. Weak SSL Ciphers

Secure Sockets Layer (SSL v2/v3) and Transport Layer Security (TLS ) protocols provide integrity, confidentiality and authenticity services to other protocols that lack these features.

The described attack is to inject a malicious javascript into the victims browser that would ensure that there are multiple connections being established with a target website and the same HTTP cookie is sent multiple times to the website in encrypted form. This provides the attacker a large set of ciphertext samples, that can be used for statistical analysis. If this attack is carried out and an HTTP cookie is recovered, then the attacker can then use the cookie to impersonate the user whose cookie was recovered.
This attack is not very practical as it requires the attacker to have access to millions of samples of ciphertext, but there are certain assumptions that an attacker can make to improve the chances of recovering the clear text from cihpertext. For examples HTTP cookies are either base64 encoded or hex digits. This information can help the attacker in their efforts to recover the cookie.

**Solution 1:**
RC4 should not be used where possible. One reason that RC4 was still being used was BEAST and Lucky13 attacks against CBC mode ciphers in SSL and TLS. However, TLSv1.2 or later address these issues.

**Refs :** http://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2013-2566

-------------------------------------------------------------------------------------------------------------------------
### 15. Data Tempering

The Web Parameter Tampering attack is based on the manipulation of parameters exchanged between client and server in order to modify application data, such as user credentials and permissions, price and quantity of products, etc. Usually, this information is stored in cookies, hidden form fields, or URL Query Strings, and is used to increase application functionality and control.

**Solution :**
It is correct to control what users can or cannot send through the web graphical interface, but if those values are passed by parameter in a query, they must be controlled at the server side to check if they comply with the expected limitations of this values. If received values are out of what is expected the query should not be taken in to account.
By using encryption methods we have fixed it.

-------------------------------------------------------------------------------------------------------------------------
### 16. Configuration Issues

-- Check that the file format is the expected and inspect the contents for malicious code.

**Solution :**
File type is validated using mime type and it's configurable.