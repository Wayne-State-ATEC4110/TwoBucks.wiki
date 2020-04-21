# Sprint #3: Sprint Planning (with Goal)

## **Sprint Goal**
* Fix bugs from Sprint #2
* Ensure Sprint #3 features work smoothly with implemented Sprint #2 & Sprint #1 features
* Commit code more frequently than Sprint #1
* Push to master branch after significant changes (if stable)
* Track time spent diligently
* Conduct peer code reviews on Pull Requests
* Standardize menus across all modules
* Set up continuous integration to verify that unit tests are successful after each build

## **Sprint Backlog**
| User Story | Estimation / Actual | Priority | Developer | Status |
| ---   | ---                 | ---      | ---        | ---    |
|[US4. Create Organized Data Report](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/4) | 3 / 3 | 3 | Frino | Done |
|[US5. Output Report to Text Document](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/5) | 2 / 2 | 4 | Frino | Done|
|[US6. Send Report to Email](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/6) | 4 / 6 | 5 | Alex | Done |
|[US11. Calculate Week vs. Previous Week](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/17) | 2 / 2 | 1 | Sawyer | Done |
|[US12. Calculate Week vs. Initial Week](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/18) | 2 / 2 | 1 | Sawyer | Done |
|[US13. Calculate User Score and Rank](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/7) | 3 / 3 | 5 | Alex | Done|
|[US20. Display Results (Current, Previous, Initial)](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/40) | 2 / 2 | 1 | Mike | Done|
|[US23. Display User Score and Rank](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/43) | 2 / 2 | 3 | Mike | Done|

| Bug | Estimation / Actual | Developer | Status |
| --- |      ----           |     ---   |   ---  |
| [Bug1. Validating Input in DebtCalculator class](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/91) | 1 / 2 | Mike | Done |
| [Bug2. Exception Handling on EnterWeeklyExpense class](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/92) | 1 / 1 | Sawyer | Done |
| [Bug3. Exception Handling on EnterFinancialGoals class](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/93) | 1 / 1 | Frino | Done |
| [Bug4. Exception Handling on EnterWeeklyIncome class](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/94) | 1 / 1 | Frino | Done |
| [Bug5. Exception Handling CreateUser Class](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/95) | 1 / 1 | Alex | Done |
| [Bug6. Exception Handling LoadUser Class](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/96) | 1 / 1 | Alex | Done|
| [Bug7. Save function does not save multiple users](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/97) | 4 / 6 | Alex | Done |
| [Bug8. Problem if multiple users have the same name](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/98) | 1 / 1 | Alex | Done |
| [Bug9. Debt Calculator Outputs Weeks Remaining Too Many Times](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/99) | 1 / 1 | Mike | Done |
| [Bug10. Menu does not account for creating and logging into account](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/107) | 1 / 2 | Sawyer | Done |
| [Bug11. Budget Reminder Functionality ](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/154) | 2 / 2 | Sawyer| Done |
| [Bug12. Login Menu ](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/155) | 1 / 2 | Sawyer| Done |
| [Bug13. Email Validation ](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/156) | 1 / 1 | Alex | Done |
| [Bug14. User Rank displays as Null during first week](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/158) | 1 / 1 | Mike | Done |
| [Bug15. Intro menu does not allow user to make another selection if profile is not found](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/200) | 1 / 1 | Mike | Done |
## **Acceptance Criteria**
**[US4. Create Organized Data Report](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/4)**

* The system shall create and display a report containing the user's personal financial information

**[US5. Output Report to Text Document](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/5)**

* The system shall export the user's data report to a text file
* The system shall write the user's name and current date in the text file name

**[US6. Send Report to Email](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/6)**

* User shall select to send data report to email
* The system shall create a report with their financial information and send it to their email address

**[US11. Calculate Week vs. Previous Week](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/17)**

* The system shall calculate the difference between the user's current week and the previous week

**[US12. Calculate Week vs. Initial Week](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/18)**

* The system shall calculate the difference between the user's current week and the initial week

**[US13. Calculate User Score and Rank](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/7)**

* The user shall enter information to update their financial information
* The system shall calculate the user's score based on their budget entries, income, and goals. 
* The system shall rank the user based on their score using a tiered system. 
  * Novice: 0-500
  * Rookie: 501- 1500
  * Intermediate: 1500-4000
  * Master: 4001-8000
  * Grand Master 8000-16000
  * Financial Guru: 16001+

**[US20. Display Results (Current, Previous, Initial)](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/40)**

* Program shall display the user's budget for the current week, the previous week, and the initial week using the application.

**[US23. Display User Score and Rank](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/43)**

* Program shall display the user's score and rank at the top of the main menu


## **Individual Tasks**
**[US4. Create Organized Data Report](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/4)**

* [Pull data specific to user to display](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/169)
* [Format report in a clear and organized way](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/170)
* [Display report](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/171)

**[US5. Output Report to Text Document](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/5)**

* [Pull report created in CreateReport class](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/172)
* [Convert the report to be written into a text file](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/173)

**[US6. Send Report to Email](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/6)**

* [System connects to smtp server](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/175)
* [Pull report created in CreateReport class](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/172)
* [Write report to email](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/176)
* [Send report to user's specified email](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/177)

**[US11. Calculate Week vs. Previous Week](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/17)**

* [Output the difference between the user's current week and previous week to the console](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/198)

**[US12. Calculate Week vs. Initial Week](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/18)**

* [Output the difference between the user's current week and initial week to the console](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/199) 

**[US13. Calculate User Score and Rank](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/7)**

* [Pull relevant data from user class](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/178)
* [Calculate the difference between savings goal and actual savings](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/179)
* [Calculate the difference between spending goal and actual spending](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/180)
* [Calculate score based on previously calculated differences](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/181)
* [Calculate rank based on score tiers](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/182) 

**[US20. Display Results (Current, Previous, Initial)](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/40)**

* [Output User's current, previous, and initial weeks to the console](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/186)

**[US23. Display User Score and Rank](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/43)**

* [Output User's Score and Rank to the console](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/187)