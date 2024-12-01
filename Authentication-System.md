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




