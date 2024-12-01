# Authentication System

## Introduction 

The authentication system is a cornerstone of the platform, ensuring secure access to user accounts and safeguarding sensitive data. It leverages three core technologies to provide robust and scalable security:

**MySQL** for efficient storage of user data and authentication records.
**JSON Web Tokens (JWT) **for managing user sessions securely and efficiently.
**DUO** for Two-Factor Authentication (2FA) to add an extra layer of protection against unauthorized access.
By combining these technologies, the authentication system ensures that only verified users can access the platform while mitigating common security threats like session hijacking, brute force attacks, and credential theft. This is important since access to this data can allow people to sign into other UConn services, which can cause issues with things for the students like their financial aid, assignments, email, etc.

## System Architecture
### Overview of Authentication Flow
The authentication system is designed to handle both login and session management seamlessly:

1. A user submits their credentials through the login form.
2. The system validates the credentials against records in the MySQL database.
3. Upon successful validation, a JWT is generated and sent to the client.
4. The client includes the JWT in headers for subsequent requests to authenticate with the server.
5. If 2FA is enabled, the login process includes an additional verification step using DUO before granting access.
6. This flow ensures both security and a user-friendly experience.

### Components
### MySQL

MySQL serves as the primary database for storing user credentials, 2FA settings, and session metadata. User data, including hashed passwords and 2FA configurations, is stored in structured tables with strict access controls.

### JSON Web Tokens (JWT)

JWTs handle session management. Each token includes a payload containing user-specific information (e.g., user ID) and is signed with a secret key to ensure integrity. JWTs are stateless, reducing the need for server-side session storage.

### DUO for Two-Factor Authentication (2FA)

DUO is integrated into the authentication flow, providing multi-factor authentication through push notifications, phone calls, or verification codes. It adds an extra layer of security, requiring both something the user knows (password) and something they have (mobile device).

## User Authentication Process
### Login Workflow
The login process follows these steps:

1. User Submits Credentials: The username and password are sent to the server over a secure HTTPS connection.
2. Credentials Validation: The server compares the submitted credentials against the hashed password stored in the MySQL database.
3. Token Issuance: If the credentials are valid, a JWT is generated, signed, and sent to the client.
4. 2FA Verification (if enabled):
>*  The server triggers a DUO verification request.
>*  The user must approve the request on their device or provide a code.
>*  Only after successful verification does the system grant access.

### Token-Based Authentication
* Token Generation: JWTs include a payload with claims like user ID and expiration time. The token is signed using a secret key, ensuring it cannot be tampered with.
* Token Validation: For each authenticated request, the server verifies the token’s signature and checks its expiration.
* Expiration and Revocation: Tokens are time-bound, and expired or revoked tokens are rejected. A blacklist mechanism is optionally used for manual token revocation.
### Two-factor authentication (2FA)
* Activation: Users can enable 2FA via their account settings. The platform integrates with DUO to manage this feature.
* Verification Methods: DUO offers flexible options, including push notifications, one-time codes, or phone calls.
* Fallback Options: Backup codes or alternate verification methods ensure users can regain access if their primary device is unavailable.

## Database Design
### Key Tables in MySQL
The authentication system relies on several key tables:

### Users Table:

Stores user-specific information, including:
id: Primary key.
username: Unique identifier.
password_hash: Hashed and salted password.
is_2fa_enabled: Boolean indicating if 2FA is active.

### Tokens Table:

Fields include:

token_id: Unique identifier.
user_id: Reference to the user.
expiry: Expiration timestamp.

### Data Security

Hashing Algorithms: Passwords are hashed using secure algorithms like bcrypt or Argon2, ensuring they cannot be reversed.
Access Controls: Database permissions are restricted to minimize the risk of unauthorized access.

## Security Best Practices Implemented
### Password Hashing

All passwords are hashed using a salt and a strong iterative hashing algorithm.
This ensures that even if the database is compromised, the original passwords cannot be retrieved.

### Token Security

JWTs are signed with a secret key, preventing unauthorized token creation.
Expiration times are set to limit the lifespan of tokens and reduce their risk if exposed.

### 2FA Implementation

DUO adds an additional layer of security, mitigating risks from stolen credentials.
The platform enforces 2FA for administrative accounts to protect high-privilege actions.

### Database Security

Sensitive fields in the database are encrypted.
Regular database backups ensure data integrity and recovery.

## Common Scenarios and Troubleshooting
### Lost Passwords

Users can initiate a password reset process.
The platform sends a verification email with a time-limited link to reset the password.

### Expired/Invalid Tokens

Users attempting to use expired tokens are prompted to log in again.
Blacklisted tokens are stored in the Tokens Table and rejected during validation.

### 2FA Issues

Users unable to access their 2FA device can use backup codes or request help from support to disable 2FA temporarily.

### Future Enhancements
To stay ahead of evolving security needs, the following enhancements are planned:

* Biometric Authentication: Integration with fingerprint or facial recognition systems.
* Adaptive Security Measures: Using AI to monitor login behavior and flag suspicious activity.
* Granular Session Controls: Allowing users to manage active sessions, including remote logout.

These improvements will further enhance the security and usability of the authentication system.

## Conclusion
The authentication system combines modern security practices with user-friendly features to ensure a safe and seamless experience for all users. By integrating MySQL, JWTs, and DUO, the platform achieves a balance between robust security and ease of use. As security threats evolve, the system is designed to adapt, ensuring continued protection for user accounts and data.

