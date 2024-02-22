# What is identity and access management?

Identity and access management (IAM) ensures that the right people (identity) can access the right resources at the right times, for the right reasons (access management).
In simple words, this is great/complete security system to use before entering into actual application execution. This decides who are allowed and what is allowed. Complete Authentication and Authorization takes care by IAM.


Ex: Searching house for rent, 

Your identity will be verified and allowed for house visit is called Authentication. You are allowed to enter.

![image](https://github.com/anithave/iam/assets/16027856/4f18229f-e3b6-4122-9b51-2ea07ba42ec2)

When you are OK and close the formalities, You are allowed to access the house is called Authorization.

## Zero Trust Security Model
 
Zero trust is the new standard in network security that strictly limits user access based on a dynamic authorization policy. A zero trust security model framework requires all users inside and outside the organization’s network to be authenticated, authorized, and continuously validated for security configuration and posture before accessing applications and data.
In simple words, security needs to be applied to everyone. There is no way of trust.

### Authentication:
Authentication is the process of determining whether someone, or something, is who or what they say they are. In simple words you are allowed to enter.
We have verities of Authentication mechanism. That differentiate based on 3 factors.

![image](https://github.com/anithave/iam/assets/16027856/8d2eaba1-0078-435e-b5bb-c31617780dd2)

Few Authentication methods here for you:

**[Single-factor, Two-factor, and Multi-factor Authentication]**: These Authentication methods tells, how many factors need to be used for.. Like even after entering password, it will cross check your identity by OTP.

**[Passwordless Authentication]** : Without password, that means it can be authenticated what you are factor ex:fingerprint, 

**[Certificate-based Authentication]**: With certificate-based authentication, digital certificates are used to prove users’ identities.

**[Token-based Authentication]**: users are verified and granted a token that allows them to access specific resources for a limited period of time. Ex: Bus pass, library card etc. Ex: SAML and OIDC.

**[Single Sign-On (SSO)]**: Login once and access all applications which are allowed for you.
