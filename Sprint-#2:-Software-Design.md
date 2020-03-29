# **Sprint #2: Software Design**

## **[US10. Calculate Goals vs. Actual Performance](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/16)**
### Design Pattern:
* Builder - The report given to the user is created step by step by pulling the information stored in the built User object.
### SOLID principles used:
* Single Responsibility Principle (SRP) - The only responsibility is to calculate a report of the user's spending/saving.
* Open Closed Principle (OCP) - The class is able to be extended, but is closed for modification.

## **[US14. Progress to Next Week](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/8)**
### Design Pattern:
* Builder - The Week Class is a member of the User Class. It serves to save User variables to a previous week object for comparison purposes. 

### SOLID principles used:
* Single Responsibility Principle (SRP) - The only responsibility is to handle the Week user object
* Open Closed Principle (OCP) - The class is able to be extended, but is closed for modification.

## **[US17. Add Purchases to Running Budget](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/11)**
### Design Pattern:
* Builder pattern - The Budget class, as a member of the User class, serves to separate the construction of a User class object from its representation.
### SOLID principles used:
* Single Responsibility Principle - The Budget class handles all categorized budgeting.
* Open/Closed Principle - The Budget class is open for extension but closed for modification.

## **[US18. Remaining Target Budget Reminder](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/12)**
### Design Pattern:
* Builder - The report given to the user is created step by step by pulling the information stored in the built User object.
### SOLID principles used:
* Single Responsibility Principle (SRP) - The only responsibility is to calculate a report of the user's spendings until their goal is reached.
* Open Closed Principle (OCP) - The class is able to be extended, but is closed for modification.

## **[US19. Display Goals](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/39)**
### Design Pattern:
* Builder - When the class displays the user's goals it calls from a user object and budget object within the user object. 
### SOLID principles used:
* Single Responsibility Principle - The DisplayGoals class handles displaying User goals and their progress to those goals. 
* Open/Closed Principle - The DisplayGoals class is open for extension but closed for modification.

## **[US21. Remove from the Budget](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/41)**
### Design Pattern:
* Builder pattern - The Budget class, as a member of the User class, serves to separate the construction of a User class object from its representation.
### SOLID principles used:
* Single Responsibility Principle - The Budget class handles all categorized budgeting.
* Open/Closed Principle - The Budget class is open for extension but closed for modification.

## **[US22. Create Budget](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/42)**
### Design Pattern:
* Builder pattern - The Budget class, as a member of the User class, serves to separate the construction of a User class object from it's representation.

### SOLID principles used:
* Single Responsibility Principle - The Budget class handles all categorized budgeting.
* Open/Closed Principle - The Budget class is open for extension but closed for modification.

## **[US24. Update Profile](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/44)**
### Design Pattern:
* Builder - The variables that are updated through this feature build upon the User object adding to its characteristics. 
### SOLID principles used:
* Single Responsibility Principle (SRP) - The only responsibility is to update basic user information (first name, last name, email).
* Open Closed Principle (OCP) - The class is able to be extended, but is closed for modification.