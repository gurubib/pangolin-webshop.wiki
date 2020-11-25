- ssl -> HTTPS
- parser with hash (change parser binary is not allowed)
- docker
- extract passwords and other secrets from configs
- jwt token authentication and logout
- repository class and methods with naming convention (protect from SQL injections)
- passwords stored in hash form
- DTO - access control and validation (only the required fields and only those which met the requirements)
- an existing file could not be overwritten by a new one
- an existing username could not be overwritten by a new one
- ROLEs -> admin can handle everything while simple users can not change their data and delete accounts (they has to ask the admin to do that)
- admin  
> admin role can only added from config  
> only one admin allowed  
> admin can not be modified and could not be deleted  