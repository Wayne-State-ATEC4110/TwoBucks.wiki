# **Sprint #1 - Software Architecture**

## **Section #1 - Software architecture diagram**

**Class Diagram**
![](https://github.com/Wayne-State-ATEC4110/TwoBucks/blob/mike/TwoBucks/classDiagramImage.PNG)

**Sequence Diagram**
![](https://github.com/Wayne-State-ATEC4110/TwoBucks/blob/mike2/sequenceDiagramSprint1.png)

## **Section #2 - Components**
* Class Main will handle taking the user to their designated interfaces from the beginning to the end of the application. Using the createUser and loadUser functions from the CreateUserProfile and LoadUserProfile classes for handling the profile and then prompting the user with showOption, selectOption and getOption functions from the menu class for guiding the user to their respective interface. 
* Class Menu will contain an arraylist to create a list of options along with a function called showOptions to show the user this list of options and then another function called selectOption that uses the variable choice for the user input. Along with this includes a variable called option for sending the user into whatever interface they selected.
* Class User will contain the main class that will be utilized with other classes and functions in the application. It contains several variables such as first name, last name, email, expenses, income, and goals. Each variable will have getter and setter methods. For the convenience of saving, the toString method is overridden to accommodate a save function in the createUserProfileClass.

* Class FileManagement will handle all loading and saving operations in the application. It will contain a function saveFile to save user information to a txt file and loadFile which will load user information from a txt file. 

* Class LoadUserProfile will contain a function to receive user input for a first and last name to load profile information. It call the loadFile function from the FileManagement class and load the user information if the profile is found. Otherwise the user will receive a message that the profile does not exist. 

* Class CreateUserProfile will contain a function to receive user input for a first name, last name, and email address to create a new profile. Information is stored in a list array which is saved in a text file using the saveFile function from the FilManagement class. 

* Class DebtCalculator will contain functions to receive user input for debt principal, debt interest rate, and monthly payment amount. It will also calculate the monthly debt interest amount and the weeks until the debt will be paid at the given monthly payment amount. All of it's functions are called from the local public DebtCalulatorMain() function, with all other functions and methods being private to the outside scope.


* Class EnterFinancialGoals will contain a function called enterGoals() which will be called in the main function to allow the user to enter their financial goals. Saving amount will be stored in variable saveAmt and spending amount will be stored in variable spendAmt
* Class EnterWeeklyIncome will contain a function called enterIncome() which will be called in the main function to allow the user to enter their weekly income and store it in variable weeklyIncome
* Class EnterWeeklyExpense will contain a function called setUserExpenses() which will be called in the main function to allow the user to enter their weekly expenses and store it in variable userExpenses

## **Section #3 - Use case diagram**
![](https://github.com/Wayne-State-ATEC4110/TwoBucks/blob/mike2/useCaseMainImage.PNG)

## **Section #4 - Architecture style**
* Pipe and Filter
  * We have chosen the Pipe and Filter architecture style because this application's structure is organized so that each processing component, or class that is introduced, carries out one type of data transformation or function. Since the features of this applications perform their actions in separate stages to generate relative outputs pertaining to the user's profile, this style of architecture seems to be the most fit. The adding of features also becomes simple with this architecture style.


## **Section #5 - Alternate architecture style**
* Microservices
   * As our system is highly modular, it would have been possible to create each sub-system as it's own complete stand-alone service. An advantage to this style would have been that individual systems could function even if the system as a whole was not operational. A disadvantage would be that it would be more difficult to program and would have required more maintenance in future sprints.

* Model-View-Controller
   * As our system allows the user to change many of their inputs after the initial selection, a MVC style would have been beneficial for allowing multiple interpretations of the data at once. However, it would have also made the code base more complex.

