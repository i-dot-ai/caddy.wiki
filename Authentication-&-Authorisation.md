## What is the difference between Authentication and Authorisation?

*Authentication* is the act of proving who you are, for example, logging in to your gmail account.

*Authorisation* is the act of allowing or denying access to certain resources or parts of a system, _after_ you've authenticated. For example, do you have access to view a certain google drive file, after logging in to your gmail account.

## How is this handled in caddy

Caddy currently has 2 ways to authorise with the system, and a single way to authenticate with i.ai infrastructure.

For all of our apps, we use keycloak at the load balancer within AWS to intercept any requests heading to our services, and redirect for authentication to our keycloak instance. Here we currently manually add users or use SSO to allow users to login to our service. Once logged in to keycloak, users are forwarded with an authentication header to our applications.

In caddy, users will land either on the admin page, or come in to the application via the MCP interface, where we use a permission's matrix in the backend to authorise users for certain actions, namely we have two user levels - user and admin:

- User - can view information about a collection they are added to, and upload files
- Admin - can create, delete and edit collections. Can also add users and files to a collection

