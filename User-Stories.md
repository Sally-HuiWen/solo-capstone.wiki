# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, first name, last name and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-up form.
      * So that I can seamlessly access the site's functionality, e.g. purchase products that are listed for sale
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.
    * This demo user will be a Seller and a Shopper user profile

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the home page, displaying products for sale.
      * So that I can easily log out to keep my information secure.

## 1. Kids

### Add Kids

* As a logged in user, I want to be able to add kids
  * When I'm on the `kids/add-new` page:
    * I can write add and submit a new kid.
      * So that I can post this kid's daily_logs in the future.

### Viewing Kids list

* As a logged in user, I want to be able to view all kids
  * When I'm on the `my-kids-list` page:
    * I can view all my kids
      * So that I can read kids information and post kids' daily_logs.

* As a logged in user, I want to be able to view my friends' kids
  * When I'm on the `current/friends` page:
    * I can view my friends' kids
      * So that I can read my friends' kids information and their kids' daily_logs.

### Updating Kids

* As a logged in user who added kids, I want to be able to edit kids information that I have added
  * When I'm on the `my-kids-list` page:
    * I can click "Update" in the specific kid tile to make permanent changes to that kid
      * So that I can fix any errors I make.

### Deleting Kids

* As a logged in user, I want to be able to delete any kid that I added
  * When I'm on the `my-kids-list` page:
    * I can click "Delete" in the specific kid tile to permanently delete that kid
      * So that when I realize that kids become too annoying and I do not feel like posting their daily_logs any more.

## 2. Daily_logs

### Create Daily_logs 

* As a logged in user, I want to be able to post daily_logs for kids that I have added.
  * When I'm on the `/kids/:kidId/daily-logs` page:
    * I can create and submit a new daily_log.
      * So that I can record and share this moment with my family members and friends

### Viewing Daily_logs 

* As a logged in user, I want to be able to view all daily_logs that I posted or my friends posted
  * When I'm on the `/kids/:kidId/dailyLogs` page:
    * I can view all daily_logs that I posted or my friends posted for that specific kid.

* As a logged in user, I want to be able to view a specific daily_log that I posted or my friends posted
  * When I'm on the `/dailyLogs/:dailyLogId` page:
    * I can view the specific daily_log that I posted or my friends posted for the specific kid.

### Updating Daily_logs 
* As a logged in user, I want to be able to update the daily_logs that I posted
  * When I'm on the `/dailyLogs/:dailyLogId` page:
    * I can click "update" in the daily log tile to make permanent changes to the daily_log that I have posted.
      * So that I can change my the daily_log that I have posted.

### Deleting Daily_logs 
* As a logged in user, I want to be able to delete the daily_logs that I posted.
  * When I'm on the `/dailyLogs/:dailyLogId` page:
     * I can click "Delete" in the daily log title to permanently delete the daily_log that I have posted.
      * So that when I change my mind not to record or share this moment.

## 3. Friendships

### Send a Friend Request

* As a logged in user, I want to be able to send a friend request to another user
  * When I'm on the `/friendships/new` page:
    * I can send a friend request to anther user
      * So that I and my friend  can view my each other's kids, daily_logs, click likes, and leave comments on on each other's daily_logs

### View Friend Requests received

* As a logged in user, I want to be able to view all friends requests that I received(status:pending)
  * When I'm on the `/current/friends` page:
    * I can view all the friends requests that I have received

### Accept Friend Requests

* As a logged in user, I want to be able to accept or deny friend requests that I have received.
  * When I'm on the `current/friends` page:
    * I can click "Accept" to accept a friend request
      * So that I and my friends could review each other's kids, daily_logs, click likes, and leave comments
 
  * When I'm on the `/current/friends` page:
     * I can click "Deny" to decline a friend request
      * So that random person can not view my kids information, daily_logs, click likes, and leave comments

### Delete a friend

* As a logged in user who has posed daily_logs, I want to be able to delete my daily_logs.
  * When I'm on the `/current/friends` page:
     * I can click "Remove Friend" to delete a friend from the friends list
      * So that when I unfriend with those users

