# The server
The server is a JAVA based Spring Boot REST API server. It handels the users' and the admin's use-cases and also generate the preview with the help of the [[Parser]] from the uploaded CAFF files.

## Security considerations
- **ssl -> HTTPS**:  
- **parser with hash (change parser binary is not allowed)**:  
- **docker**:  
- **extract passwords and other secrets from configs**:  
- **UUID**:
- **JWT token based authentication and logout:** the JWT tokens provides a stateless way to met authentication requirements on the required endpoints. Sadly the logout is has to be stateful since the only stateless way is when everyone will be logged out at the same time with an invalidation which is not acceptable in the application. We considered that the best way to perform the logout is a "blacklist" stored in the DB which provides a set from the tokens which expired and can not further used. Of course this list is maintained frequently because after the token really expired we do not need to store it in the blacklist.  
- **repository interfaces and methods with naming convention (prevent SQL injections):** the server manipulate the database only from JPA with
```@Repository```
annotated interfaces which implements the CRUD functions. The JPA provides some way to handle securely database with parameters. One of them is to use JPA's naming convention which generated secure methods which not allow the SQL injection. The server use only this type of methods to handle the DB.  
- **passwords stored in hash form**: in the DB there are not allowed plain text passwords. The application stores only the passwords' HASH value and the password validation is based on a secure library is provided by the framework.  
- **DTO - access control and validation**: the usage of Data Transfer Objects is a simple way to have access control. We always use DTOs to send messages between the server and the client so we could dispatch only the relevant fields between them. (The entities should never send through the internet.) Another advantage of the use of DTOs is that the server can validate the given input fields in an automated way based on annotations. Of course there are some advanced validation in the source code but the simple requirements can checked this way.   
- **an existing file could not be overwritten by a new one**: the server could only create non existing files. When someone tries to send a file with a name which existing already in the system then there will be no overwritten. This action is not allowed.  
- **an existing username could not be overwritten by a new one**: the server could only register users with non existing usernames. When someone tries to register a user with a username which existing already in the system then there will be no overwritten or something like that. This action is not allowed.  
- **ROLEs**: admin can handle everything while simple users can not change their data and delete accounts (they has to ask the admin to do that).
- **admin**: there are some rules around the admin role: _**1.**_ admin role can only added from config, _**2.**_ only one admin allowed, _**3.**_ admin can not be modified and could not be deleted   