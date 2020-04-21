# **Sprint #3: Software Design**

## **[US4. Create Organized Data Report](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/4)**
### Design Pattern:
* Iterator - The feature is implemented by producing a collection of data obtained from the creation of numerous object instances where an iterator is provided to iterate through each piece of data, printing the expected result.
### SOLID principles used:
* Single Responsibility Principle (SRP) - The only responsibility is to create and display a data report for the user. 
* Open Closed Principle (OCP) - The class is able to be extended, but is closed for modification.

## **[US5. Output Report to Text Document](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/5)**
### Design Pattern:
* Iterator - The feature is implemented by retrieving the collection of data from the Create Organized Data Report feature and provides an iterator that iterates though each piece of data, printing the expected result to a text file.
### SOLID principles used:
* Single Responsibility Principle (SRP) - The only responsibility is to create the report in a text file. 
* Open Closed Principle (OCP) - The class is able to be extended, but is closed for modification.

## **[US6. Send Report to Email](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/6)**
### Design Pattern:
* Singleton - Only one instance of the SendEmail class can exist, which is defined in a private constructor and accessed via a method that returns the instance of the class.
### SOLID principles used:
* Single Responsibility Principle - The SendEmail class has one responsibility - to send the user's financial reports to their specified email address.
* Open/Closed Principle - The SendEmail class is open for extension but closed for modification.

## **[US11. Calculate Week vs. Previous Week](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/17)**
### Design Pattern:
* Builder- CurrentvsPrevious pulls information from the User class and Budget class. That information is used to establish the difference between the current versus the previous week.
### SOLID principles used:
* Single Responsibility Principle (SRP) - The only responsibility is to calculate the difference between the current and previous weeks.
* Open-Closed Principle (OCP) - The class is able to be extended, but is closed for modification.

## **[US12. Calculate Week vs. Initial Week](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/18)**
### Design Pattern:
* Builder- CurrentvsInitial pulls information from the User class and Budget class. That information is used to establish the difference between the current versus the initial week.
### SOLID principles used:
* Single Responsibility Principle (SRP) - The only responsibility is to calculate the difference between the current and initial weeks.
* Open-Closed Principle (OCP) - The class is able to be extended, but is closed for modification.

## **[US13. Calculate User Score and Rank](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/7)**
### Design Pattern:
* Builder- CalculateScore and CalculateRank both pull information from the User class and Budget class. That information is used to establish the user's score and rank. 
### SOLID principles used:
* Single Responsibility Principle - CalculateScore and CalculateRank each have one responsibility - to calculate the user's score and the rank that goes with their score.
* Open/Closed Principle - CalculateScore and CalculateRank are open for extension but closed for modification.

## **[US20. Display Results (Current, Previous, Initial)](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/40)**
### Design Pattern:
* Singleton - Only one instance of the DisplayResults class can exist, which is defined in a private constructor and accessed via a method that returns the instance of the class.
### SOLID principles used:
* Single Responsibility Principle - The DisplayResults class has one responsibility - to output and compare the user's weekly budgets.
* Open/Closed Principle - The DisplayResults class is open for extension but closed for modification.

## **[US23. Display User Score and Rank](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/43)**
### Design Pattern:
* Singleton - Only one instance of the DisplayScoreAndRank class can exist, which is defined in a private constructor and accessed via a method that returns the instance of the class.
### SOLID principles used:
* Single Responsibility Principle - The DisplayScoreAndRank class has one responsibility - to output the user's score and rank.
* Open/Closed Principle - The DisplayScoreAndRank class is open for extension but closed for modification.
