## Sign In:
As a user I should be able to login so that I can create a room, start a new game or join a game.
Acceptance criteria:
* Valid username and password should allow user to login to website.
* After successful login user should be redirected to home page. 
* Invalid username or password should show an error message. 

## Sign Up:
As a user I should be able to signup so that I can manage rooms and play game. 
Acceptance criteria:
* User should be able to create an account on boardmania by entering following information in the form. 
  *username
  *  Email
  *  Password
* On creating a successful account user should be redirected to home page. 

### View game stats (bonus feature)

## Game room management:
### Create room:
As a user I should be able to create a room so that people can come to my room and play games. 
Acceptance criteria:
*  User should be able to create room. On clicking create room user will be able to fill information in form. 
* create room form should have following fields. 
  * room name
  * description
*Room name should be unique. 


### Update room:
As a user I should be able to update room so that I can update room information. 
* User should be able to update room by clicking pencil icon next to room name. 
* User should be able to edit description, room name.


### Delete room:
As a user I should be able to delete room so that I can close it if I don't need it anymore. 
Acceptance criteria: 
* User should be able to delete room by clicking on waste bin icon next to room. 
* On deleting room it should remove all the members from room. 

### View my rooms:
As a user I should be able to view my rooms so that I can mange my rooms. 
Acceptance criteria
* User should be able to view all rooms by clicking on view rooms in menu on left side bar. 
* User should be able to click on single room to view details of that room. 

### View all rooms: 
As a user I should be able to view all public rooms so that I can join room. 
Acceptance criteria: 
* User should be able to see all public rooms on home page. 
* By clicking on join next to room name user should be able to send join room request. 


## Manage room members:
### Accept members:
As a user I should be able to accept members so that I can have players and viewers in my room. 
Acceptance criteria: 
* User should be able to admit members to room
* User should be able to reject(delete) the request of member to enter the room. 
* Owner of the room can delete accepted members from the room at any time. 
### Remove members:
As a user and owner of the room I should be able to remove any member from game room.
Acceptance criteria:
* Owner of the room should be able to remove any member from room. 
### view members:
As a user I should be able to see members so that I can play with them. 
Acceptance criteria:
* User should be able to see list of members on right side of page
* User should be able to start new game and choose room members from dropdown list to send invite to play with them. 
* If user is owner they should be able to see manage members next to list of all members. 

## Game management:
### create game:
As a user I should be able to create a game so that I can play LUDO with other players.
Acceptance criteria:
* User should be able to start new game in room. 
* Game name should be unique to that room. 
* The user who will start game should wait for other player to join. 
* User can start the game once the 2nd player has joined. 

### play game: 
As a user I should be able to join game so that I can play that game
### view game: 
As a user I should be able to view game so that I can see other players play game. 
### Edit game: 
As a user I should be able to edit game that I created so that I can edit name of the game. 
Acceptance Criteria: 
* user should be able to edit name of the game by double clicking on it's name or by clicking on the pen icon. 
* the status will be edited automatically based on game progress. It should be changed to new when new game started. It should be turned into On Going when new game is started and turned into done once it is ended. 
### Delete game:
As a user I should be able to delete the game if I am the owner of that game. 
* User should be able to delete the game they have created.

# LUDO Game: 
* Ludo is a 2 player game.
* Ludo has some rules.
* The person whose pawns reaches to the end block first should win the game. 
* It is a turn based game. 
* User will roll dice and then move pawn based on the number they get on dice.

### game chat:
As a user I should be able to chat with other members in the same game including players and viewers. 
Acceptance criteria: 
* User should be able to send messages 
* User should be able to receive from all players in the room.
* message should be remain in same room and should not go to other rooms. 

# Resume Game:
As a user I should be able to resume game that is in progress so that I can continue playing or watching in going game. 
Acceptance Criteria: 
* I should be able to resume where I left from.
* If I am player I should be able to continue playing.
* If I am a viewer I should be able to continue viewing. 

