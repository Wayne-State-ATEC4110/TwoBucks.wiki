# Sprint #2: Software Architecture #

## Section 1 - Software Architecture Diagram ##



## Section 2 - Components ##

### User Interface ###
The User Interface component will be the menu object that is created in the main class. This will give the user the chance to interact with the application and view/request services that it provides.

### Database ###
The acting database component will be the Users.txt file where the User specific information is stored and retrieved by methods throughout the application.



## Section 3 - Use Case Diagram ##



## Section 4 - Architecture Style ##
The Software Architecture that our team has decided to implement is the **Event-Driven Architecture**.

We have decided on this architecture style because the program will be interacting with primarily human users who will enter in data specific to their needs. The program will wait for this inputted data through its classes, and perform processes and calculations if necessary. These actions are managed by the Main class, which will delegate tasks to their separate modules, or classes, with respect to the user's input. 

In this case, we can consider the Main class as the central unit or event bus which generate events requested by the user by instantiating classes. 

## Section 5 - Alternate Architecture Styles ## 