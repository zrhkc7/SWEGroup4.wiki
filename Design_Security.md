# Security - Design
* Author
    * Quinton Miller

## Tables
### Password ERD
The Password Table allows for Login Authentication using a Salt + Hash method. It also allows for Brute Force testing.  
![Password ERD](http://i.imgur.com/krBdfOj.png)

### Session ERD
The Session Table allows for page-to-page Authentication by verifying that the User has logged in. It also allows for the expiration of Sessions, so that the User is forced to Login after a certain amount of time.  
![Session ERD](http://i.imgur.com/J15xilU.png)  

## Software Components
### View Page Authentication Flow Chart
This is the flowchart for the per-page Authentication. It verifies that a User's Session is valid and that they are allowed to view the Page. If the User fails any test, then they are put on the homepage. Otherwise, the User is allowed to go to the requested Page.  
![View Page Authentication Flow Chart](http://i.imgur.com/KAd6v1N.png)

### Log-in Authorization Flow Chart
This is the flowchart for the Login Authentication. It utilizes Salt + Hashing and Brute Force detection.  
![Log-in Authorization Flow Chart](http://i.imgur.com/yRuoBET.png)