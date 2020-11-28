# Security considerations
## SSL
We rely on HTTPS to encrypt the communication between the user and the webserver. Usually one would buy a SSL certificate from a trusted CA (Certificate Authority), however due to convenience reasons we generated our own certificate (self-signed).

## Authorization
### User actions
Before executing any action that can only be accessed by a logged-in user, the client checks whether the current session is that of a logged in user. 

![alt text](https://github.com/gurubib/pangolin-webshop/blob/master/img/static_page_images/only_logged_in_error.png)

### Administrator actions
Before executing any action that can only be accessed by an administrator, the client checks whether the session of the currently logged in user is that of the administrator.

![alt text](https://github.com/gurubib/pangolin-webshop/blob/master/img/static_page_images/only_admin_error.png)

## Validations
### Register
* all fields are required (form cannot be submitted without them)
* all text fields have a maximum character limit
* allow only alphanumeric characters in username
* check if email has valid format
* check if passwords match
* checks if password has a minimum length of 6

### Login
* all fields are required (form cannot be submitted without them)
* all text fields have a maximum character limit
* allow only alphanumeric characters in username

### Comment
* comments have a limit of maximum 100 characters

### Search
* queries have a limit of 20 characters

# Demos
## User uploads file then comments
![alt text](https://github.com/gurubib/pangolin-webshop/blob/master/img/static_page_images/user_upload_comment.gif)
## Administrator edits user info, then deletes him
![alt text](https://github.com/gurubib/pangolin-webshop/blob/master/img/static_page_images/admin_edit_delete.gif)

# Static pages
## Home page
![alt text](https://github.com/gurubib/pangolin-webshop/blob/master/img/static_page_images/home.png)
## Show page
![alt text](https://github.com/gurubib/pangolin-webshop/blob/master/img/static_page_images/show_top_half.png)
![alt text](https://github.com/gurubib/pangolin-webshop/blob/master/img/static_page_images/show_bottom_half.png)
## Log in page
![alt text](https://github.com/gurubib/pangolin-webshop/blob/master/img/static_page_images/log_in.png)
## Register page
![alt text](https://github.com/gurubib/pangolin-webshop/blob/master/img/static_page_images/register.png)
## Search
![alt text](https://github.com/gurubib/pangolin-webshop/blob/master/img/static_page_images/search.png)
## Upload page
![alt text](https://github.com/gurubib/pangolin-webshop/blob/master/img/static_page_images/upload.png)
## Admin page page
![alt text](https://github.com/gurubib/pangolin-webshop/blob/master/img/static_page_images/admin_page.png)
## Edit profile page
![alt text](https://github.com/gurubib/pangolin-webshop/blob/master/img/static_page_images/edit_profile.png)