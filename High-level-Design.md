# High-level Design

## 1. Diagrams

### UML Class Diagram:
[[/diagrams/ClassDiagram.png]]

***

### UML Activity Diagrams:

**Payment:**

[[/diagrams/newActPlayer.png]]

**Log-in:**

[[/diagrams/Activity Diagram - Log in.png]] 

***

### UML State Diagrams: 

**Play Game:**
[[/diagrams/State Diagram.png]]

[[/diagrams/dummyurl.png]](Eventually Another Diagram)

***

### UML Deployment Diagram

[[/diagrams/deployment.png]]

***

## 2. Architectural Design Explanation

### MVC Overview:

[[/diagrams/MVCOverviewDiagram.png]]

### Architectural Overview

**MVC**
-  Model View Controller 

**Models:** The structure/classes that represent the data that is being accessed

**Views:** The GUI interfaces the user interacts with in the application. Do not contain any information, only functions that indicate how to respond to user interaction

**Controllers:** The bridges between the views and the models. Retrieves data from respective model class, modifies it as necessary, and then returns it to the view component to display.

