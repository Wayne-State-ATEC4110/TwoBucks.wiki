# **Sprint #1 - Software Architecture**

## **Section #1 - Software architecture diagram**


## **Section #2 - Components**
* Class DebtCalculator will contain functions to receive user input for debt principal, debt interest rate, and monthly payment amount. It will also calculate the monthly debt interest amount and the weeks until the debt will be paid at the given monthly payment amount. All of it's functions are called from the local public DebtCalulatorMain() function, with all other functions and methods being private to the outside scope.


* Class EnterFinancialGoals will contain a function called enterGoals() which will be called in the main function to allow the user to enter their financial goals. Saving amount will be stored in variable saveAmt and spending amount will be stored in variable spendAmt
* Class EnterWeeklyIncome will contain a function called enterIncome() which will be called in the main function to allow the user to enter their weekly income and store it in variable weeklyIncome


## **Section #3 - Use case diagram**


## **Section #4 - Architecture style**
* Pipe and Filter
  * We have chosen the Pipe and Filter architecture style because this application's structure is organized so that each processing component, or class that is introduced, carries out one type of data transformation or function. Since the features of this applications perform their actions in separate stages to generate relative outputs pertaining to the user's profile, this style of architecture seems to be the most fit. The adding of features also becomes simple with this architecture style.


## **Section #5 - Alternate architecture style**
* Microservices?

* Model-View-Controller?

