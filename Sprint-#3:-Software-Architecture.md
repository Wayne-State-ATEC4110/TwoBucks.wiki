# Sprint #3: Software Architecture #

## Section 1 - Software Architecture Diagram ##

### Software Architecture Diagram

![](https://i.imgur.com/XXCIhcS.png)

### Activity Diagram (Right Click -> Open image in new tab to view) ###

![](https://i.imgur.com/f8JBcRJ.png)

## Section 2 - Components ##

### Presentation Layer

* The **Menu** class serves as the presentation layer as it handles all the user interface and feature communication logic. It is the first thing that the user will see upon starting the application and how the user will navigates through the application's various capabilities. 


### Business Layer

* The **Main** class serves as the business layer as it is responsible for executing the rules for prompting the requested features by the user from the presentation layer. 


### Persistence Layer

* The persistence layer contains all the features/classes that make up the infrastructure of the application. This layer is responsible for the technical work and transformations of the data that is entered in by the user. 

Features/Classes include:
* **Budget class**
* **Budget Reminder**
* **Calculate Current Week Vs Initial Week**
* **Calculate Current Week Vs Previous Week**
* **Calculate Goals Vs Performance**
* **Create Report**
* **Create User Profile**
* **Debt Calculator**
* **Display Goals**
* **Display Results**
* **Display Score and Rank**
* **Enter Financial Goals**
* **Enter Weekly Expense**
* **Enter Weekly Income**
* **File Management**
* **Load User Profile**
* **Report to Text File**
* **Send Email of Report**
* **Update Profile**
* **User class**
* **Week class**


### Database Layer

* The acting database layer component will be the **Users.txt** file where the user specific information is stored and retrieved by the persistence layer.

## Section 3 - Use Case Diagram ##
![](https://i.imgur.com/2LJjZlr.png)

## Section 4 - Architecture Style ##
The Software Architecture that our team has decided to implement is the **Layered Architecture**.

We have chosen to implement this software architecture style because the TwoBucks application works in a way where its components are organized in layers. The user is able to access each feature of the application, but only one feature at any given time. All the components are connected to one another, but when one layer opens the others are closed by the user's request. The implementation of this architecture style also provides a clear structure of how the features are organized and proves functionality for the separated features.

## Section 5 - Alternate Architecture Styles ## 
* Master Slave Architecture
  * In this alternate architecture, the main menu would function as the master component where tasks would be delegated to class methods, or slaves, designated by the user's input.
  * These methods would compute and deliver a final result to the user or the user's profile.
  * There are not shared stated between the slaves as the classes are able to function independently of each other. 

* Event-Driven Architecture
  * In this alternate architecture, the Main class would function as the event bus, the class object as the event source, the class methods as the channels, and the Scanner class as the event listener. 
  * The class objects would instantiate methods by performing function calls as needed. 
  * The Scanner would be ready to read any input given by the user to properly execute the necessary commands. 
