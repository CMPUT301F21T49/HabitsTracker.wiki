# Use Cases


### Use Case ID: UC1 | Use Case Name: Add a Habit  
**Created By: Justin | Last Updated By: Justin**  
**Date Created: 11/10/2021 | Date Last Updated: 14/10/2021**  

***

**Actors**  
- User  
- Database  

**Description**  
The user creates a new habit.  
**Trigger**  
User requests to create a new habit.  
**Preconditions**  
1. User is logged in  

**Postconditions**  
1. New Habit Added to Database  

**Normal Course**  
1.0.0. System prompts user for input  
1.0.1. User completes prompts  
(Alternative Course 1.1)  
1.0.2. User expresses to add habit  
1.0.3. Database adds habit  
**Alternative Course**  
1.1.0. Customer returns to  
**Exceptions**  
1.0.E.1. Invalid User Input (at step 1.0.1)  
- Invalid input is marked as incorrect  
- User must re-do input  

1.0.E.2. Database fails to add Habit (at step 1.0.3.)  
- User is sent back to system prompt with error message  

***
### Use Case ID: UC2 | Use Case Name: View Habit  
**Created By: Justin | Last Updated By: Justin**  
**Date Created: 11/10/2021 | Date Last Updated: 14/10/2021**  

***

**Actors**  
- User
- Database

**Description**  
View a selected habit details.  
**Trigger**  
User selects a Habit to view its details.  
**Preconditions**  
1. User is logged in
2. Habit exists

**Postconditions**  
1. Habit details remain the same  

**Normal Course**  
1.0.0. User selects a habit  
1.0.1. Habit details are displayed  
**Alternative Course**  
**Exceptions**  
1.0.E.1. Habit does not exist  
- User is sent to previous activity  

***
### Use Case ID: UC3 | Use Case Name: Edit Habit  
**Created By: Justin | Last Updated By: Justin**  
**Date Created: 11/10/2021 | Date Last Updated: 14/10/2021**  

***

**Actors**  
- User  
- Database

**Description**  
User edits selected habit.  
**Trigger**  
User requests to edit a habit.  
**Preconditions**  
1. User is logged in  
2. Habit exists  

**Postconditions**  
1. Edited Details are persistent  

**Normal Course**  
1.0.1. System prompts to edit Habit  
1.0.2. User inputs data  
(Alternative Course 1.1)  
1.0.3. User confirms changes  
1.0.4. Changes are reflected in the database  
**Alternative Course**  
1.1.0. User declines changes  
1.1.1. User is returned previous state  
**Exceptions**  
1.0.E.1 Users input is invalid  
- Invalid input is marked as invalid  
- User must re-do invalid input  

***
### Use Case ID: UC4 | Use Case Name: Delete a Habit  
**Created By: Justin | Last Updated By: Justin**  
**Date Created: 11/10/2021 | Date Last Updated: 14/10/2021**  

***

**Actors**  
- User
- Database  

**Description**  
User can delete a habit.  
**Trigger**  
User expresses desire to delete a habit.  
**Preconditions**  
1. User is logged in  
2. Habit exists  

**Postconditions** 
1. Habit is removed from habit list  

**Normal Course**  
1.0.0. System prompts user to delete habit  
(Alternative Course 1.1)  
1.0.1. User proceeds  
1.0.2. Habit is removed from Database  
1.0.3. All events associated to habit are deleted  
1.0.4. User is returned to previous system state  

**Alternative Course**  
1.1.0. User does not proceed  
1.0.1. User is returned to previous system state  
**Exceptions**  
1.0.E.1. Habit does not exist  
- User is returned to previous system state with error message  

***
### Use Case ID: UC5 | Use Case Name: Create Habit Event
**Created By: Justin | Last Updated By: Fan, Justin**  
**Date Created: 11/10/2021 | Date Last Updated: 14/10/2021**  

***

**Actors**  
- User  
- Database 

**Description**  
User is able to create a habit event.  
**Trigger**  
User expressed desire to create a habit event.  
**Preconditions**  
1. User is logged in
2. Habit exists

**Postconditions**  
Habit days of week updated/set  

**Normal Course**  
1.0.0. System prompts user for input  
1.0.1. User inputs data  
(Alternative Course 1.1)  
1.0.2. User proceeds  
1.0.3. Habit Event is added to database  
**Alternative Course**  
1.1.0. User does not proceed  
1.1.1. User is sent to previous system state  
**Exceptions**  
1.0.E.0. Database fails  
- User is sent to previous system state with error message to retry

1.0.E.1. User Input is Invalid  
- Invalid texts are marked as invalid
- User is re-prompted to input data

***

### Use Case ID: UC6 | Use Case Name: View Habit Event
**Created By: Justin | Last Updated By: Justin, Fan**  
**Date Created: 11/10/2021 | Date Last Updated: 15/10/2021**  

***

**Actors**  
- User
- Database

**Description**  
User is able to view Habit Event details.  
**Trigger**  
User expresses desire to view Habit Event.  
**Preconditions**  
1. User is logged in  
2. Habit Event Exists  

