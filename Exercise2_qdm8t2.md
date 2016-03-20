# Exercise 2
* Author
    * Quinton Miller  
* Sections
    * User Connections
    * Security  
  
## User Connections
### Requirements Analysis
**User Requirements**
* Use Cases
    * User wanting to add a Friend.
    * User wanting to block a User.
    * User wanting to communicate with a User.
    * User wanting to see Mutual Friends.
* Functional
    * A User must be able to send a "Friend Request" to a different User.
    * A User must be able to delete a Friend.
    * A User must be able to block another User.
    * A User must be able to post on a Friend's Profile.
    * A User must be able to accept or deny a received Friend Request.
    * A User must be able to view Friend Requests they have received.
    * A User must be able to invite Non-Users.
    * A User must be able to make their Profile only visible to Friends.
    * A User must be able to view Mutual Friends of another User.
    * A User must be able to Tag a Friend in a Post.
* Non-Functional
    * A User should not be limited to a certain number of Friends.
    * A User should expect their Friendships to only be changed by their or their Friend's actions.

**System Requirements**
* Use Cases
* Functional
    * The System must be able to generate recommended Users to add as a Friend.
    * The System must be able to retrieve a list of a User's Friends.
    * The System must be able to display when a User has a message.
    * The System must be able to determine if a User is a Friend of another User.
    * The System must be able to create a Friendship between two Users.
    * The System must be able to link to a User's Profile through a Tag.
* Non-Functional
    * The System must be able to handle large amounts of User Relationships.
    * The System should only allow a Friendship to be made if both Users accept it.
    * The System should not show hidden information to Non-Friends.
  
### Software Design
* Screens
    * [Mutual Friends](http://i.imgur.com/3gYSAw1.png)
    * [Non-Friend's Profile](http://i.imgur.com/3gYSAw1.png)
    * [Friend's Profile](http://i.imgur.com/QX8caJg.png)
    * [Friend Request](http://i.imgur.com/5xBGcDS.png)
* Tables
    * [Friendship ERD](http://i.imgur.com/N5FDLfG.png)
* Software Components
    * [Friendship Flow Chart](http://i.imgur.com/74vvuPD.png)
  
## Security  
### Requirements Analysis
**User Requirements**
* Use Cases
    * Logging In
    * Logging Out
    * Creating an Account
    * Changing Password
    * Forgot Password
* Functional
    * A User must be able to log in with the Password provided on Account creation.
    * A User must be able to access Account if Password is forgotten.
    * A User must be able to change their Password, if they are logged in.
    * A User must be able to view pages that they are allowed to.
    * A User must not be able to view pages that they are not allowed to.
* Non-Functional
    * A User should only have to log in once every week.
    * A User should expect that only a Person that knows their email and password can log in.
    * A User should expect to log in quickly.
    * A User should expect pages made private are only visible to the People/Users they intend to see them.

**System Requirements**
* Use Cases
    * Creating a User Account
    * Authenticating a User
    * Detecting Brute Force attempts
    * Checking a User's permissions
* Functional
    * The System must be able to detect if a User's Password is being brute forced.
    * The System must not allow a User to alter Cookies to gain access to another User's account.
    * The System must hash and salt User Passwords.
    * The System must allow a User to retrieve a lost Password.
    * The System must check on each Page if the User is logged in and has access to that Page.
    * The System should never let a User see a Page they are not allowed to see.
* Non-Functional
    * The System should not store Passwords.
    * The System should not leak User Passwords, if the DB is compromised. 
    * The System should be able to verify a User's authenticity consistently and quickly.
  
### Software Design
* Screens
    * None
* Tables
    * [Password ERD](http://i.imgur.com/krBdfOj.png)
    * [Session ERD](http://i.imgur.com/J15xilU.png)
* Software Components
    * [View Page Authentication Flow Chart](http://i.imgur.com/KAd6v1N.png)
    * [Log-in Authorization Flow Chart](http://i.imgur.com/yRuoBET.png)