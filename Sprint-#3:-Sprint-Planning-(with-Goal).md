# Sprint #3: Sprint Planning (with Goal)

## **Sprint Goal**
* Fix bugs from Sprint #2
* Ensure Sprint #3 features work smoothly with implemented Sprint #2 & Sprint #1 features
* Commit code more frequently than Sprint #1
* Push to master branch after significant changes (if stable)
* Track time spent diligently
* Conduct peer code reviews on Pull Requests

## **Sprint Backlog**
| User Story | Estimation / Actual | Priority | Developer | Status |
| ---   | ---                 | ---      | ---        | ---    |
|[US4. Create Organized Data Report](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/4) | 2 /2 | 1 | Frino | Done |
|[US5. Output Report to Text Document](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/5) | 4/8 | 1 | Frino | Development|
|[US6. Send Report to Email](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/6) | 2 / 2 | 1 | Alex | Done |
|[US11. Calculate Week vs. Previous Week](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/17) | 2 / 3 | 1 | Sawyer | Done |
|[US12. Calculate Week vs. Initial Week](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/18) | 4/4 | 1 | Alex | Done |
|[US13. Calculate User Score and Rank](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/7) | 1 / 2 | 1 | Mike | Done|
|[US20. Display Results (Current, Previous, Initial)](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/40) | 2 / 6 | 1 | Mike | Done|
|[US23. Display User Score and Rank](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/43) | 3 / 5 | 1 | Frino | Done|

| Bug | Estimation / Actual | Developer | Status |
| --- |      ----           |     ---   |   ---  |
| [Bug1. Validating Input in DebtCalculator class](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/91)] | 1 / 2 | Mike | Done |
| [Bug2. Exception Handling on EnterWeeklyExpense class](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/92) | 1 / 1 | Sawyer | Done |
| [Bug3. Exception Handling on EnterFinancialGoals class](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/93) | 1 / 1 | Frino | Done |
| [Bug4. Exception Handling on EnterWeeklyIncome class](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/94) | 1 / 1 | Frino | Done |
| [Bug5. Exception Handling CreateUser Class](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/95) | 1/1 | Alex | Done |
| [Bug6. Exception Handling LoadUser Class](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/96) | 1/1 | Alex | Done|
| [Bug7. Save function does not save multiple users](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/97) | 4/6 | Alex | Done |
| [Bug8. Problem if multiple users have the same name](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/98) | 1/1 | Alex | Done |
| [Bug9. Debt Calculator Outputs Weeks Remaining Too Many Times](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/99) | 1 / 1 | Mike | Done |
| [Bug10. Menu does not account for creating and logging into account](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/107) | 1 / 2 | Sawyer | Done |

## **Acceptance Criteria**
**[US10. Calculate Goals vs. Actual Performance](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/16)**

* The application shall display the user's spending goal.
* The application shall display how much the user spent.
* The application shall calculate and determine whether the user exceeded, matched, or spent less than their spending goal and display a message reflecting this.
* The application shall display the user's saving goal.
* The application shall display how much the user saved.
* The application shall calculate and determine whether the user saved more, exactly, or less than their goal and display a message reflecting this.

**[US14. Progress to Next Week](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/8)**

* User shall select that they want to progress to next week.
* The system will display a message informing the user if they proceed, they cannot update their week further
* The system will prompt the user to select "1. Confirm" or "2. Exit"
* If the user selects 1, the system shall copy their previous week
* If the user selects 2, the system shall send the user back to the main menu

**[US17. Add Purchases to Running Budget](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/11)**

* The user shall select a category from their budget.
* The user shall enter a value to add to the category.
* The application shall update the budget with the new amount.

**[US18. Remaining Target Budget Reminder](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/12)**

* The user shall add or remove from their budget.
* The application shall inform the user of their amount of spending money left according to the user's financial goal.
* The application shall inform the user of their current financial goal.
* If the user has yet to create a financial goal the application will inform the user to make one.

**[US19. Display Goals](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/39)**

* The user shall select user goals.
* The application shall display the user's current savings and spending goals.
* The application shall display how much the user has spent and current progress to their spend goal.
* The application shall display how much the user has saved and current progress to their savings goal.  

**[US21. Remove from the Budget](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/41)**

* The user shall select a category from their budget.
* The user shall enter a value to remove from the category.
* The application shall update the budget with the new amount.
* If the user's amount to remove equals or exceeds the existing budget amount for that category, that category for the budget should become zero.

**[US22. Create Budget](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/42)**

* The user shall enter their total income as one amount.
* The application shall prompt the user to enter their expenses one at a time in the following categories:
  * Rent
  * Utilities
  * Food
  * Travel
  * Healthcare
  * Entertainment
* The application shall calculate the net change for the month.
* The application shall display the budget and net change for the month.

**[US24. Update Profile](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/44)**

* The application shall display a menu for the user to make a selection of updating their first name, last name, or email
* The user shall be prompted for entry
* An incorrect entry shall result in a message that the entry was invalid, giving the user the chance for reentry
* An entry of '1' shall allow the user to enter their existing first name 
* If the user's entry of their existing first name does not match the first name that is currently saved, user will be prompted for entry with a message stating that the name does not exist
* A valid entry of the user's existing first name will result in a prompt for the user to enter in their new first name
* The new first name will be saved to the user's profile
* An entry of '2' shall allow the user to enter their existing last name 
* If the user's entry of their existing last name does not match the last name that is currently saved, user will be prompted for entry with a message stating that the name does not exist
* A valid entry of the user's existing last name will result in a prompt for the user to enter in their new last name
* The new last name will be saved to the user's profile
* An entry of '3' shall allow the user to enter their existing email 
* If the user's entry of their existing email does not match the email that is currently saved, user will be prompted for entry with a message stating that the email does not exist
* A valid entry of the user's existing email will result in a prompt for the user to enter in their new email
* The new email will be saved to the user's profile


## **Individual Tasks**
**[US10. Calculate Goals vs. Actual Performance](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/16)**

* [Spending Analysis.](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/130)
* [Saving Analysis.](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/131)

**[US14. Progress to Next Week](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/8)**

* [User chooses to progress to next week](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/56)
* [User cannot edit previous weeks](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/73)

**[US17. Add Purchases to Running Budget](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/11)**

* [User selects a category to add an amount to](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/139)
* [User enters an amount to add](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/140)
* [Application updates the user's budget](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/141)
* [Application displays the user's budget](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/142)

**[US18. Remaining Target Budget Reminder](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/12)**

* [Application calculates the user's spendings left to meet their set goal](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/143)
* [Application displays the user's spendings left to meet their set goal](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/144)
 
**[US19. Display Goals](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/39)**

* [Application Displays User Goals](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/78)
* [Application Displays User Goals Accurately](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/65)

**[US21. Remove from the Budget](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/41)**

* [User selects a category to remove an amount from.](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/122)
* [User enters an amount to remove.](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/123)
* [Application updates the user's budget.](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/124)
* [Application displays the user's budget.](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/125)

**[US22. Create Budget](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/42)**

* [User enters their total income.](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/118)
* [User enters their expenses by category.](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/119)
* [Application calculates the net income.](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/120)
* [Application displays the user's budget.](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/121)

**[US24. Update Profile](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/44)**

* [Create Menu.](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/126)
* [Update First Name.](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/127)
* [Update Last Name.](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/128)
* [Update Email.](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/129)