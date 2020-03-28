# Sprint #2: Software Architecture

The Software Architecture that our team has decided to implement is the **Event-Driven Architecture**.

We have decided on this architecture style because the program will be interacting with primarily human users who will enter in data specific to their needs. The program will wait for this inputted data through its classes, and perform processes and calculations if necessary. These actions are managed by the Main class, which will delegate tasks to their separate modules, or classes, with respect to the user's input. In this case, we can consider the Main class as the central unit or event source which generate events requested by the user through channels by instantiating classes.

