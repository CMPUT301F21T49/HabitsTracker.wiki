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
### Use Case ID: UC6 | Use Case Name: Create Habit Event
**Created By: Justin | Last Updated By: Fan**  
**Date Created: 11/10/2021 | Date Last Updated: 13/10/2021**  

***

**Actors**
 - User  

**Description**  
User creates a habit event  
**Trigger**  
**Preconditions**  
1. User is logged in
2. Habit exists

**Postconditions**  
Habit days of week updated/set

**Normal Course**  
1.
**Alternative Course**  
**Exceptions**  

***

### Use Case ID: UC7 | Use Case Name: View Habit Event
**Created By: Justin | Last Updated By: Justin**  
**Date Created: 11/10/2021 | Date Last Updated: 11/10/2021**  

***

**Actors**  
**Description**  
**Trigger**  
**Preconditions**  
**Postconditions**  
**Normal Course**  
**Alternative Course**  
**Exceptions**  

***

### Use Case ID: UC8 | Use Case Name: Edit Habit Event
**Created By: Justin | Last Updated By: Justin**  
**Date Created: 11/10/2021 | Date Last Updated: 11/10/2021**  

***

**Actors**  
**Description**  
**Trigger**  
**Preconditions**  
**Postconditions**  
**Normal Course**  
**Alternative Course**  
**Exceptions**  

***

### Use Case ID: UC9 | Use Case Name: Delete Habit Event
**Created By: Justin | Last Updated By: Justin**  
**Date Created: 11/10/2021 | Date Last Updated: 11/10/2021**  

***

**Actors**  
**Description**  
**Trigger**  
**Preconditions**  
**Postconditions**  
**Normal Course**  
**Alternative Course**  
**Exceptions**  

***

### Use Case ID: UC10 | Use Case Name: Send Follow Request
**Created By: Justin | Last Updated By: Justin**  
**Date Created: 11/10/2021 | Date Last Updated: 11/10/2021**  

***

**Actors**  
**Description**  
**Trigger**  
**Preconditions**  
**Postconditions**  
**Normal Course**  
**Alternative Course**  
**Exceptions**  

***

### Use Case ID: UC11 | Use Case Name: Grant/Deny Follow User
**Created By: Justin | Last Updated By: Justin**  
**Date Created: 11/10/2021 | Date Last Updated: 11/10/2021**  

***

**Actors**  
**Description**  
**Trigger**  
**Preconditions**  
**Postconditions**  
**Normal Course**  
**Alternative Course**  
**Exceptions**  

***

### Use Case ID: UC12 | Use Case Name: View Other Users Habits
**Created By: Justin | Last Updated By: Justin**  
**Date Created: 11/10/2021 | Date Last Updated: 11/10/2021**  

***

**Actors**  
**Description**  
**Trigger**  
**Preconditions**  
**Postconditions**  
**Normal Course**  
**Alternative Course**  
**Exceptions**  

***

### Use Case ID: UC13 | Use Case Name: Search Other Users
**Created By: Justin | Last Updated By: Justin**  
**Date Created: 11/10/2021 | Date Last Updated: 11/10/2021**  

***

**Actors**  
**Description**  
**Trigger**  
**Preconditions**  
**Postconditions**  
**Normal Course**  
**Alternative Course**  
**Exceptions**  

***

### Use Case ID: UC14 | Use Case Name: Complete a Habit Event
**Created By: Justin | Last Updated By: Justin**  
**Date Created: 11/10/2021 | Date Last Updated: 11/10/2021**  

***

**Actors**  
**Description**  
**Trigger**  
**Preconditions**  
**Postconditions**  
**Normal Course**  
**Alternative Course**  
**Exceptions**  

***

### Use Case ID: UC15 | Use Case Name: View Own Profile
**Created By: Justin | Last Updated By: Justin**  
**Date Created: 11/10/2021 | Date Last Updated: 11/10/2021**  

***

**Actors**  
**Description**  
**Trigger**  
**Preconditions**  
**Postconditions**  
**Normal Course**  
**Alternative Course**  
**Exceptions**  

***

### Use Case ID: UC16 | Use Case Name: User Login
**Created By: Justin | Last Updated By: Justin**  
**Date Created: 11/10/2021 | Date Last Updated: 11/10/2021**  

***

**Actors**  
**Description**  
**Trigger**  
**Preconditions**  
**Postconditions**  
**Normal Course**  
**Alternative Course**  
**Exceptions**  

***

### Use Case ID: UC17 | Use Case Name: User Sign up
**Created By: Justin | Last Updated By: Justin**  
**Date Created: 11/10/2021 | Date Last Updated: 11/10/2021**  

***

**Actors**  
**Description**  
**Trigger**  
**Preconditions**  
**Postconditions**  
**Normal Course**  
**Alternative Course**  
**Exceptions**  

***

### Use Case ID: UC18 | Use Case Name: User Logout
**Created By: Justin | Last Updated By: Justin**  
**Date Created: 11/10/2021 | Date Last Updated: 11/10/2021**  

***

**Actors**  
**Description**  
**Trigger**  
**Preconditions**  
**Postconditions**  
**Normal Course**  
**Alternative Course**  
**Exceptions**  

***