**Postconditions**  
1. Habit Event details remain the same  

**Normal Course** 
1.0.0. System lists Habit Events
1.0.1. User selects desired Habit Event to view 
1.0.2. System displays Habit Event details
(Alternative course 1.0)
1.0.3. User clicks 'Escape' to return to the previous system state  
**Alternative Course**  
1.1.0. User does not proceed
1.1.1. User is returned to the previous System state
**Exceptions**  
1.0.E.0. Habit Event does not exist  
- User is returned to previous system state  

***

### Use Case ID: UC7 | Use Case Name: Edit Habit Event
**Created By: Justin | Last Updated By: Justin, Fan**  
**Date Created: 11/10/2021 | Date Last Updated: 15/10/2021**  

***

**Actors**  
- User
- Database

**Description**  
User is able to edit a Habit Events details.  
**Trigger**  
User clicks 'Edit' button while viewing a Habit Event
**Preconditions**  
1. User is logged in
2. Habit Event exists

**Postconditions**  
1. Changed details are persistent  
2. Database is updated

**Normal Course**
1.0.0. System lists Habit Events
1.0.1. User selects desired Habit Event to edit  
1.0.2. User clicks 'Edit' button
1.0.3. System prompts user for new Event Habit details  
(Alternative Course 1.0)  
1.0.4. User proceeds with edit  
1.0.5. Database is updated with new information  
**Alternative Course**  
1.1.0. User does not procced  
1.1.1. User is returned to previous state  
**Exceptions**  
1.0.E.0. Database fails to update  
- User is returned to prompt  

***

### Use Case ID: UC8 | Use Case Name: Delete Habit Event
**Created By: Justin | Last Updated By: Justin, Fan**  
**Date Created: 11/10/2021 | Date Last Updated: 15/10/2021**  

***

**Actors**  
- User
- Database

**Description**  
User can delete a Habit Event.  
**Trigger**  
User expresses desire to delete Habit Event.  
**Preconditions**  
1. User is logged in
2. Habit Event Exists

**Postconditions**  
1. Habit Event is removed
2. Habit is notified of Event Habit's removal
3. Database is updated

**Normal Course** 
1.0.0. System lists Habit Events
1.0.1. User selects desired Habit Event to delete  
1.0.2. User clicks 'Delete' button
1.0.3. System prompts user to delete Habit Event  
(Alternative Course 1.0)  
1.0.1. User proceeds  
1.0.2. Database is updated  
**Alternative Course**
1.1.0. User does not proceed  
1.1.1. User is returned to previous state    
**Exceptions**  
1.0.E.0. Database fails  
- User is returned to previous state with error message

1.0.E.1. Event Habit does not exists  
- User is returned to previous state with error message    
***

### Use Case ID: UC9 | Use Case Name: Send Follow Request
**Created By: Justin | Last Updated By: Justin**  
**Date Created: 11/10/2021 | Date Last Updated: 14/10/2021**  

***

**Actors**  
- User
- Database

**Description**  
User is able to request to follow another user.  
**Trigger**  
User expresses desire to follow another user.  
**Preconditions**  
1. User is logged in
2. Other user exists

**Postconditions**  
1. A Follow request is sent

**Normal Course**  
1.0.0. User is prompted for another user's unique identification  
(Alternative Course 1.0)  
1.0.1. User sends request  
1.0.2. Database stores request  
**Alternative Course**  
1.1.0. User does not send request  
**Exceptions**  
1.0.E.0. Other User does not exist  
- Prompt is shown an error message  

1.0.E.1. Database fails  
- An error message is shown to user to retry  

***

### Use Case ID: UC10 | Use Case Name: Accept/Deny Follow Request
**Created By: Justin | Last Updated By: Justin, Fan**  
**Date Created: 11/10/2021 | Date Last Updated: 15/10/2021**  

***

**Actors** 
- User
- Database

**Description**  
User is able to deny/accept follow requests  
**Trigger**  
User selects a follow request  
**Preconditions**  
1. User is logged in
2. User has follow requests

**Postconditions**  
1. Users decision broadcast to database
2. User's followers status updated 

**Normal Course**  
1.0.0. User is prompted to accept or deny follow request  
(Alternative Course 1.0)  
1.0.1. User accepts follow request  
1.0.2. Follow request is removed from database  
1.0.3. Other user's follows are updated  
1.0.4. Followers add to user's follower list
**Alternative Course**  
1.1.0 User denies follow request  
1.1.1. Follow request is removed from database  
**Exceptions**  
1.0.E.0. Database fails  
- User sent to previous state with error message to retry

1.0.E.1. User ceases to exist  
- Follow requests are removed

***

### Use Case ID: UC11 | Use Case Name: View Other Users Habits
**Created By: Justin | Last Updated By: Justin**  
**Date Created: 11/10/2021 | Date Last Updated: 14/10/2021**  

***

**Actors**  
- User
- Followed Users
- Database

**Description**  
User can read their followed users' habits  
**Trigger**  
User expressed desire to read a user's habits  
**Preconditions**  
1. User is logged in
2. Followed User exists