* As a logged in user who has send a friend request and got denied, I want to be able to cancel the friend request.
  * When I'm on the `/current/friends` page:
     * I can click "Cancel Request" to cancel a friend request that got denied by other user
      * So that when I cancel the friendship.

## 4. Likes

### Click to like

* As a logged in user who has friends, I want to be able to leave a comment on my own daily_logs and friends' daily_logs.
  * When I'm on the `/kids/:kidId/dailyLogs` page:
    * I can create and submit a new comment on a specific daily_log
      * So that I can share my thoughts and interact with my friends.

### Click to unlike

* As a logged in user, I want to be able to view comments of daily_logs that I posted or my friends posted.
  * When I'm on the `/kids/:kidId/dailyLogs` page:
    * I can view the comments for daily_logs.

* As a logged in user, I want to be able to view comments of a specific daily_log that I posted or my friends posted.
  * When I'm on the `/dailyLogs/:dailyLogId` page:
    * I can view the comments for the specific daily_log.

### View likes
* As a logged in user who has commented the daily_logs that I posted or my friends posted, I want to be able to update my comments.
  * When I'm on the `kids/:kidId/dailyLogs` page:
    * I can click "Edit" to make permanent changes to the comment I have commented
      * So that I can change my comment.

* As a logged in user who has commented on a specific daily_log that I posted or my friends posted, I want to be able to update my comments.
  * When I'm on the `/dailyLogs/:dailyLogId` page:
    * I can click "Edit" to make permanent changes to the comment I have commented
      * So that I can change my comment.

### Deleting Comments  for daily_logs
* As a logged in user who has commented the daily_logs, I want to be able to delete my comments.
  * When I'm on the `kids/:kidId/dailyLogs` page:
     * I can click "Delete" to permanently delete the comment I have commented.
      * So that when I regret what I said.

* As a logged in user who has commented on a specific daily_log, I want to be able to delete my comments.
  * When I'm on the `/dailyLogs/:dailyLogId` page:
     * I can click "Delete" to permanently delete the comment I have commented.
      * So that when I regret what I said.


## 5. Comments

### Leave Comments 

* As a logged in user who has friends, I want to be able to leave a comment on my own daily_logs and friends' daily_logs.
  * When I'm on the `/kids/:kidId/dailyLogs` page:
    * I can create and submit a new comment on a specific daily_log
      * So that I can share my thoughts and interact with my friends.

### Viewing Comments  for a daily_log

* As a logged in user, I want to be able to view comments of daily_logs that I posted or my friends posted.
  * When I'm on the `/kids/:kidId/dailyLogs` page:
    * I can view the comments for daily_logs.

* As a logged in user, I want to be able to view comments of a specific daily_log that I posted or my friends posted.
  * When I'm on the `/dailyLogs/:dailyLogId` page:
    * I can view the comments for the specific daily_log.

### Updating Comments for daily_logs
* As a logged in user who has commented the daily_logs that I posted or my friends posted, I want to be able to update my comments.
  * When I'm on the `kids/:kidId/dailyLogs` page:
    * I can click "Edit" to make permanent changes to the comment I have commented
      * So that I can change my comment.

* As a logged in user who has commented on a specific daily_log that I posted or my friends posted, I want to be able to update my comments.
  * When I'm on the `/dailyLogs/:dailyLogId` page:
    * I can click "Edit" to make permanent changes to the comment I have commented
      * So that I can change my comment.

### Deleting Comments  for daily_logs
* As a logged in user who has commented the daily_logs, I want to be able to delete my comments.
  * When I'm on the `kids/:kidId/dailyLogs` page:
     * I can click "Delete" to permanently delete the comment I have commented.
      * So that when I regret what I said.

* As a logged in user who has commented on a specific daily_log, I want to be able to delete my comments.
  * When I'm on the `/dailyLogs/:dailyLogId` page:
     * I can click "Delete" to permanently delete the comment I have commented.
      * So that when I regret what I said.


