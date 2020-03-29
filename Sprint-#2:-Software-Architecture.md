# Sprint #2: Software Architecture #

## Section 1 - Software Architecture Diagram ##

### Software Architecture Diagram
![](https://i.imgur.com/VKNfk0X.png)

### Activity Diagram (Right Click -> Open image in new tab to view) ###
![](https://i.imgur.com/QMV42cs.jpg)

## Section 2 - Components ##

### User Interface ###
The User Interface component will be the menu object that is created in the main class. This will give the user the chance to interact with the application and view/request services that it provides.

### Database ###
The acting database component will be the Users.txt file where the User specific information is stored and retrieved by methods throughout the application.

### Data Interfaces ###
The data interface components will be the features that the application consists of where the user is able to interact and build upon their profile or the User object. 

These components include:
* [Enter Weekly Income](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/14)
* [Enter Weekly Expenses](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/15)
* [Enter Financial Goals](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/13)
* [Debt Calculator (1/2)](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/9) 
* [Debt Calculator (2/2)](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/10)
* [Display Goals](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/39)
* [Budget (1/2)](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/41)
* [Budget (2/2)](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/42)
* [Update Profile](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/44)
* [Calculate Goals vs Actual Performance](https://github.com/Wayne-State-ATEC4110/TwoBucks/issues/16)

### Business Logic ###
The component of business logic will be taken care of through the communication between the data interface components and the User class which works closely with the CreateUserProfile, LoadUserProfile, and FileManager classes. The goal of this component is to ensure that the program flow works effectively. 

## Section 3 - Use Case Diagram ##

![](https://i.imgur.com/jiKB1Jq.png)

## Section 4 - Architecture Style ##
The Software Architecture that our team has decided to implement is the **Monolithic Architecture**.

We have decided on this architecture style because the program will be interacting with primarily human users who will enter in data specific to their needs. The program will wait for this inputted data through its classes, and perform processes and calculations if necessary. These actions are managed by the Main class, which will delegate tasks to their separate modules, or classes, with respect to the user's input. 

In this case, we can consider the Main class as the central unit or event bus which generate events requested by the user by instantiating classes. 

## Section 5 - Alternate Architecture Styles ## 
* Master Slave Architecture
  * In this alternate architecture, the main menu would function as the master component where tasks would be delegated to class methods, or slaves, designated by the user's input.
  * These methods would compute and deliver a final result to the user or the user's profile.
  * There are not shared stated between the slaves as the classes are able to function independently of each other. 

* Event-Driven Architecture
  * In this alternate architecture, the Main class would function as the event bus, the class object as the event source, the class methods as the channels, and the Scanner class as the event listener. 
  * The class objects would instantiate methods by performing function calls as needed. 
  * The Scanner would be ready to read any input given by the user to properly execute the necessary commands. 
