## Sign In:
As a user I should be able to login so that I can create a room, start a new game or join a game.
Acceptance criteria:
* Valid username and password should allow user to login to website.
* After successful login user should be redirected to home page. 
* Invalid username or password should show an error message. 

## Sign Up:
As a user I should be able to signup so that I can manage rooms and play game. 
Acceptance criteria:
* User should be able to create an account on boarmania by entering following information in the form. 
  *  First Name
  *  last Name
  *  Email
  *  Password
* On creating a successful account user should be redirected to home page. 

## Manage profile 
### My profile: 
As a user I should be able to see my profile so that I can view my profile information. 
Acceptance criteria: 
User should be able to see profile by clicking on my profile in drop down menu of profile button. 
* On profile page user should be able to see First name, last name, email address and game stats(bonus).
#### Edit profile:
As a user I should be able to manage profile so that I can edit my profile information. 
Acceptance criteria: 
* User should be able to edit first name, last name and email address by clicking on profile in dropdown menu of user icon. 

### View game stats (bonus feature)

## Game room management:
### Create room:
As a user I should be able to create a room so that people can come to my room and play games. 
Acceptance criteria:
*  User should be able to create room. On clicking create room user will be able to fill information in form. 
* create room form should have following fields. 
  * room name
  * type (private/public)
  * description
  * tags (bonus for search)  
### Update room:
As a user I should be able to update room so that I can update room information. 
* User should be able to update room by clicking pencil icon next to room name. 
* User should be able to edit description, room name and room type.
* This should generate a code.  
### Delete room:
As a user I should be able to delete room so that I can close it if I don't need it anymore. 
Acceptance criteria: 
* User should be able to delete room by clicking on waste bin icon next to room. 
* On deleting room it should remove all the members from room. 

### View my rooms:
As a user I should be able to view my rooms so that I can mange my rooms. 
Acceptance criteria
* User should be able to view all rooms by clicking on my rooms in drop down menu of profile button. 
* User should be able to click on single room to view details of that room. 
### View all rooms: 
As a user I should be able to view all public rooms so that I can join room. 
Acceptance criteria: 
* User should be able to see all public rooms on home page. 
* By clicking on join next to room name user should be able to send join room request. 
### Join rooms: 
As a user I should be able to join a room so that I can play games. 
Acceptance criteria: 
* User should be able to join any public room without requiring any approval from room owner. 
* User should be able to send request to join a private room. 
### invite friends: 
As I user I should be able to invite others to join my room so that I can have players in my room. 
Acceptance criteria:
* User should be able to send invite by sharing room code. 

## Manage room members:
### Accept members:
As a user I should be able to accept members so that I can have players and viewers in my room. 
Acceptance criteria: 
* User should be able to admit members to room
* User should be able to reject the request of member to enter the room
* If a member is accepted by user it should increase the count of total members in room.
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
### room chat: (bonus)

## Game management:
### start game:
As a user I should be able to start a game so that I can play LUDO with other players.
Acceptance criteria:
* User should be able to start new game in room. 
* The user who will start game can end the game too anytime. 
* The user who will start game should wait for other players to join. 
* User can choose if it is 2 players or 4 players game.
### invite players:
As a user I should be able to invite players to my game so that I can play with them. 
### play game: 
As a user I should be able to join game so that I can play that game
### view game: (bonus feature) 
As a user I should be able to view game so that I can see other players play game. 
### game chat: (bonus) 
As a user I should be able to chat with other players during game. 