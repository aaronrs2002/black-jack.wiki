"functionality.js" is the heart of the BlackJack game. From line 1 - 21 the default variables are declared and stored. Local storage is checked for any saved user balance. If it is absent the game stays with its default "playerMoney" of 500.
```javascript
function setPlayerMoney(passPlayerMoney) 
```
Anytime the "playerMoney" variable is updated, this function set the new user balance.

```javascript
function enableBts() 
```
In order to guide the user, many of the "action" buttons are disable once the user starts to make decision during the game which causes these buttons to be irrelevant for the current user status within the game.
```javascript
function showAlert(status, message, type) 
```
This function concludes all games variations. 3 arguments are passed into this function in order to determine the game outcome. "status" is an argument which explains wether the user won, lost or pushed. "message" is the data being passed to the alert box with detailed information regarding the game outcome. The "type" argument determines what Bootstrap color code the alert message will be. 

```javascript
return false;
```
concludes the current game and "showAlert()" function telling javascript to stop everything until the next user event/bet.