# Use Cases


### Use Case ID: UC1 | Use Case Name: Add a Habit  
**Created By: Justin | Last Updated By: Justin**  
**Date Created: 11/10/2021 | Date Last Updated: 11/10/2021**  

***

**Actors**  
- User  

**Description**  
The customer creates a new habit. The user is required to enter valid input for a title, reason, and a date start. Once this is done, the new habit is added to a list.  
**Trigger**  
**Preconditions**  
1. User is logged in  

**Postconditions**  
1. New Habit Added to Habit List  

**Normal Course**  
1.0.0. Customer request to add a Habit from MainActivity  
1.0.1. Add Habit Fragment opens  
1.0.2. Customer completes prompted Fragment  
(Alternative Course 1.1)  
1.0.3 Customer selects to add new Habit  
**Alternative Course**  
1.1.0 Customer returns to MainActivity  
**Exceptions**  
1.0.E.1 Invalid User Input (at step 1.0.2)  
- Invalid input is marked as incorrect
***

### Use Case ID: UC2 | Use Case Name: Plan Habit  
**Created By: Justin | Last Updated By: Justin**  
**Date Created: 11/10/2021 | Date Last Updated: 11/10/2021**  

***

**Actors**  
- User  

**Description**  
User selects days of the week a habit will occur.  
**Trigger**  
**Preconditions**  
1. User is logged in  
2. Habit exists

**Postconditions**  
1. Habit days of the week updated/set

**Normal Course**  
1.0.0. User selects a habit  
1.0.1. User selects to set/update plan  
1.0.2. Plan selector fragment opens
1.0.3. User selects days  
(Alternative Course 1.1)
1.0.4. User confirms changes  
**Alternative Course**  
1.1.0 User returns to MainActivity  
**Exceptions**  

***

### Use Case ID: UC3 | Use Case Name: View Habit  
**Created By: Justin | Last Updated By: Justin**  
**Date Created: 11/10/2021 | Date Last Updated: 11/10/2021**  

***

**Actors**  
- User

**Description**  
User selects a Habit to view its details.  
**Trigger**  
**Preconditions**  
1. User is logged in
2. Habit exists

**Postconditions**  
1. Habit remains the same

**Normal Course**  
1.0.0 User selects a habit
1.0.1 Habit details are displayed
**Alternative Course**  
**Exceptions**  

***
### Use Case ID: UC4 | Use Case Name: Edit Habit  
**Created By: Justin | Last Updated By: Justin**  
**Date Created: 11/10/2021 | Date Last Updated: 11/10/2021**  

***

**Actors**  
- User  

**Description**  
User edits selected habit.  
**Trigger**  
**Preconditions**  
1. User is logged in  
2. Habit exists  

**Postconditions**  
1. Edited Details are persistent  

**Normal Course**  
1.0.0 User selects a habit  
1.0.1 User selects to edit habit  
1.0.2 Edit Habit Fragment is displayed  
1.0.3 User inputs data  
(Alternative Course 1.1)  
1.0.4 User confirms changes  
**Alternative Course**  
1.1.0 User declines changes  
1.1.1 User is returned to Habit View  
**Exceptions**  
1.0.E.1 Users input is invalid  
- Invalid input is marked as invalid  
- User must re-do invalid input  

***
### Use Case ID: UC5 | Use Case Name: Delete a Habit  
**Created By: Justin | Last Updated By: Justin**  
**Date Created: 11/10/2021 | Date Last Updated: 11/10/2021**  

***

**Actors**  
- User

**Description**  
User selects to delete a habit.  
**Trigger**  
**Preconditions**  
1. User is logged in
2. Habit exists

**Postconditions** 
1. Habit is removed from habit list

**Normal Course**  
1.0.0. User selects a habit  
1.0.1. User selects to delete habit  
1.0.2. User is prompted to proceed  
(Alternative Course 1.1)  
1.0.3. User proceeds  
1.0.4. Habit is removed from Habit List  
1.0.5. All events associated to habit are deleted
1.0.6. User is returned to MainActivity  

**Alternative Course**  
1.1.0 User does not proceed  
1.0.1 User is returned to Habit View  
**Exceptions**  

***
### Use Case ID: UC1 | Use Case Name: Create Habit Event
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

### Use Case ID: UC1 | Use Case Name: View Habit Event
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

### Use Case ID: UC1 | Use Case Name: Edit Habit Event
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

### Use Case ID: UC1 | Use Case Name: Delete Habit Event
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

### Use Case ID: UC1 | Use Case Name: Send Follow Request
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

### Use Case ID: UC1 | Use Case Name: Grant/Deny Follow User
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

### Use Case ID: UC1 | Use Case Name: View Other Users Habits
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

### Use Case ID: UC1 | Use Case Name: Search Other Users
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

### Use Case ID: UC1 | Use Case Name: Complete a Habit Event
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

### Use Case ID: UC1 | Use Case Name: View Own Profile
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

### Use Case ID: UC1 | Use Case Name: User Login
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

### Use Case ID: UC1 | Use Case Name: User Sign up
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

### Use Case ID: UC1 | Use Case Name: User Logout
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