**Postconditions**  
1. Followed User's habit remain the same

**Normal Course**  
1.0.0. User selects a followed user to view habit  
1.0.1. System shows followed user's habits  
**Alternative Course**  
**Exceptions**  
1.0.E.0. Database fails  
- User is sent to previous system state

***

### Use Case ID: UC12 | Use Case Name: Search Other Users
**Created By: Justin | Last Updated By: Justin**  
**Date Created: 11/10/2021 | Date Last Updated: 14/10/2021**  

***

**Actors**  
- User
- Other Users
- Database

**Description**  
User is able to search for other users by unique identification  
**Trigger**  
User expresses desire to search for another user.  
**Preconditions**  
1. User is logged in

**Postconditions**  
1. User's query is processed

**Normal Course**  
1.0.0. System prompts user to search for another user  
1.0.1. User complete prompt  
1.0.2. Resulting query is displayed  
**Alternative Course**  
**Exceptions**  
1.0.E.0. Database fails  
- User is sent to previous system state with error message

***

### Use Case ID: UC13 | Use Case Name: Complete a Habit Event
**Created By: Justin | Last Updated By: Justin**  
**Date Created: 11/10/2021 | Date Last Updated: 11/10/2021**  

***

**Actors**  
- User
- Database

**Description**  
User is able to complete a habit event.  
**Trigger**  
User expresses desire to complete a habit event.  
**Preconditions**  
1. User is logged in
2. Habit Event exists

**Postconditions**  
1. Habit Event is updated
2. Corresponding Habit is updated

**Normal Course**
1.0.0. System prompts user with completion of habit event  
1.0.1. User completes prompt  
(Alternative Course 1.0)  
1.0.2. User proceeds  
1.0.3. Completion is broadcast to database  
**Alternative Course**  
1.1.0. User does not proceed  
1.1.1. User is sent to previous system state    
**Exceptions**  
1.0.E.0. Habit Event does not exist  
- User is sent to previous system state with error message

1.0.E.1. Database fails  
- User is sent to previous system state to retry  

***

### Use Case ID: UC14 | Use Case Name: User Login
**Created By: Justin | Last Updated By: Justin**  
**Date Created: 11/10/2021 | Date Last Updated: 03/11/2021**  

***

**Actors**  
- User
- Firebase Authentication

**Description**  
User is able to login using Firebase Authentication with email and password.  
**Trigger**  
User opens application.  
**Preconditions**  
1. User is not logged in
2. User exists
3. Firebase Services are Available

**Postconditions**  
1. User is logged in

**Normal Course**  
1.0.0. System prompts user for authentication details  
1.0.1. User completes authentication details  
(Alternative Course 1.1)  
1.0.2. User selects to log in  
1.0.3. Authentication is handled with Firebase Authentication  
1.0.4. User is logged in  

**Exceptions**  
1.0.E.0. Invalid Authentication Details
- User is re-prompted for authentication details with error message

1.0.E.1. Firebase Authentication Fails  
- User is sent to previous state with error message 

***

### Use Case ID: UC15 | Use Case Name: User Sign up
**Created By: Justin | Last Updated By: Justin**  
**Date Created: 11/10/2021 | Date Last Updated: 03/11/2021**  

***

**Actors**  
- User
- Firebase Authentication
- Firebase Database

**Description**  
User is able to sign up using Firebase Authentication with email and password.  
**Trigger**  
User decides to sign up instead of login.  
**Preconditions**  
1. User is not logged in
2. User does not exist
3. Firebase Services are Available

**Postconditions**  
1. User is created

**Normal Course**  
1.0.0. System prompts user for authentication details  
1.0.1. User completes authentication details  
1.0.2. User selects to sign up  
1.0.3. Authentication is handled with Firebase Authentication  
1.0.4. New User is added to Firestore
1.0.5. User is logged in  
**Exceptions**  
1.0.E.0. User Already Exists  
- User is sent to previous system state with error message  
1.0.E.1. Firebase Authentication fails  
- User is sent to previous system state with error message to retry  
1.0.E.2. Firebase Firestore fails  
- User in FirebaseAuthentication is destroyed. User is asked to try again later.

***

### Use Case ID: UC16| Use Case Name: User Logout
**Created By: Justin | Last Updated By: Justin**  
**Date Created: 11/10/2021 | Date Last Updated: 14/10/2021**  

***

**Actors**  
- User
- Firebase Authentication

**Description**  
User is able to log out.  
**Trigger**  
User expresses desire to log out.  
**Preconditions**  
1. User is logged in

**Postconditions**  
1. User is logged out

**Normal Course**  
1.0.0. User is prompted to logout  
1.0.1. User proceeds with logout  
(Alternative Course 1.0)  
1.0.2. User is sent to login  
**Alternative Course**  
1.1.0 User does not proceed with login  
1.1.1. User is sent to previous system state  
**Exceptions**  
1.0.E.0. Firebase Authentication Fails  
- User is sent to previous state with error message  

***