"functionality.js" is the heart of the BlackJack game. From line 1 - 21 the default variables are declared and stored. Local storage is checked for any saved user balance. If it is absent the game stays with its default "playerMoney" of 500.
```javascript
function setPlayerMoney(passPlayerMoney) 
```
Anytime the "playerMoney" variable is updated, this function set the new user balance.

```javascript
function enableBts() 
```
In order to guide the user, many of the "action" buttons are disable once the user starts to make decision during the game which causes these buttons to be irrelevant for the current user status within the game.