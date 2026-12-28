# Lab 2 – Implementing a Secure Password Policy and Enabling MFA

This lab demonstrates how to design and enforce a strong password policy in AWS IAM, and how to secure the root account by enabling Multi-Factor Authentication (MFA).

---

## Objective
Implement a password policy and protect the root account by requiring MFA for access.

---

## Steps Performed
1. Created and implemented a custom password policy:
   - Minimum length of 8 characters  
   - Must contain uppercase and lowercase letters  
   - Must include at least one number and one special character  
2. Configured password reuse prevention to block the last 10 passwords.  
3. Enabled MFA for the root account to prevent unauthorized access.  
4. Installed and activated the MFA device, verifying successful registration.  
5. Tested login to confirm MFA prompt and secure access control.

---

## Key Takeaways
- Strong password policies mitigate brute-force and credential-stuffing attacks.  
- Preventing password reuse enforces better long-term account hygiene.  
- Securing the root account with MFA is critical since it holds unrestricted privileges.  
- NIST SP 800-63B favors longer passwords and MFA over character rules. AWS allows a minimum length of up to 128, so 14 or more characters would be a stronger choice than 8.  

---

## Screenshots

![Password policy settings](images/password-policy-settings.png)  
*Custom password policy: minimum length, character requirements, and reuse prevention.*

![MFA recommendation](images/mfa-setup-start.png)  
*The IAM dashboard recommending MFA for the root user.*

![MFA device setup](images/setup-mfa.png)  
*Registering an authenticator app as the MFA device.*

![MFA sign-in prompt](images/mfa-sign-in-prompt.png)  
*The sign-in page now asks for an MFA code.*

![IAM dashboard](images/iam-dashboard.png)  
*The dashboard confirming that the root user has MFA and no access keys.*

![AWS CLI installed](images/Completed_AWS_CMD.png)  
*AWS CLI installed for use in the next lab.*

![AWS CLI version](images/aws-version.png)  
*Confirming the CLI version.*

---

[Previous: Lab 1](../lab01-iam-user/README.md) | [All labs](../README.md) | [Next: Lab 3](../lab03-access-keys/README.md)
