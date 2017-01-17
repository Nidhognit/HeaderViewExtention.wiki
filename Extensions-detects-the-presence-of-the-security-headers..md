And then makes an assessment on the security of the application.

Evaluation is done from A to F, where A - the best estimate, F - the worst.
The assessment is currently taking the following headers:

* **content-security-policy** (_must no have 'unsafe-inline', 'data:', 'eval'_)
* **strict-transport-securit** (_must be  strict-transport-security: max-age=15552000; or more_)
* **public-key-pins** (optional https://wiki.mozilla.org/Security/Guidelines/Web_Security#HTTP_Public_Key_Pinning)
* **x-content-type-option**s (_must be - x-xss-protection: nosniff_;)
* **x-frame-options** (_must be - x-frame-options: deny || sameorigin_)
* **x-xss-protection** (_must be - x-xss-protection: 1; mode=block;_)

**Additionally:**
* The rating is reduced if at header, you was determine the type of server or the software language that is used on the server.
* The rating is significantly reduced when using a vulnerable version of the server or software language (more in section 4).
