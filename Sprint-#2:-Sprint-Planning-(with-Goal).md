# Sprint #2: Sprint Planning (with Goal)

## **Sprint Goal**
* Maintain SOLID design principles
* Implement the individual tasks listed below effectively with synchronization to deliver a working demo application
* Clear naming of functions and variables so that peer reviewers can understand code
* Error handling must be taken into consideration

## **Sprint Backlog**
| User Story | Estimation / Actual | Priority | Developer | Status |
| ---   | ---                 | ---      | ---        | ---    |
|[US10. Calculate Goals vs Actual Performance](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/16) | TBA| 1 | 2 | Frino | Development |
|[US14. Progress to Next Week](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/8) | TBA| 1 | 2 | Alex | Development|
|[US17. Add Purchases to Running Budget](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/11) | TBA | 1 | 2 | Sawyer | Development|
|[US18. Remaining Target Budget Reminder](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/12) | TBA | 1 | 2 | Sawyer | Development|
|[US19. Display Goals](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/39) | TBA | 1 | 2 | Alex | Development|
|[US21. Remove from the Budget](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/41) | TBA | 1 | 2 | Mike | Development|
|[US22. Create Budget](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/42) | TBA | 1 | 2 | Mike | Development|
|[US24. Update Profile](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/44) | TBA | 1 | 2 | Frino | Development|

## **Acceptance Criteria**
**[US.1 Main Menu](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/1)**
* User enters a non-negative numerical value
* User is prompted for reentry when an incorrect value is entered

**[US2. Create User Profile](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/2)**
* User is prompted to enter string value for fist name
* User enters a string value
* User is prompted for reentry when an incorrect value is entered
* User is prompted to enter string value for last name
* User enters a string value
* User is prompted for reentry when an incorrect value is entered
* User is prompted to enter string value for email
* User enters a string value
* User is prompted for reentry when an incorrect value is entered
* User receives a message greeting them by name and stating that their entry has been saved 

**[US3. Load User Profile](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/3)**
* User is prompted to enter string value for fist name
* User enters a string value
* User is prompted for reentry when an incorrect value is entered
* User is prompted to enter string value for last name
* User enters a string value
* User is prompted for reentry when an incorrect value is entered
* If the user profile exists, user receives a message confirming their profile has been loaded.

**[US7. Enter Financial Goals](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/7)**
* User enters a non-negative numerical value
* User receives a message stating that their entry has been saved 
* User is prompted for reentry when an incorrect value is entered

**[US8. Enter Weekly Income](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/8)**
* User enters a non-negative numerical value
* User receives a message stating that their entry has been saved 
* User is prompted for reentry when an incorrect value is entered

**[US9. Enter Weekly Expenses](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/15)**
* User enters a non-negative numerical value
* User receives a message stating that their entry has been saved 
* User is prompted for reentry when an incorrect value is entered

**[US15. Calculate Debt Interest](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/9)**
* A user cannot view their debt information without first entering valid data for all fields (debt principal, debt interest rate)

**[US16. Calculate Remaining Time Until Debt Free](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/10)**
* A user cannot view the time in weeks, the amount paid in interest, or the amount paid in total without first entering valid data for all fields (debt principal, debt interest rate, monthly payment amount)



## **Individual Tasks**
**[US.1 Main Menu](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/1)**
* User enters their option
* Brings user to whichever interface they've selected
* Confirmation when an option is successfully selected
* Error message when user enters an invalid entry
* Prompt for reentry when entry is invalid

**[US2. Create User Profile](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/2)**
* User enters their first name
* User enters their last name
* User enters their email
* Confirmation that their profile was successfully created
* Error message when a user enters an invalid entry
* Prompt user for reentry when entry is invalid

**[US3. Load User Profile](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/3)**
* User enters their first and last name
* Confirmation that profile has been successfully loaded
* Error message for improper input or profile not found
* Prompt user for reentry or to create a new profile

**[US7. Enter Financial Goals](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/7)**
* User enters their weekly income
* Confirmation that entry for weekly income has been saved
* Error message when user enters an invalid entry
* Prompt for reentry when entry is invalid

**[US8. Enter Weekly Income](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/8)**
* User enters the amount they would like to save
* Confirmation that entry for save amount has been saved
* User enter the amount they would like to spend
* Confirmation that entry for spend amount has been saved
* Error message when user enters an invalid entry
* Prompt for reentry when entry is invalid

**[US9. Enter Weekly Expenses](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/15)**
* User enters the amount they would like to save
* Confirmation that entry for save amount has been saved
* User enter the amount they would like to spend
* Confirmation that entry for spend amount has been saved
* Error message when user enters an invalid entry
* Prompt for reentry when entry is invalid

**[US15. Calculate Debt Interest](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/9)**
* User enters debt principal amount.
* User enters debt interest rate.
* Application calculates monthly amount paid in interest.
* Application displays debt information. 

**[US16. Calculate Remaining Time Until Debt Free](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/10)**
* The user enters a monthly payment amount.
* Application calculates weeks until debt will be paid down.
* Application calculates and total amount paid in interest.
* Application calculates total of principal and interest paid.
* Application displays debt information.