# **Sprint #1: Software Design**

## **Design pattern:**
The design pattern used for all features in this project will be the Factory design pattern. Since the user is the key class that will always be unique depending on the variation of its relational classes, we have chosen to use this method. The main class will serve as as interface for creating objects and calling functions defined in relative classes.

Additionally, the DebtCalculator class uses the Private Class Data design pattern so that it's functionality and local variables cannot be called or altered from an outside scope.

## **[US1. Main Menu](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/1)**
### SOLID principles used:
* Single Responsibility Principle (SRP) - only responsibility is to send the user to their intended option
* Interface Segregation Principle (ISP) - one main menu interface leads to smaller specific interfaces.

## **[US2. Create User Profile](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/2)**
### SOLID principles used:
* Single Responsibility Principle (SRP) - only responsibility is to create a user profile
* Open Closed Principle (OCP) - the class is able to be extended, but is closed for modification

## **[US3. Load User Profile](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/3)**
### SOLID principles used:
* Single Responsibility Principle (SRP) - only responsibility is to load the User's profile
* Open Closed Principle (OCP) - the class is able to be extended, but is closed for modification

## **[US7. Enter Financial Goals](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/7)**
### SOLID principles used:
* Single Responsibility Principle (SRP) - only responsibility is to record the user's anticipated saving/spending amount
* Open Closed Principle (OCP) - the class is able to be extended, but is closed for modification

## **[US8. Enter Weekly Income](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/8)**
### SOLID principles used:
* Single Responsibility Principle (SRP) - only responsibility is to record the user's weekly income
* Open Closed Principle (OCP) - the class is able to be extended, but is closed for modification

## **[US9. Enter Weekly Expenses](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/9)**
### SOLID principles used:
* Single Responsibility Principle (SRP) - only responsibility is to record the user's weekly expense
* Open Closed Principle (OCP) - the class is able to be extended, but is closed for modification

## **[US15. Calculate Debt Interest](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/9)**
### SOLID principles used:
* Single Responsibility Principle (SRP) - DebtCalculator class has one main purpose and is either used or not used (not possible to use it for any of it's sub-functions)
* Open Closed Principle (OCP) - the class is able to be extended, but is closed for modification

## **[US16. Calculate Remaining Time Until Debt Free](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/10)**
### SOLID principles used:
* Single Responsibility Principle (SRP) - DebtCalculator class has one main purpose and is either used or not used (not possible to use it for any of it's sub-functions)
* Open Closed Principle (OCP) - the class is able to be extended, but is closed for modification