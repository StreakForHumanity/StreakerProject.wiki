## 5.2 Use Case Written Specifications with Internal Steps

### 5.1 Use Case Diagram
[[/diagrams/UCDiagram.png]]

***
[Home](https://github.com/StreakForHumanity/StreakerProject/wiki) | [Top of Page](https://github.com/StreakForHumanity/StreakerProject/wiki/Use-Cases-Specifications) | [5.2.1](https://github.com/StreakForHumanity/StreakerProject/wiki/Use-Cases-Specifications#521-start-game) | [5.2.2](https://github.com/StreakForHumanity/StreakerProject/wiki/Use-Cases-Specifications#522-sign-up-for-premium-account) | [5.2.3](https://github.com/StreakForHumanity/StreakerProject/wiki/Use-Cases-Specifications#523-create-character) | [5.2.4](https://github.com/StreakForHumanity/StreakerProject/wiki/Use-Cases-Specifications#524-add-a-friend-on-streakerfriends) | [5.2.5](https://github.com/StreakForHumanity/StreakerProject/wiki/Use-Cases-Specifications#525-upload-a-profile-picture-for-streaker-account) | [5.2.6](https://github.com/StreakForHumanity/StreakerProject/wiki/Use-Cases-Specifications#526-create-account) | [5.2.7](https://github.com/StreakForHumanity/StreakerProject/wiki/Use-Cases-Specifications#527-add-music)         
***

### 5.2.1 Start Game
**1. Brief Description**

    This use case describes how a player on the application beings playing the game.
    
**2. Actor**

2.1 player

2.2 Local System

**3. Preconditions**

    The player has already downloaded the game onto their local system.

    The player has already created a character.

    The player already has an account in the system. 

**4. Basic Flow of Events**  
  
    1. Use case begins when the player selects “Play Game” button on the main screen.
    
    2. Local system displays “Play Game” screen.
    
    3. Player chooses their player, mode (survival or career), world, and level based on their account type and what they have unlocked.
    
    4. Local system displays game playing screen with their specifications.
    
    5. The use case ends successfully.

**5. Alternate Flows**
    
5.1 Go Back 

    If at any point prior to step 4 the player select the back button on the screen, then the local system displays the previous screen. 

**6. Post Conditions**

6.1 Successful Condition

    The player has completed beginning the game and is now streaking with the character they chose in the world they selected at the level they specified.
   
***
[Home](https://github.com/StreakForHumanity/StreakerProject/wiki) | [Top of Page](https://github.com/StreakForHumanity/StreakerProject/wiki/Use-Cases-Specifications) | [5.2.1](https://github.com/StreakForHumanity/StreakerProject/wiki/Use-Cases-Specifications#521-start-game) | [5.2.2](https://github.com/StreakForHumanity/StreakerProject/wiki/Use-Cases-Specifications#522-sign-up-for-premium-account) | [5.2.3](https://github.com/StreakForHumanity/StreakerProject/wiki/Use-Cases-Specifications#523-create-character) | [5.2.4](https://github.com/StreakForHumanity/StreakerProject/wiki/Use-Cases-Specifications#524-add-a-friend-on-streakerfriends) | [5.2.5](https://github.com/StreakForHumanity/StreakerProject/wiki/Use-Cases-Specifications#525-upload-a-profile-picture-for-streaker-account) | [5.2.6](https://github.com/StreakForHumanity/StreakerProject/wiki/Use-Cases-Specifications#526-create-account) | [5.2.7](https://github.com/StreakForHumanity/StreakerProject/wiki/Use-Cases-Specifications#527-add-music)         
***

### 5.2.2 Sign Up For Premium Account

**1. Brief Description**

    This use case describes how a Player on the app upgrades their account to a premium player.

**2. Actors**

    2.1 Player
    2.2 External Payment Service

**3. Preconditions**

    The Player already has a free account registered with the system.
    The Player has not already upgraded his account.

**4. Basic Flow of Events**

    1. The use case begins when the Player selects “Upgrade Account” from the settings menu of the game.

    2. A new screen is displayed prompting the Player to confirm his purchase.

    3. The Player is prompted to select a payment method.

    4. The Player enters his payment information.

    5. Use Case: Validate Payment Information is performed by the External Payment Service.

    6. Written validation of the purchase is displayed on the screen.

    7. The use case ends successfully.

**5. Alternative Flows**

5.1 Player does not confirm

    If in step 2 of the basic flow the Player does not confirm that they would like to make a purchase, then:

        1. The settings menu is displayed again and the use case ends.

5.2 Invalid payment method

    If in step 5 of the basic flow the use case: Validate Payment Information does not complete successfully, then

        1. the message “Invalid payment method - please try again” shall be displayed.

        2. The use case resumes at step 3.

5.3 Cancel

    If at any point prior to step 5 the Player selects cancel, then

        1. The settings menu is displayed and the use case ends.

**6. Post-conditions**

6.1 Successful Completion

    The player has completed their purchase and the extra features accompanying being a premium player have been unlocked for the Player.

6.2 Cancel Condition

    No extra features are unlocked within the game for the Player.

**7. Special Requirements**

    [SpReq:UA-1] The External Payment Service shall accept only Credit Card. 

***
[Home](https://github.com/StreakForHumanity/StreakerProject/wiki) | [Top of Page](https://github.com/StreakForHumanity/StreakerProject/wiki/Use-Cases-Specifications) | [5.2.1](https://github.com/StreakForHumanity/StreakerProject/wiki/Use-Cases-Specifications#521-start-game) | [5.2.2](https://github.com/StreakForHumanity/StreakerProject/wiki/Use-Cases-Specifications#522-sign-up-for-premium-account) | [5.2.3](https://github.com/StreakForHumanity/StreakerProject/wiki/Use-Cases-Specifications#523-create-character) | [5.2.4](https://github.com/StreakForHumanity/StreakerProject/wiki/Use-Cases-Specifications#524-add-a-friend-on-streakerfriends) | [5.2.5](https://github.com/StreakForHumanity/StreakerProject/wiki/Use-Cases-Specifications#525-upload-a-profile-picture-for-streaker-account) | [5.2.6](https://github.com/StreakForHumanity/StreakerProject/wiki/Use-Cases-Specifications#526-create-account) | [5.2.7](https://github.com/StreakForHumanity/StreakerProject/wiki/Use-Cases-Specifications#527-add-music)         
***

### 5.2.3 Create Character

**1. Brief Description**

    This use case describes how a player can create a new character

**2. Actors**

2.1 Player
           
**3. Preconditions**

    The player is not a premium player and has not created a character yet or the  player has a premium account and can create an unlimited number of characters.

**4. Basic Flow of Events**

    1. The use case begins when the player selects “Add Character”

    2. The customize character screen loads with a blank avatar.

    3. The player selects their body frame.

    4. The player selects their skin color.

    5. The player selects their hair color and hairstyle

    6. The player selects tattoos and drags them onto the avatar

    7. The player may select a hat.

    8. The player may select shoes.

    9. The player presses save.

    10. The use case ends.

**5. Alternative Flows**

5.1 Player presses back

    If in any steps 1 through 8 of the basic flow the player presses back, then:

        1. All changes to the character avatar are discarded

        2. The player is returned to the characters screen

5.2 The player performs steps in different order

    Steps 3 through 8 can be performed in any order or not at all in which the default style would be chosen.

5.3 Purchase accessories

    If the player selects an accessory in steps 6 through 8 that requires purchasing, then refer to “Buy Modifications” use case.

5.4 Bitmoji

    If the player selects upload bitmoji after step 2, then refer to the upload bitmoji use case.

5.5 Add Picture of Face

    If the player selects add picture of face after step 2, then:

        1. The camera opens on screen.

        2. The player may take a selfie or select a selfie from their photos

        3. The players saves the photo

        4. The photo is uploaded as the face of the character

**6. Post-conditions**

6.1 Character Saved

    The character avatar is added to the player’s character list.

***
[Home](https://github.com/StreakForHumanity/StreakerProject/wiki) | [Top of Page](https://github.com/StreakForHumanity/StreakerProject/wiki/Use-Cases-Specifications) | [5.2.1](https://github.com/StreakForHumanity/StreakerProject/wiki/Use-Cases-Specifications#521-start-game) | [5.2.2](https://github.com/StreakForHumanity/StreakerProject/wiki/Use-Cases-Specifications#522-sign-up-for-premium-account) | [5.2.3](https://github.com/StreakForHumanity/StreakerProject/wiki/Use-Cases-Specifications#523-create-character) | [5.2.4](https://github.com/StreakForHumanity/StreakerProject/wiki/Use-Cases-Specifications#524-add-a-friend-on-streakerfriends) | [5.2.5](https://github.com/StreakForHumanity/StreakerProject/wiki/Use-Cases-Specifications#525-upload-a-profile-picture-for-streaker-account) | [5.2.6](https://github.com/StreakForHumanity/StreakerProject/wiki/Use-Cases-Specifications#526-create-account) | [5.2.7](https://github.com/StreakForHumanity/StreakerProject/wiki/Use-Cases-Specifications#527-add-music)         
***

### 5.2.4 Add a friend on StreakerFriends

**1. Brief Description**

    This use case describes how a player on the app uses the built in social media StreakerFriends to add a friend.

**2. Actors**

2.1 player

**3. Preconditions**

    The player already has a premium account registered with the system.
    The player already has accessed another StreakerFriends profile.

**4. Basic Flow of Events**

    1. The use case begins when the player selects “Add Friend” on another StreakerFriends profile.

    2. A new screen is displayed prompting the player to confirm his friend request.

    3. The player is returned to the profile they were visiting.

    4. Use Case: Receive Friend Request is performed by the friend request recipient.

    5. Confirmation of the accepted friend request appears on the player’s screen.

    6. The use case ends successfully.

**5. Alternative Flows**

5.1 player Cancels Confirm Friend Request Prompt

    If in step 2 of the basic flow the player does not confirm that they would like to send a friend request, then 

        1. The player is returned to the profile they were visiting and the use case ends.

5.2 Friend Request Rejected

    If in step 4 of the basic flow the use case Receive Friend Request ends with a rejection, then
        
        1. The player is not given a notification of the rejection.
  
        2. The player is not able to send another friend request for a month.

**6. Post-conditions**

6.1 Successful Completion

    The player has successfully added a new friend on StreakerFriends, and now has the ability to message the other player and view their progress on Streaker.

6.2 Rejected Condition

    The player does not successfully add a friend on StreakerFriends, and needs to wait a month before they are able to attempt another friend request to the same player.

***
[Home](https://github.com/StreakForHumanity/StreakerProject/wiki) | [Top of Page](https://github.com/StreakForHumanity/StreakerProject/wiki/Use-Cases-Specifications) | [5.2.1](https://github.com/StreakForHumanity/StreakerProject/wiki/Use-Cases-Specifications#521-start-game) | [5.2.2](https://github.com/StreakForHumanity/StreakerProject/wiki/Use-Cases-Specifications#522-sign-up-for-premium-account) | [5.2.3](https://github.com/StreakForHumanity/StreakerProject/wiki/Use-Cases-Specifications#523-create-character) | [5.2.4](https://github.com/StreakForHumanity/StreakerProject/wiki/Use-Cases-Specifications#524-add-a-friend-on-streakerfriends) | [5.2.5](https://github.com/StreakForHumanity/StreakerProject/wiki/Use-Cases-Specifications#525-upload-a-profile-picture-for-streaker-account) | [5.2.6](https://github.com/StreakForHumanity/StreakerProject/wiki/Use-Cases-Specifications#526-create-account) | [5.2.7](https://github.com/StreakForHumanity/StreakerProject/wiki/Use-Cases-Specifications#527-add-music)         
***

### 5.2.5 Upload a profile picture for streaker account

**1.  Brief Description**

    This use case describes how a player would select an image from device to set as the profile picture for their Streaker account

**2. Actors**

2.1 player

**3. Preconditions**

    The player has a valid internet connection

    The player is logged into their account

**4. Basic Flow of Events**

    1. The use case begins when the player selects “upload profile picture” main landing screen.

    2.  The player will be presented with a file chooser dialog. The player then selects an image on their device to upload as their main profile picture.

    3. The file is uploaded to Streaker’s servers.

    4. The player confirms if they want to keep the photo they uploaded. 

        If the player doesn’t confirm, return to step 1.

    5. If the player confirms the photo, the player’s photo is set to the photo they uploaded to the Streaker servers

**5. Alternative Flows**

5.1 Internet Connection Drops

    If, in step 3 of the basic flow of events, the upload fails to complete, then,

        1. The application shall display an error message displaying “upload failed”

        2. The application shall discard all partial data

        3. The use case returns to step 1.

5.2 player presses “back”

   The application discards any partial data.

   The application returns to the main account screen and the use case ends.

**6. Post-conditions**

6.1 Successful Completion

    Upon successful, completion, the application will set the player’s account profile to the uploaded image

6.2 Cancel Condition

     The player’s account picture is not changed.

***
[Home](https://github.com/StreakForHumanity/StreakerProject/wiki) | [Top of Page](https://github.com/StreakForHumanity/StreakerProject/wiki/Use-Cases-Specifications) | [5.2.1](https://github.com/StreakForHumanity/StreakerProject/wiki/Use-Cases-Specifications#521-start-game) | [5.2.2](https://github.com/StreakForHumanity/StreakerProject/wiki/Use-Cases-Specifications#522-sign-up-for-premium-account) | [5.2.3](https://github.com/StreakForHumanity/StreakerProject/wiki/Use-Cases-Specifications#523-create-character) | [5.2.4](https://github.com/StreakForHumanity/StreakerProject/wiki/Use-Cases-Specifications#524-add-a-friend-on-streakerfriends) | [5.2.5](https://github.com/StreakForHumanity/StreakerProject/wiki/Use-Cases-Specifications#525-upload-a-profile-picture-for-streaker-account) | [5.2.6](https://github.com/StreakForHumanity/StreakerProject/wiki/Use-Cases-Specifications#526-create-account) | [5.2.7](https://github.com/StreakForHumanity/StreakerProject/wiki/Use-Cases-Specifications#527-add-music)         
***

### 5.2.6 Create Account

**1. Brief Description**

    The player creates a new account

**2. Actors**

2.1 player

**3. Preconditions**

    The player has a valid internet connection

    The player is on the starting screen of the application

**4. Basic Flow of Events**

    1. The use case begins when the player starts the game, and clicks the button “create account”

    2. The player is sent to a create account screen.

    3. The player is prompted for their email, a username, password, and date of birth

    4. The player selects “confirm”

    5. The Streaker server validates the uniqueness of the username and password

    6. Upon validation, an account is created in the Streaker database with the provided details.

    7. The player is displayed an “account created!” message and then returns to the login screen.

**5. Alternative Flows**

5.1 Invalid Registration Details

    If in step 5 of the basic flow, the provided email and username are not unique, then,

        1. The system notifies the user that their provided email and/or username have been taken
        
        2. The use case returns to step 3.

5.2 User selects back

    If in any step of the use case basic flow, the user selects back, then,

        1. The application shall discard all data and return to the starting screen 

**6. Post-conditions**

6.1 Successful Completion

    Upon successful completion, an account is created with the provided details and added to Streaker database.

6.2 Unsuccessful Completion
    
    All data provided by the user should be discarded. The application returns to the start screen.

***
[Home](https://github.com/StreakForHumanity/StreakerProject/wiki) | [Top of Page](https://github.com/StreakForHumanity/StreakerProject/wiki/Use-Cases-Specifications) | [5.2.1](https://github.com/StreakForHumanity/StreakerProject/wiki/Use-Cases-Specifications#521-start-game) | [5.2.2](https://github.com/StreakForHumanity/StreakerProject/wiki/Use-Cases-Specifications#522-sign-up-for-premium-account) | [5.2.3](https://github.com/StreakForHumanity/StreakerProject/wiki/Use-Cases-Specifications#523-create-character) | [5.2.4](https://github.com/StreakForHumanity/StreakerProject/wiki/Use-Cases-Specifications#524-add-a-friend-on-streakerfriends) | [5.2.5](https://github.com/StreakForHumanity/StreakerProject/wiki/Use-Cases-Specifications#525-upload-a-profile-picture-for-streaker-account) | [5.2.6](https://github.com/StreakForHumanity/StreakerProject/wiki/Use-Cases-Specifications#526-create-account) | [5.2.7](https://github.com/StreakForHumanity/StreakerProject/wiki/Use-Cases-Specifications#527-add-music)         
***    
              
### 5.2.7 Add Music

**1. Brief Description**

    This use case describes how a player can add custom music to different worlds and levels through the settings menu.

**2. Actor**

2.1 Player

2.2 Local System

**3. Preconditions**

    The player has already downloaded the game onto their local system.

    The player has already created a player.

    The player already has an account in the system.

**4. Basic Flow of Events**

    1. Use case begins when the player selects “Add Music” from the Settings menu after navigating there from the main page.

    2. Local system displays “Add Music” Menu.

    3. Player is prompted to allow the application to access their music library.

    4. For each world (and each level within each world) which the player has unlocked, a labeled dialog box is displayed.

    5. Player interacts with dialog boxes as desired, and is prompted to select a song from the library in their device’s default music application.

    6. The selected song appears in the dialog box.

    7. Player hits ‘Save’ button, and the use case ends successfully.

**5. Alternate Flows**

5.1 Player Cancels Changes

    If at any point during the use case the player selects the ‘cancel’ button, then:

        1. Player is returned to Settings menu and none of the music changes the player may have made are saved.

5.2 Player Disallows Music Access

    If, upon being prompted to allow access to the device’s music library, the player selects ‘do not allow’, then:

        1. Use case ends immediately and player is returned to settings menu

**6. Post Conditions**

6.1 Successful Completion

    Player is returned to the settings menu and any music changes are saved to the local game cache

6.2 Unsuccessful Completion

    Player is returned to the settings menu and any changes they made are not saved

***
[Home](https://github.com/StreakForHumanity/StreakerProject/wiki) | [Top of Page](https://github.com/StreakForHumanity/StreakerProject/wiki/Use-Cases-Specifications) | [5.2.1](https://github.com/StreakForHumanity/StreakerProject/wiki/Use-Cases-Specifications#521-start-game) | [5.2.2](https://github.com/StreakForHumanity/StreakerProject/wiki/Use-Cases-Specifications#522-sign-up-for-premium-account) | [5.2.3](https://github.com/StreakForHumanity/StreakerProject/wiki/Use-Cases-Specifications#523-create-character) | [5.2.4](https://github.com/StreakForHumanity/StreakerProject/wiki/Use-Cases-Specifications#524-add-a-friend-on-streakerfriends) | [5.2.5](https://github.com/StreakForHumanity/StreakerProject/wiki/Use-Cases-Specifications#525-upload-a-profile-picture-for-streaker-account) | [5.2.6](https://github.com/StreakForHumanity/StreakerProject/wiki/Use-Cases-Specifications#526-create-account) | [5.2.7](https://github.com/StreakForHumanity/StreakerProject/wiki/Use-Cases-Specifications#527-add-music)         
***    