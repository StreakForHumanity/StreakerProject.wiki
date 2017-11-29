# High-level Design

***
[Home](https://github.com/StreakForHumanity/StreakerProject/wiki) | [Top of Page](https://github.com/StreakForHumanity/StreakerProject/wiki/High-level-Design) | [1. Diagrams](https://github.com/StreakForHumanity/StreakerProject/wiki/High-level-Design) | [2. Architectural Explanation](https://github.com/StreakForHumanity/StreakerProject/wiki/High-level-Design#2-architectural-design-explanation)
***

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
[Home](https://github.com/StreakForHumanity/StreakerProject/wiki) | [Top of Page](https://github.com/StreakForHumanity/StreakerProject/wiki/High-level-Design) | [1. Diagrams](https://github.com/StreakForHumanity/StreakerProject/wiki/High-level-Design) | [2. Architectural Explanation](https://github.com/StreakForHumanity/StreakerProject/wiki/High-level-Design#2-architectural-design-explanation)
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

### Relevant Non-functional Requirements

**1. The game should take less than 1 second to login and validate a player.**

The MVC Architecture is excellent for efficiency in speed, as it shares only the data that is needed between different controllers, views, and models within the system. MVC makes it relatively easy to separate operations across threads, making most operations more efficient, including the login process.

**2. The game should be playable without a permanent internet connection.**

The MVC Architecture in this case can be designed not to rely on the use of external servers for its core functionality. As it stands, updated leaderboard scores and social media functionality would be the only features affected by a loss of internet connection.

**3. The player's account data should not be corrupted in any instance of application failure.**

In this case, the MVC accounts for any such possible failures by ensuring that data being accessed by a view or controller still exists in the model, and more directly in the application's local cache. The local cache data is only overwritten at select times during which an application failure would not occur, thus ensuring the safety of the player's account data.

**4. The game should be playable on the iOS, android, Windows, and Mac OS X operating systems.**

The MVC architecture is extremely common and there are several frameworks supporting it accross multiple platforms, which makes deployment across a spectrum of devices and operating systems significantly less complicated. The MVC Overview, as above, would be retained across all versions of the application, with only slight variations across different languages or environments.


***
[Home](https://github.com/StreakForHumanity/StreakerProject/wiki) | [Top of Page](https://github.com/StreakForHumanity/StreakerProject/wiki/High-level-Design) | [1. Diagrams](https://github.com/StreakForHumanity/StreakerProject/wiki/High-level-Design) | [2. Architectural Explanation](https://github.com/StreakForHumanity/StreakerProject/wiki/High-level-Design#2-architectural-design-explanation)
***
