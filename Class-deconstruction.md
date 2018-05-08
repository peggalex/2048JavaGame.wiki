# Class deconstruction
This page will breakdown the different classes of the project. <Create a UML class diagram>

## Twenty48App.java
This is the executable java file, featuring the only main method of the whole project. 

### public Twenty48App: void
Recall project is MVC (Model View Controller) and Observable/observer. With this in mind, the constructor performs the following:
1. Creates the model.
2. Creates the view (passing in the model).
3. Makes the view observe the model.
4. Creates the controller (also passing in the model).
5. Hooks up the controller to the view with [View.installController(Controller c)](INSTALL_HYPERLINK)

### public static main(String args[]): void
The main method uses invokeLater on the constructor of the class. We weren't given explanation as to why to include this, but online you'll find it makes the program 'thread-safe'. My understanding is that threads are sub-processes run in parallel, and that thread-safety is the prevention of data hazards like a thread working on a variable that might have changed due to another thread. This was analogous to pipeline processor data hazards for me.

## Cell.java
The 2048 game is essentially a 4x4 table with special cells. With this in mind, I decided to make a dedicated cell class that holds specific cell attributes, and respective setter/getter methods.

#work in progress

## Model.java
#work in progress

## View.java
#work in progress

## Controller.java
#work in progress
